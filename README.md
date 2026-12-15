# Jarvis v2

Assistente de voz e texto para **Windows** que controla o computador por comandos em português. Ele ouve a palavra de ativação **"Jarvis"**, entende o pedido, executa a ação e responde em voz alta.

Versão atual: **1.0.4**

## O que o Jarvis faz

| Área | Exemplos de comandos |
| :--- | :--- |
| **Aplicativos e janelas** | "abre o Discord", "fecha o Chrome", "traz o Spotify para frente", "abre as configurações" |
| **Vários monitores** | "abre o Brave no 2º monitor", "joga o Discord para o monitor 2" |
| **Spotify** | "toca Blinding Lights", "toca algo relaxante", "próxima", "adianta 30 segundos", "transfere para o celular", playlists, fila e músicas salvas |
| **Volume e mídia** | "aumenta o volume", "volume em 40", "pausa a música", "muda o volume" |
| **Sites e pesquisa** | "abre o YouTube", "pesquisa no Google...", previsão do tempo e busca na web |
| **Google** | Ler e-mails do Gmail (inclusive códigos de verificação) e consultar/criar eventos na Agenda |
| **Timers e alarmes** | "cria um timer de 10 minutos", "define um alarme para as 7", listar e cancelar |
| **Sistema** | "como está o PC", CPU, RAM e disco, bloquear a tela, desligar/reiniciar (com confirmação) |
| **Área de transferência** | Analisar e resumir o texto copiado |
| **Hora** | "que horas são" |

Pedidos compostos funcionam: *"abre o Discord e toca uma música"*.

## Como funciona

```text
Wake word "Jarvis" (offline) → gravação → transcrição (Groq Whisper / Gemini)
   → comandos locais (sem IA)  ou  roteador de ferramentas → IA (Gemini / Groq)
   → ação no Windows → resposta falada (Piper TTS, offline)
```

- **Ativação offline:** palavra de ativação com `sherpa-onnx`, com ajuste de sensibilidade na interface.
- **Comandos locais:** hora, volume, mídia, bloquear tela, abrir/fechar app e timers simples são resolvidos sem chamar a IA, para ser mais rápido e gastar menos tokens.
- **Roteador de ferramentas:** para pedidos que precisam da IA, só as ferramentas do assunto (Windows, Spotify, Web, Google, timers) são enviadas ao modelo.
- **IA:** Gemini (padrão) ou Groq, com modelo reserva automático em caso de limite de uso.
- **Voz:** transcrição pela API; resposta por voz brasileira local (`pt_BR-faber-medium`).
- **Interface:** janela com configurações, bandeja do sistema, atalho global de teclado e início junto com o Windows.

## Segurança

- Chaves e segredos do `.env` são protegidos com a **DPAPI do Windows**.
- Ações sensíveis (desligar, reiniciar, criar evento) exigem **confirmação** por voz.
- Códigos de verificação lidos do e-mail nunca são falados nem exibidos; o Jarvis apenas copia e confirma.
- O Jarvis não fecha processos do sistema nem a si mesmo.
- O instalador e as atualizações são verificados por assinatura, tamanho e SHA-256.

## Requisitos

- Windows 10/11
- Python 3.12
- Microfone
- Chave de API do **Gemini** e/ou **Groq**
- (Opcional) Conta **Spotify** (Client ID) e credenciais OAuth do Google para Gmail/Agenda

## Instalação e uso

```powershell
python -m venv .venv
.\.venv\Scripts\pip install -r programa\requirements.txt
```

Depois, inicie com um dos atalhos:

- `Iniciar Jarvis GUI.bat`: interface gráfica (recomendado)
- `Iniciar Jarvis v2.bat`: modo console

Na primeira execução, o onboarding da interface ajuda a configurar as chaves. As configurações ficam no arquivo `.env` (nunca vá para o Git):

| Variável | Para que serve |
| :--- | :--- |
| `GEMINI_API_KEY` / `GROQ_API_KEY` | Chaves de IA |
| `SPOTIPY_CLIENT_ID` | Integração com o Spotify |
| `IA_PROVEDOR` | `gemini` ou `groq` |
| `GEMINI_MODELO` / `GEMINI_MODELO_FALLBACK` / `GROQ_IA_MODELO` | Modelos usados |
| `DETECTOR` / `TRANSCRICAO` | Motor de ativação e de transcrição |
| `SENSIBILIDADE_ATIVACAO` | 0–100 (padrão 50), sensibilidade da palavra "Jarvis" |
| `MICROFONE_NOME` | Microfone usado |
| `ATALHO_GLOBAL` / `ATALHO_TECLADO` | Atalho de teclado para ativar |
| `STT_VOCABULARIO_EXTRA` | Palavras extras para melhorar o reconhecimento de voz |

## Estrutura do projeto

```text
programa/
├── assistente.py            # Núcleo: voz, IA, Spotify, apps, TTS
├── gui.py                   # Interface gráfica (Tkinter)
├── comandos_locais.py       # Comandos instantâneos sem IA
├── roteador_ferramentas.py  # Seleção de ferramentas por assunto
├── ferramentas_*.py         # Windows, web, Google, sistema, timers, clipboard
├── seguranca.py             # Confirmações e proteção de segredos
├── atualizador.py           # Atualização automática
└── tests/test_jarvis.py     # Testes
build/                       # PyInstaller, Inno Setup e publicação de releases
obsidian-vault/              # Documentação interna resumida do projeto
```

## Testes

```powershell
python -m unittest programa\tests\test_jarvis.py
```

Execute com o Python do ambiente (`.venv`) que tem as dependências instaladas.

## Atualizações e releases

Veja [ATUALIZACOES.md](ATUALIZACOES.md) para gerar o instalador e publicar novas versões.
