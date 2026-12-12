# 🛡️ Simulação Prática de Malwares em Python — Ransomware e Keylogger

![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Cryptography](https://img.shields.io/badge/Cryptography-Fernet-0A5C36?style=for-the-badge)
![Security](https://img.shields.io/badge/Ciberseguran%C3%A7a-Ambiente%20Controlado-C62828?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-2E7D32?style=for-the-badge)

> **⚠️ Aviso Ético e Educacional:** Todos os scripts e experimentos deste repositório foram desenvolvidos e executados **exclusivamente para fins educacionais e de análise defensiva** em um ambiente local controlado (`Projeto Snake` / `test_files`). A utilização dessas técnicas sem autorização explícita é ilegal e antiética.

---

## 📌 Visão Geral do Desafio

Este projeto corresponde ao desafio prático da formação em Cibersegurança da **Digital Innovation One (DIO)**, focado em compreender na prática como códigos maliciosos operam internamente e como construir defesas eficazes contra eles.

Em vez de apenas observar conceitos teóricos, o projeto aborda dois cenários clássicos em Python:
1. **Ransomware Simulado (`ransoware.py` e `descriptografar.py`):** Cifragem simétrica de arquivos em um diretório de testes isolado, geração de nota de resgate (`LEIA ISSO.txt`) e recuperação integral dos dados por meio da chave simétrica (`chave.key`).
2. **Keylogger Simulado (`keylogger.py`):** Monitoramento de eventos de teclado via `pynput`, filtragem de teclas modificadoras, mapeamento de teclas especiais e registro contínuo em arquivo (`log.txt`).
3. **Análise Defensiva e Documentação ABNT:** Reflexão sobre detecção, mitigação e prevenção, acompanhada de relatório técnico formatado conforme a **ABNT NBR 14724** (`Relatorio_ABNT_Simulacao_Malwares_Python.docx`).

---

## 🗂️ Estrutura do Repositório

```text
Projeto-Snake/
├── Keylogger/
│   ├── keylogger.py              # Script de captura de teclas em tempo real com pynput
│   └── log.txt                   # Arquivo de saída com os registros capturados
├── test_files/                   # Diretório isolado contendo arquivos-alvo fictícios
│   ├── dados_confidenciais.txt   # Arquivo de teste com campos estruturados
│   └── senhas.txt                # Arquivo de teste com credencial fictícia
├── ransoware.py                  # Script de geração de chave, cifragem e nota de resgate
├── descriptografar.py            # Script de reversão da cifragem usando chave.key
├── chave.key                     # Chave simétrica Fernet gerada na execução
├── LEIA ISSO.txt                 # Mensagem de resgate simulada gerada pelo script
├── Relatorio_ABNT_Simulacao_Malwares_Python.docx  # Relatório técnico nas normas ABNT
└── README.md                     # Documentação principal do projeto
```

---

## 🧠 Arquitetura e Funcionamento Técnico

### 1. Módulo de Ransomware (`ransoware.py` e `descriptografar.py`)

O módulo utiliza criptografia simétrica **Fernet** (da biblioteca `cryptography`), que combina **AES-128 no modo CBC** com autenticação **HMAC-SHA256** para garantir confidencialidade e integridade do dado cifrado.

* **Geração e carregamento da chave (`gerar_chave()` e `carregar_chave()`):** Gera uma chave aleatória segura via `Fernet.generate_key()`, salva em `chave.key` (`wb`) e a lê em modo binário (`rb`) durante a execução.
* **Descoberta de alvos (`encontrar_arquivos(diretorio)`):** Percorre o diretório `test_files` com `os.walk()` e monta a lista de caminhos completos, excluindo o próprio `ransoware.py` e arquivos com extensão `.key`.
* **Cifragem e restauração (`criptografar_arquivo()` e `descriptografar_arquivo()`):** Lê o conteúdo bruto em bytes (`rb`), aplica `f.encrypt(dados)` ou `f.decrypt(dados)` e sobrescreve o arquivo (`wb`).
* **Nota de resgate (`criar_mensagem_resgate()`):** Cria o arquivo `LEIA ISSO.txt` na raiz do projeto simulando a instrução de extorsão após a cifragem dos arquivos de teste.

### 2. Módulo de Keylogger (`keylogger.py`)

O script registra pressionamentos de teclas de forma contínua por meio de `pynput.keyboard.Listener`:

* **Conjunto `IGNORAR`:** Filtra teclas modificadoras (`Shift`, `Ctrl`, `Alt`, `Caps Lock`, `Cmd`) para reduzir ruído nos logs.
* **Callback `on_press(key)`:**
  * Tenta gravar `key.char` diretamente no arquivo `log.txt` (em `UTF-8` e modo append `"a"`).
  * Quando ocorre `AttributeError` (teclas não imprimíveis/especiais), trata individualmente `Key.space`, `Key.enter`, `Key.tab`, `Key.backspace`, `Key.esc` ou registra outras teclas especiais no formato `[nome_da_tecla]`.

---

## 📊 Evidências e Resultados Observados

| Cenário / Script | Ação Executada | Resultado / Comportamento Observado |
| :--- | :--- | :--- |
| `ransoware.py` | Execução sobre `test_files` | Exibiu `Ransoware executado! Arquivos criptografados!`, gerou `chave.key` e `LEIA ISSO.txt`, e transformou `dados_confidenciais.txt` em conteúdo cifrado em Base64. |
| `descriptografar.py` | Recuperação com `chave.key` | Exibiu `Arquivos descriptografados com sucesso!` e restaurou integralmente `senhas.txt` (`senha1: DIO_2025@hackers!@#`) e os campos de `dados_confidenciais.txt`. |
| `keylogger.py` | Digitação em editor externo | Capturou frases de teste (*"Bom dia!"*, *"Hoje é um lindo dia para tomar um café!"*, *"Olá a todos! :)"*) em `log.txt`, evidenciando comportamento de teclas de controle e acentuação. |

---

## 🛠️ Pré-requisitos e Execução em Ambiente Seguro

### Instalação das dependências
```bash
pip install cryptography pynput
```

### Execução do Ransomware Simulado (somente em `test_files`)
```bash
# Criptografa os arquivos dentro de test_files
python .\ransoware.py

# Restaura os arquivos originais usando a chave gerada
python .\descriptografar.py
```

### Execução do Keylogger Simulado
```bash
cd Keylogger
python .\keylogger.py
```
> Para encerrar a execução do `keylogger.py`, utilize `Ctrl + C` no terminal e inspecione o conteúdo gerado em `log.txt`.

---

## 🛡️ Estratégias de Defesa, Detecção e Mitigação

* **Monitoramento de Endpoint (EDR / Antivírus Comportamental):** Detecção de *hooks* globais de teclado, processos Python acessando ou alterando arquivos em lote e criação repentina de notas de resgate.
* **Política de Backups (Regra 3-2-1 e Imutabilidade):** Manter cópias isoladas (*offline* ou imutáveis) é o principal mecanismo para evitar perda definitiva de dados e eliminar a necessidade de pagar resgates.
* **Controle de Execução e Menor Privilégio:** Evitar execução rotineira com privilégios elevados e restringir scripts não confiáveis por políticas de aplicação.
* **Controle de Rede e Exfiltração:** Monitorar conexões de saída anômalas (como envio automatizado de logs via SMTP/HTTP) com firewall e soluções DLP.
* **Sandboxing e Conscientização:** Testar anexos e executáveis suspeitos em ambientes isolados e capacitar usuários contra *phishing* e engenharia social.

---

## 📄 Documentação Acadêmica (Normas ABNT)

O relatório completo com fundamentação teórica, metodologia, análise detalhada dos códigos e referências bibliográficas está disponível em:
* 📘 [Projeto Snake - Simulacao Malwares.pdf](Projeto Snake - Simulacao Malwares.pdf)

---

## 👩‍💻 Autora

> **Yngrid Trevisan Moreno**  
> Estudante de Análise e Desenvolvimento de Sistemas | Cibersegurança & Desenvolvimento  
> *Projeto desenvolvido como parte da formação prática da Digital Innovation One (DIO).*
