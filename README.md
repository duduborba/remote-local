[app.py](https://github.com/user-attachments/files/35580431/app.py)

import getpass
import hmac
import json
import os
import socket
import subprocess
import time
from datetime import datetime

try:
    import psutil
    from flask import Flask, jsonify, redirect, render_template_string, request, session
except ImportError:
    print("\nFaltam bibliotecas. Rode este comando e depois execute o arquivo de novo:")
    print("    python -m pip install flask psutil\n")
    raise SystemExit(1)

PASTA = os.path.dirname(os.path.abspath(__file__))
ARQUIVO_SENHA = os.path.join(PASTA, "senha.txt")
ARQUIVO_SESSAO = os.path.join(PASTA, "ultima_sessao.json")

SENHA = None  # é carregada quando o programa inicia 
INICIO_SERVIDOR = time.time()


ACOES = {
    "calculadora": {"nome": "Calculadora", "comando": ["calc.exe"]},
    "bloco": {"nome": "Bloco de notas", "comando": ["notepad.exe"]},
    "bloquear": {"nome": "Bloquear tela", "comando": ["rundll32.exe", "user32.dll,LockWorkStation"]},
}

app = Flask(__name__)
app.secret_key = os.urandom(24)  # muda a cada vez que o servidor reinicia
app.config["SESSION_COOKIE_SAMESITE"] = "Lax"


# ---------------------------- funções ----------------------------
def carregar_senha():
    """Lê a senha de senha.txt. Se não existir, pede uma e salva."""
    try:
        with open(ARQUIVO_SENHA, "r", encoding="utf-8") as f:
            senha = f.read().strip()
        if senha:
            return senha
    except FileNotFoundError:
        pass

    print("\nPrimeira vez rodando! Crie uma senha para o painel.")
    print("Use algo que você não usa em nenhum outro lugar (mínimo 8 caracteres).")
    print("Ao digitar, NADA aparece na tela. É normal, digite e aperte Enter.\n")
    while True:
        try:
            senha = getpass.getpass("Senha: ").strip()
        except Exception:
            senha = input("Senha: ").strip()
        if len(senha) >= 8:
            break
        print("Muito curta, tente de novo.")
    with open(ARQUIVO_SENHA, "w", encoding="utf-8") as f:
        f.write(senha)
    print("Senha salva em senha.txt (apague esse arquivo se quiser trocar a senha).\n")
    return senha


def ip_local():
    """Descobre o IP do PC na rede de casa (o que você digita no celular)."""
    s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    try:
        s.connect(("8.8.8.8", 80))  # não envia nada, só descobre qual rede está em uso
        return s.getsockname()[0]
    except Exception:
        return "IP-DO-PC"
    finally:
        s.close()


def porta_livre(inicio=5000):
    """Acha uma porta que não esteja em uso, começando pela 5000."""
    for porta in range(inicio, inicio + 11):
        s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        try:
            s.bind(("0.0.0.0", porta))
            return porta
        except OSError:
            continue
        finally:
            s.close()
    return None


def formatar_duracao(segundos):
    segundos = int(segundos)
    dias, resto = divmod(segundos, 86400)
    horas, resto = divmod(resto, 3600)
    minutos, seg = divmod(resto, 60)
    texto = ""
    if dias:
        texto += str(dias) + "d "
    if dias or horas:
        texto += str(horas) + "h "
    texto += str(minutos) + "min " + str(seg) + "s"
    return texto


def registrar_sessao():
    """Devolve quando o painel foi aberto da última vez e salva a abertura de agora."""
    anterior = None
    try:
        with open(ARQUIVO_SESSAO, "r", encoding="utf-8") as f:
            anterior = json.load(f).get("ultima")
    except Exception:
        pass
    try:
        with open(ARQUIVO_SESSAO, "w", encoding="utf-8") as f:
            json.dump({"ultima": datetime.now().strftime("%d/%m/%Y %H:%M:%S")}, f)
    except Exception:
        pass
    return anterior or "primeira vez aqui"


# ----------------------------- visual -----------------------------
ESTILO = """
    :root { --bg:#0f1220; --card:#1a1f36; --borda:#2a3050; --texto:#e8eaf6; --mudo:#8b92b8;
            --azul:#5b8cff; --verde:#3ddc97; --amarelo:#ffc857; --vermelho:#ff5d73; }
    * { box-sizing: border-box; }
    body { margin:0; background:var(--bg); color:var(--texto); padding:20px 16px 40px;
           font-family: system-ui, -apple-system, "Segoe UI", sans-serif; }
    .wrap { max-width:440px; margin:0 auto; }
    header { display:flex; justify-content:space-between; align-items:center; margin-bottom:16px; }
    h1 { font-size:22px; margin:0; }
    .online { font-size:13px; color:var(--verde); }
    .online::before { content:""; display:inline-block; width:8px; height:8px; border-radius:50%;
                      background:var(--verde); margin-right:6px; }
    .card { background:var(--card); border:1px solid var(--borda); border-radius:16px; padding:16px; margin-bottom:14px; }
    .card h2 { margin:0 0 12px; font-size:12px; letter-spacing:.1em; text-transform:uppercase; color:var(--mudo); font-weight:600; }
    .medidor { margin-bottom:12px; }
    .linha { display:flex; justify-content:space-between; font-size:15px; margin-bottom:6px; }
    .barra { height:10px; background:var(--bg); border-radius:99px; overflow:hidden; }
    .barra div { height:100%; width:0; background:var(--verde); border-radius:99px; transition:width .6s, background .3s; }
    .info { display:flex; justify-content:space-between; font-size:14px; padding:8px 0; border-bottom:1px solid var(--borda); }
    .info:last-child { border-bottom:none; }
    .info span { color:var(--mudo); }
    button { font:inherit; color:var(--texto); background:#252b4a; border:1px solid var(--borda);
             border-radius:12px; padding:14px; cursor:pointer; transition:transform .1s, background .2s; }
    button:hover { background:#2e3560; }
    button:active { transform:scale(.97); }
    .principal { width:100%; background:var(--azul); border-color:var(--azul); font-weight:600; }
    .principal:hover { background:#4a79ec; }
    .grade { display:grid; grid-template-columns:1fr 1fr; gap:10px; }
    .grade .perigo { grid-column:1 / -1; border-color:var(--vermelho); color:var(--vermelho); }
    #aviso { min-height:20px; margin:12px 0 0; font-size:14px; color:var(--mudo); text-align:center; }
    .card input { font:inherit; width:100%; padding:14px; margin-bottom:10px; border-radius:12px;
                  border:1px solid var(--borda); background:var(--bg); color:var(--texto); }
    #aviso2 { min-height:20px; margin:12px 0 0; font-size:14px; color:var(--mudo); text-align:center; }
    .sair { text-align:center; font-size:14px; }
    .sair a { color:var(--mudo); }
"""

LOGIN = """
<!doctype html>
<html lang="pt-br">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#0f1220">
  <title>Entrar</title>
  <style>""" + ESTILO + """
    .wrap { margin-top:80px; text-align:center; }
    input { font:inherit; width:100%; padding:14px; margin:12px 0; border-radius:12px;
            border:1px solid var(--borda); background:var(--bg); color:var(--texto); }
    .erro { color:var(--vermelho); min-height:20px; }
  </style>
</head>
<body>
  <div class="wrap">
    <div class="card">
      <h1>🔐 Meu painel</h1>
      <form method="post">
        <input type="password" name="senha" placeholder="Senha" autofocus>
        <button class="principal" type="submit">Entrar</button>
      </form>
      <p class="erro">{{ erro }}</p>
    </div>
  </div>
</body>
</html>
"""

PAGINA = """
<!doctype html>
<html lang="pt-br">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#0f1220">
  <title>Meu painel</title>
  <style>""" + ESTILO + """</style>
</head>
<body>
  <div class="wrap">
    <header>
      <h1>🖥️ Meu painel</h1>
      <div class="online">online</div>
    </header>

    <div class="card">
      <h2>Monitoramento</h2>
      <div class="medidor">
        <div class="linha"><span>CPU</span><b><span id="cpu">--</span>%</b></div>
        <div class="barra"><div id="barra_cpu"></div></div>
      </div>
      <div class="medidor">
        <div class="linha"><span>Memória</span><b><span id="ram">--</span>%</b></div>
        <div class="barra"><div id="barra_ram"></div></div>
      </div>
    </div>

    <div class="card">
      <h2>Tempo</h2>
      <div class="info"><span>PC ligado há</span><b id="pc_tempo">--</b></div>
      <div class="info"><span>Servidor rodando há</span><b id="servidor_tempo">--</b></div>
      <div class="info"><span>Última sessão</span><b>{{ ultima }}</b></div>
    </div>

    <div class="card">
      <h2>Controle do PC</h2>
      <div class="grade">
        <button onclick="acao('calculadora')">🧮 Calculadora</button>
        <button onclick="acao('bloco')">📝 Bloco de notas</button>
        <button class="perigo" onclick="acao('bloquear')">🔒 Bloquear tela</button>
      </div>
      <p id="aviso"></p>
    </div>

    <div class="card">
      <h2>Digitar no PC</h2>
      <input id="texto" placeholder="Ex.: 25*4=" maxlength="200" autocomplete="off">
      <div class="grade">
        <button class="principal" onclick="digitar()">⌨️ Enviar</button>
        <button onclick="enter()">↵ Enter</button>
      </div>
      <p id="aviso2"></p>
    </div>

    <p class="sair"><a href="/sair">Sair</a></p>
  </div>

  <script>
    function barra(id, v) {
      const b = document.getElementById(id);
      b.style.width = v + "%";
      b.style.background = v < 60 ? "var(--verde)" : v < 85 ? "var(--amarelo)" : "var(--vermelho)";
    }

    async function atualizar() {
      const r = await fetch("/status");
      if (r.status === 401) { location.href = "/login"; return; }
      const d = await r.json();
      document.getElementById("cpu").textContent = d.cpu;
      document.getElementById("ram").textContent = d.ram;
      barra("barra_cpu", d.cpu);
      barra("barra_ram", d.ram);
      document.getElementById("pc_tempo").textContent = d.pc_tempo;
      document.getElementById("servidor_tempo").textContent = d.servidor_tempo;
    }

    async function acao(nome) {
      if (nome === "bloquear" && !confirm("Bloquear a tela do PC agora?")) return;
      const r = await fetch("/acao/" + nome, { method: "POST" });
      if (r.status === 401) { location.href = "/login"; return; }
      const d = await r.json();
      document.getElementById("aviso").textContent = d.mensagem;
    }

    async function enviar(texto) {
      const r = await fetch("/digitar", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ texto: texto })
      });
      if (r.status === 401) { location.href = "/login"; return; }
      const d = await r.json();
      document.getElementById("aviso2").textContent = d.mensagem;
    }

    function digitar() {
      const campo = document.getElementById("texto");
      if (!campo.value) return;
      enviar(campo.value);
      campo.value = "";
    }

    function enter() { enviar(String.fromCharCode(10)); }

    setInterval(atualizar, 1000);
    atualizar();
  </script>
</body>
</html>
"""


# ----------------------------- rotas -----------------------------
@app.before_request
def exigir_login():
    # Tudo exige senha, menos a própria página de login
    if request.endpoint == "login" or session.get("logado"):
        return None
    if request.path == "/":
        return redirect("/login")
    return jsonify(mensagem="Faça login"), 401


@app.route("/login", methods=["GET", "POST"])
def login():
    erro = ""
    if request.method == "POST":
        tentativa = request.form.get("senha", "")
        if hmac.compare_digest(tentativa.encode(), SENHA.encode()):
            session["logado"] = True
            return redirect("/")
        time.sleep(1)  # atrapalha quem tenta adivinhar a senha
        erro = "Senha errada"
    return render_template_string(LOGIN, erro=erro)


@app.route("/sair")
def sair():
    session.clear()
    return redirect("/login")


@app.route("/")
def home():
    return render_template_string(PAGINA, ultima=registrar_sessao())


@app.route("/status")
def status():
    return jsonify(
        cpu=psutil.cpu_percent(),
        ram=psutil.virtual_memory().percent,
        pc_tempo=formatar_duracao(time.time() - psutil.boot_time()),
        servidor_tempo=formatar_duracao(time.time() - INICIO_SERVIDOR),
    )


@app.route("/acao/<nome>", methods=["POST"])
def acao(nome):
    if nome not in ACOES:
        return jsonify(mensagem="Ação não permitida"), 404
    try:
        subprocess.Popen(ACOES[nome]["comando"])
        return jsonify(mensagem=ACOES[nome]["nome"] + ": feito!")
    except Exception as erro:
        return jsonify(mensagem="Deu erro: " + str(erro)), 500


SCRIPT_DIGITAR = r"""
Add-Type -AssemblyName System.Windows.Forms
Start-Sleep -Milliseconds 800
$t = [regex]::Replace($env:TEXTO_PAINEL, '([+^%~(){}\[\]])', '{$1}')
$t = $t -replace '\r?\n', '{ENTER}'
[System.Windows.Forms.SendKeys]::SendWait($t)
"""


@app.route("/digitar", methods=["POST"])
def digitar():
    """Digita o texto na janela que estiver ativa no PC (usa o PowerShell do Windows)."""
    texto = (request.get_json(silent=True) or {}).get("texto", "")
    if not isinstance(texto, str) or not texto:
        return jsonify(mensagem="Nada pra digitar"), 400
    if len(texto) > 200:
        return jsonify(mensagem="Texto grande demais (máximo 200 caracteres)"), 400
    try:
        # O texto vai por variável de ambiente, nunca dentro do comando, pra não dar brecha.
        env = dict(os.environ, TEXTO_PAINEL=texto)
        subprocess.Popen(
            ["powershell", "-NoProfile", "-STA", "-Command", SCRIPT_DIGITAR],
            env=env,
            creationflags=getattr(subprocess, "CREATE_NO_WINDOW", 0),
        )
        return jsonify(mensagem="Enviado!")
    except Exception as erro:
        return jsonify(mensagem="Deu erro: " + str(erro)), 500


# --------------------------- iniciar ---------------------------
if __name__ == "__main__":
    SENHA = carregar_senha()
    porta = porta_livre(5000)
    if porta is None:
        print("\nNão achei nenhuma porta livre entre 5000 e 5010. Feche outros programas e tente de novo.\n")
        raise SystemExit(1)

    print("\n" + "=" * 56)
    print(" Painel no ar! Abra no navegador:")
    print("   No PC:      http://127.0.0.1:" + str(porta))
    print("   No celular: http://" + ip_local() + ":" + str(porta) + "   (mesmo wifi)")
    print(" Pra parar: Ctrl+C")
    print("=" * 56 + "\n")

    app.run(host="0.0.0.0", port=porta, debug=False)
