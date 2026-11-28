# Laboratório de Segurança em Python: Simulação Controlada e Defesa

> ⚠️ **Aviso Ético:** Este repositório tem fins exclusivamente educacionais, desenvolvido para o desafio da DIO em ambiente isolado e controlado. Os códigos de estudo em Python foram baseados nos exemplos apresentados nas aulas do desafio.

## 🎯 Objetivo
O objetivo deste projeto, desenvolvido em Python como parte de um desafio da DIO, é demonstrar em ambiente controlado o funcionamento conceitual de um *keylogger* e de um *ransomware*, além de registrar o que foi aprendido e destacar a importância de medidas de proteção contra esse tipo de ataque.

## 📁 Estrutura do Repositório
- `Ransomware/` — Simulação controlada de criptografia e recuperação de arquivos:
  - `test_files/` — Pasta com os arquivos de teste utilizados no exercício.
  - `ransomware.py` — Gera a chave com criptografia *Fernet*, criptografa os arquivos de teste e cria a mensagem de alerta simulada (`Leia isso.txt`).
  - `descriptografar.py` — Carrega a chave gerada, localiza os arquivos criptografados e realiza a descriptografia.
  - `chave.key` — Arquivo onde a chave de criptografia é armazenada durante o teste.
  - `Leia isso.txt` — Mensagem de "resgate" simulada do laboratório.
- `keylogger/` — Simulação controlada de captura de entrada em ambiente de teste:
  - `keylogger_email.py` — Registra as teclas digitadas em arquivo de teste e Realiza o envio automático do registro por e-mail a cada 60 segundos no cenário simulado.
- `README.md` — Documentação do projeto, reflexões sobre defesa e aprendizados.

## 🛡️ Reflexão sobre Defesa
- **Antivírus / EDR:** fica de olho no que os programas estão fazendo no computador. Se um script desconhecido tenta criptografar vários arquivos de uma vez (como no `ransomware.py`) ou gravar tudo o que você digita escondido, o antivírus percebe o comportamento estranho e bloqueia.
- **Firewall:** controla o que entra e o que sai da sua rede. Mesmo que um keylogger tente enviar seus dados por e-mail (como no `keylogger_email.py`), o firewall pode impedir que essa conexão aconteça.
- **Sandboxing:** é abrir um arquivo suspeito dentro de um ambiente isolado (como uma máquina virtual de testes). Se for um ataque, o estrago fica preso ali e não chega nos seus arquivos reais.
- **Conscientização do usuário:** é saber desconfiar de golpes, links falsos e anexos estranhos. Na prática, muitos ataques só dão certo porque alguém baixou e abriu um arquivo sem perceber o risco.

## 💡 Principais Aprendizados
Com este desafio, pude entender na prática como funcionam a criptografia de arquivos e a captura de teclas, percebendo que poucas linhas de Python já bastam para simular ataques que passam facilmente despercebidos. O exercício também reforçou a importância de sempre testar esse tipo de código em pastas dedicadas e ambientes isolados para evitar acidentes. Por fim, ficou claro que nenhuma ferramenta protege sozinha: a melhor defesa é unir sistemas de segurança, backups em dia e atenção no uso diário do computador.
