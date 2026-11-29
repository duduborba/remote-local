# remote-local
projeto que fiz pra faculdade
# Meu painel

Site simples, feito em Python (Flask), que monitora e controla um PC Windows pelo navegador, inclusive pelo celular na mesma rede wifi.

## O que faz
- Mostra uso de CPU e memória em tempo real
- Mostra há quanto tempo o PC e o servidor estão ligados e a última sessão
- Abre a calculadora e o bloco de notas, e bloqueia a tela
- Digita texto no PC a partir do celular
- Tudo protegido por senha

## Como rodar
1. Instale o Python.
2. Instale as bibliotecas: `python -m pip install -r requirements.txt`
3. Rode: `python app.py`
4. Na primeira vez ele pede uma senha e salva em `senha.txt` (esse arquivo fica só no seu PC).
5. Abra o endereço que aparecer no terminal. No celular, use o endereço da linha "No celular" (tem que estar no mesmo wifi).

## Aviso de segurança
O painel executa ações no PC. Use só na sua rede de casa, com uma senha forte, e não exponha na internet sem proteção extra.
