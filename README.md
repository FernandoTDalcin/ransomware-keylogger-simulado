# 🛡️ Simulação de Malware: Ransomware e Keylogger

Projeto desenvolvido como desafio do bootcamp **Santander - Cibersegurança do Zero à Prática**, com o objetivo de estudar, na prática, o funcionamento de dois tipos de malware muito comuns — **Ransomware** e **Keylogger** — e refletir sobre como se proteger deles.

> ⚠️ **Sobre este repositório:** este projeto tem caráter **exclusivamente educacional**. Aqui não há código funcional de ransomware ou keylogger — apenas a documentação do que foi estudado durante o curso, explicando os conceitos, o raciocínio por trás de cada etapa dos exemplos apresentados em aula e as formas de defesa contra esse tipo de ameaça.

---

## 📑 Índice

- [Objetivo](#-objetivo)
- [1. Ransomware](#1-ransomware)
- [2. Keylogger](#2-keylogger)
- [3. Como se proteger desses ataques](#3-como-se-proteger-desses-ataques)
- [Conclusão](#-conclusão)

---

## 🎯 Objetivo

Entender, de forma prática e guiada, como ransomwares e keyloggers funcionam por dentro: quais etapas eles seguem, por que são eficazes e perigosos, e — principalmente — quais medidas de segurança ajudam a prevenir e detectar esse tipo de ataque.

Durante as aulas do bootcamp, foram apresentados exemplos de código em Python que simulam esses comportamentos em ambiente controlado. A proposta deste repositório é documentar esse aprendizado, não reproduzir ou distribuir os códigos.

---

## 1. Ransomware

Um **ransomware** é um malware que bloqueia o acesso da vítima aos próprios arquivos — geralmente criptografando-os — e, em seguida, exibe uma mensagem exigindo pagamento (o "resgate") para supostamente devolver esse acesso.

### Lógica do exemplo estudado

O exemplo apresentado em aula segue, em linhas gerais, este fluxo:

1. **Geração de chave** — o programa cria uma chave criptográfica que será usada para cifrar os arquivos.
2. **Armazenamento da chave** — essa chave é salva em um arquivo local, para que possa (no exemplo de estudo) ser reutilizada depois na descriptografia.
3. **Criptografia dos arquivos** — o script percorre uma pasta de teste e cifra os arquivos encontrados nela, tornando-os inacessíveis sem a chave.
4. **Mensagem de resgate** — ao final, é gerado um arquivo de texto avisando a vítima de que os dados foram criptografados e pedindo um pagamento para "liberá-los".

Também foi apresentado o processo inverso: um script de descriptografia, que usa a chave salva para reverter o processo e devolver o acesso aos arquivos — demonstrando, na prática, por que a chave é a peça central de todo o ataque.

### Principais aprendizados

- A criptografia é a mesma tecnologia usada para proteger dados — mas, nas mãos erradas, vira uma arma de extorsão.
- Sem a chave correta, não existe "atalho" para recuperar os arquivos cifrados, o que mostra por que **backups** são a defesa mais eficaz contra esse tipo de ataque.
- Um script relativamente curto e simples é capaz de causar um impacto enorme em uma máquina sem proteção.

---

## 2. Keylogger

Um **keylogger** é um programa que registra, de forma oculta, as teclas digitadas pelo usuário. Na prática, pode ser usado para capturar senhas, mensagens e qualquer outra informação sensível digitada no computador.

### Lógica do exemplo estudado

O exemplo em Python utilizado no curso se baseia na biblioteca `pynput`, responsável por "escutar" os eventos de teclado do sistema operacional. De forma resumida:

1. **Captura das teclas** — o programa monitora continuamente as teclas pressionadas.
2. **Registro em arquivo** — cada tecla capturada é escrita em um arquivo de log (`log.txt`), com tratamento especial para teclas como espaço, Enter, Tab e Backspace, deixando o texto registrado mais legível.
3. **Filtragem de ruído** — teclas que não agregam informação útil ao ataque (como Shift, Ctrl, Alt) são ignoradas, tornando o log mais "limpo" e focado no que realmente importa para quem está atacando.
4. **Execução discreta** — o uso da extensão `.pyw` no Windows permite rodar o script sem abrir uma janela de terminal visível, dificultando a percepção de que o programa está em execução.
5. **Exfiltração dos dados** — periodicamente, o conteúdo capturado é enviado por e-mail (via SMTP, usando uma conta de Gmail no exemplo) para um endereço controlado pelo atacante, e o log local é limpo para reiniciar a captura.

### Entendendo a parte do envio por e-mail

Essa é a etapa que transforma o keylogger em uma ferramenta de **exfiltração remota de dados** — ou seja, o atacante não precisa ter acesso físico nem remoto contínuo à máquina da vítima para recuperar as informações capturadas:

- O script guarda, em memória ou em arquivo, tudo o que foi digitado em um intervalo de tempo.
- De tempos em tempos, ele se conecta a um servidor de e-mail (SMTP) usando uma conta de e-mail configurada previamente pelo atacante.
- Ele monta uma mensagem com o conteúdo capturado e a envia automaticamente para outro e-mail, também definido pelo atacante.
- Depois do envio, o conteúdo já enviado é apagado da memória/arquivo local, e o ciclo de captura recomeça.

Na prática, é o mesmo princípio de qualquer envio automático de e-mail por script (como notificações de sistema) — a diferença é a **intenção maliciosa** e o fato de a vítima nunca ser informada de que isso está acontecendo.

### Principais aprendizados

- O risco de um keylogger não está só em registrar o que é digitado, mas em **enviar** essa informação para fora da máquina sem o conhecimento do usuário.
- Pequenos detalhes de engenharia (ignorar teclas irrelevantes, rodar sem janela visível) são usados propositalmente para aumentar a furtividade do ataque.
- Esse tipo de malware reforça a importância de soluções de segurança que monitoram conexões de rede suspeitas, não apenas arquivos no disco.

---

## 3. Como se proteger desses ataques

| Medida | Como ajuda |
|---|---|
| **Antivírus/EDR atualizado** | Identifica e bloqueia assinaturas e comportamentos maliciosos conhecidos antes que causem dano. |
| **Firewall** | Controla conexões de entrada e saída, podendo bloquear comunicações suspeitas — como o envio de dados para um e-mail ou servidor desconhecido. |
| **Backups regulares** | Principal defesa contra ransomware: com uma cópia segura e offline, os arquivos podem ser recuperados sem precisar pagar o resgate. |
| **Cuidado com arquivos desconhecidos** | Evitar baixar ou executar anexos e programas de fontes não confiáveis, especialmente recebidos por e-mail. |
| **Sandboxing** | Testar arquivos suspeitos em ambientes isolados, sem colocar o sistema principal em risco. |
| **Conscientização do usuário** | Boa parte dos ataques começa com phishing ou engenharia social — treinar o olhar crítico do usuário reduz bastante o risco. |
| **Monitoramento de rede e processos** | Observar conexões incomuns e processos desconhecidos ajuda a identificar exfiltração de dados em andamento. |

---

## ✅ Conclusão

Este desafio ajudou a entender, na prática, como dois tipos de malware bastante conhecidos — Ransomware e Keylogger — funcionam por trás das manchetes: o Ransomware usando criptografia para sequestrar arquivos e extorquir a vítima, e o Keylogger capturando e exfiltrando dados digitados sem que o usuário perceba.

Mais do que o funcionamento técnico, o maior aprendizado foi perceber como pequenas decisões de design (deixar um processo invisível, automatizar o envio de dados) são usadas deliberadamente para tornar um ataque mais eficaz — e por que medidas como backup, firewall, antivírus e conscientização do usuário continuam sendo as defesas mais importantes contra esse tipo de ameaça.

---

## 🎓 Créditos

Projeto desenvolvido durante o bootcamp **Santander - Cibersegurança do Zero à Prática** (DIO), como parte do desafio de documentação sobre simulação de malwares.
