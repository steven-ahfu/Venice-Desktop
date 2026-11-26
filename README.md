# Venice Desktop

A **lightweight, open-source, telemetry-free** desktop client for the [Venice.ai](https://venice.ai) API, inspired by Claude Desktop: chat, **coding agent**, **web search**, **images, video and music**, **voice**, **end-to-end encryption**, **PDFs**, and **MCP servers**. Available for macOS, Windows, and Linux.

> An independent project, not affiliated with Venice.ai. Derived from [Mistral Desktop](https://github.com/r0mish/Mistral-Desktop) (same Tauri 2 + Rust architecture).

![Chat](docs/screenshot-chat.png)

## Why Venice?

Venice runs many of its open-weight models (GLM, Qwen, DeepSeek, Llama, Venice Uncensored, etc.) **without retaining requests**. The client indicates whether each model is:

- **Private**: hosted by Venice with zero data retention (by default, only these models are displayed).
- **◐ Anonymized**: models from third-party providers (OpenAI, Anthropic, Google, xAI, etc.). Requests are forwarded without your identity but remain subject to the provider's policies. These models can be enabled under Settings → General → Privacy.

## Features

### Chat

- **Streaming responses**, stoppable at any time (■ button or `Esc`).
- **Markdown rendering**: tables, lists, syntax-highlighted code blocks with a "Copy" button.
- **Model reasoning** for models that expose it (`reasoning_content` or `<think>` tags), displayed in collapsible blocks.
- Attachments: **images** (vision models), **PDFs**, and **text/code files**, via upload, drag-and-drop, or paste.
- Model list retrieved from the API: name, context window, pricing, vision, reasoning, and uncensored capabilities. **Automatic** selects Venice's recommended model.
- Local conversation history: **full-text search**, renaming, deletion, date grouping, message editing, and response regeneration.
- **Multiple saved system instructions** (role, tone, format, etc.), selectable per conversation, with a configurable default for new conversations.
- **Venice Characters**: select "Choose a character..." from the instructions menu and search the public catalog. The selected character replaces your instructions for the conversation.
- **Message template library**: type `/` in the input field to insert a saved template (Settings → General).
- **Reasoning effort** (low / medium / high) for supported models.
- **Message branching**: editing a question or regenerating a response creates a branch. Navigate between versions using ‹ 1/3 › arrows.
- **Two-model comparison**: select a second model in the composer, view responses side by side, and choose which response to keep as context for subsequent messages.
- Temperature, maximum tokens, and **Markdown export** (including sources).
- **Read responses aloud** (speaker button, Kokoro by default, French voice `ff_siwis`).

### End-to-End Encryption (E2EE)

Models marked **🔐 E2EE** run inside a hardware enclave (Intel TDX + NVIDIA GPU): even Venice cannot see your messages.

- **Locally verified attestation** before the first request: valid TDX quote type, enclave not running in debug mode, **your nonce** and **the enclave's key** bound to the quote (REPORTDATA), and Venice's verification results checked.
- Each message is **encrypted on your machine** using the enclave's key (ECDH secp256k1, HKDF-SHA256, AES-256-GCM). Responses are encrypted using an ephemeral client key and decrypted only locally.
- Text only: no tools, web search, or images, as the enclave does not relay them.
- Limitation: the Intel certificate chain is not independently reverified locally (only nonce/key binding is verified).

### Image Generation

The **Image** button in the input area (Chat tab) turns your messages into image generation prompts.

![Images](docs/screenshot-image.png)

- Venice image models retrieved from the API, with **aspect ratios** selectable in the input area (1:1, 16:9, 9:16, etc., or formats required by the selected model).
- **1–4 variants** per generation, with displayed and reusable **seeds** for reproducible results.
- Negative prompts, **safe mode** (adult content blurring, enabled by default), and hidden watermarks.
- **Image viewer**: zoom using the mouse wheel, clicking, or `+`/`−`; actual size (`1`); pan with the mouse.
- From the viewer: **upscaling** (×2, ×4), **background removal** (transparent background), and **prompt-based editing** ("replace the sky with a sunset").
- **Gallery** of all generated images, with access to their original conversations.
- Regenerate and **save images** using a native Save As dialog. Images are stored within conversations and encrypted like other data.

### Video and Music

**Video** and **Music** toggles in the input area provide duration, format, resolution, sound, lyrics, and instrumental controls depending on the model.

The **estimated cost** is displayed before submission. Generation runs through a queue with progress tracking, after which the file is **retrieved and deleted from Venice**, stored locally in encrypted form, and available for export.

### Voice

- **Voice conversations**: hands-free mode, end-of-speech detection, transcription, spoken responses, and automatic return to listening.
- **Transcription of attached audio and video files**, with optional segment timestamps.
- **Voice cloning** (Settings → Tools) from a short audio sample, with cloned voices available for text-to-speech.

### Projects

Similar to Claude Desktop: grouped conversations sharing **instructions** and **reference files** (text, Markdown, code, CSV, PDF).

- Project selector at the top of the sidebar filters conversations. New conversations are assigned to the selected project.
- **Project working directory**: either a local directory or a directory on an **SSH server**.
- **Large projects** (over 60,000 characters): local BM25 passage retrieval sends only relevant excerpts. The model can also use the `search_project_files` tool.
- **Semantic search** (optional, disabled by default, Settings → Tools): finds passages relevant to a question even when they share no keywords, combined with BM25 through rank fusion. File chunks are embedded once using Venice's embeddings API (`text-embedding-bge-m3`, zero retention). The index remains **encrypted locally**, and only modified chunks are resubmitted.

### Web Search

The **Web** toggle in the input area supports four providers (Settings → Tools):

- **Venice** (default): API-integrated search (`venice_parameters.enable_web_search`), triggered automatically by the model or on every message, with **cited sources** and clickable numbered references.
- **Brave via Venice**: the `web_search` tool allows the model to formulate and execute multiple queries with **zero data retention** (ZDR).
- **Google via Venice**: same functionality, with anonymized queries.
- Self-hosted **SearXNG**.

`fetch_url` retrieves web pages from your machine. Local network addresses (routers, NAS devices, 10.x, 192.168.x, etc.) are **blocked** to prevent malicious pages from instructing the model to probe your LAN.

### Voice Dictation

Microphone button (`Ctrl/⌘+Shift+D`, `Esc` to cancel): native microphone capture and transcription through Venice.

- **Parakeet v3** by default, supporting 25 European languages.
- Optional **Whisper large v3**, with configurable language and custom vocabulary.
- Automatic fallback to Whisper if the selected model is rejected.
- Audio remains **in memory** (16 kHz mono WAV, never written to disk), with a maximum duration of 15 minutes.
- Optional **self-hosted transcription server** supporting any `/v1/audio/transcriptions`-compatible API (Speaches/faster-whisper, whisper.cpp, vLLM, etc.). The Venice API key is never transmitted to this server.

### PDF

**Local text extraction**: nothing is transmitted for document conversion.

Since Venice does not offer OCR, scanned PDFs are flagged. Process them using a local OCR tool such as [ocrmypdf](https://github.com/ocrmypdf/OCRmyPDF), or attach screenshots to a vision-capable model.

### Coding Agent (Code Tab)

![Code](docs/screenshot-code.png)

A Claude Code-style agent operates within a directory on your machine or an SSH server using a tool-calling model (Venice's recommended coding model by default).

- Tools: `list_files`, `read_file`, `search_files` (regex, respects `.gitignore`), `edit_file` (exact replacement), `write_file`, `run_command`, `git_status`, `git_diff`, `git_log`.
- **Color-coded diffs** before each modification, with command-by-command approval.
- Three permission levels per session: **Ask for Everything**, **Auto-Approve Edits**, and **Autonomous** (default, configurable under Settings → Code).
- **System access** ("System" button, disabled by default): access files outside the project using absolute paths (`/etc/fail2ban/jail.local`, etc.). Each write requires approval with a diff unless Autonomous mode is enabled.
- Access is **restricted to the selected directory** (`..` paths, absolute paths, and symlinks pointing outside the directory are rejected).
- **Instruction files**: `AGENTS.md` (open standard), `VENICE.md`, or `CLAUDE.md` in the project root are automatically read for each task, locally or over SSH. If none exists, the agent can generate one.
- **Shell**: Bash on macOS/Linux. On Windows, Git Bash if installed, otherwise PowerShell 7, then PowerShell 5.1.

### Remote SSH Servers

Code tab → **SSH Server...**: file reading, searching, editing, commands, and Git operations execute remotely.

- Uses the **system OpenSSH client**, respecting aliases, `ProxyJump`, keys, and options in `~/.ssh/config`.
- Authentication through **SSH keys/agents** or **password + 2FA code** (TOTP, PAM keyboard-interactive). Passwords can optionally be stored in the **system keychain**, never on disk or in command-line arguments.
- **Unknown hosts**: SHA256 fingerprints are displayed before establishing trust. Changed host keys are flagged.
- Connection reuse through ControlMaster on macOS/Linux, with reliable termination of remote process groups.

### Git

The **⎇** button (`Ctrl/⌘+G`) supports local and SSH-based repositories:

- Branch management.
- Modified files and diffs.
- Stage, unstage, and discard changes.
- **Commits with AI-generated messages**.
- Fetch, pull (`--ff-only`), and push.
- Commit history.

### MCP Servers

Configuration uses the **Claude Desktop format** (Settings → MCP):

```json
{
  "mcpServers": {
    "files": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/home/me/Documents"]
    },
    "remote": {
      "url": "https://mcp.example.org/mcp",
      "headers": {
        "Authorization": "Bearer TOKEN"
      }
    }
  }
}
```

- **stdio** and **Streamable HTTP** transports, supporting **MCP 2026-07-28** with automatic fallback (≤ 2025-11-25).
- Each tool call requires approval, with an "Always allow this tool" option.
- Unsupported: remote server OAuth (use an `Authorization` header instead), sampling, and elicitation.

### Agent Monitoring

- **Activity bar**: current phase, elapsed time, step number, and end-of-task summary with a **Continue** button.
- **Resilience**: automatic retries (up to 5 attempts, respecting `Retry-After`) for 429/5xx responses and network interruptions. Silent streams are terminated after 120 seconds.
- **Context meter** and **automatic compaction** at 80% utilization (summarized by the model).
- **Usage tracking**: tokens and estimated costs per conversation and per day, based on **API-published pricing** and Venice's billing model, including discounted context-cache reads, cache writes, and long-context pricing beyond model-specific thresholds. Each conversation sends its own cache key (`prompt_cache_key`) so that history resubmitted during agent steps can benefit from cached input pricing.
- **Venice subscription**: a meter at the bottom of the sidebar displays daily DIEM, subscription-included credits, or available balances. Settings → Usage shows balances available to the API key, daily reset times, tiers, and model rate limits. An optional **ADMIN API key** (required by Venice for `/billing`) enables daily DIEM utilization percentages, subscription credits consumed since the last renewal, and **actual billing statements** by day and model (7–90 days).
- **Alerts**: available balance (USD + subscription credits) below a configured threshold or estimated monthly budget exceeded (Settings → Usage).
- Signed **updates** (minisign), which can be disabled.

### Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl/⌘+N` | New conversation |
| `Ctrl/⌘+1` / `2` | Chat / Code |
| `Ctrl/⌘+K` | Search |
| `Ctrl/⌘+B` | Toggle sidebar |
| `Ctrl/⌘+,` | Settings |
| `Ctrl/⌘+G` | Git panel |
| `Ctrl/⌘+Shift+D` | Voice dictation |
| `Esc` | Stop |

**Global shortcut**: `Ctrl/⌘+Shift+Space` (configurable under Settings → General) brings the window to the foreground from any application and starts a new conversation. Under Wayland, the desktop environment may block global shortcuts.

## Privacy and Security

| Area | Implementation |
| --- | --- |
| Telemetry | None. The only unsolicited request is an anonymous update check (`api.github.com`), which can be disabled. |
| Models | **Private models only** by default (hosted by Venice with zero retention). Third-party models are marked ◐ and hidden until explicitly enabled. |
| Venice system prompt | Disabled by default (`include_venice_system_prompt: false`), so only your instructions apply. |
| API key | Stored in the **system keychain** (Keychain, Credential Manager, Secret Service/KWallet). Falls back to the `VENICE_API_KEY` environment variable. Optional ADMIN key for billing statements is also stored in the keychain or supplied through `VENICE_ADMIN_KEY`, and is used only for read-only `/billing` requests. |
| Network requests | Executed **on the Rust side** using the system certificate store. API keys are never exposed to the WebView. Destinations include the configured API URL, optional SearXNG instance, pages retrieved by `fetch_url`, configured MCP servers, and the transcription server. |
| Conversations | Local JSON files, never synchronized, **encrypted by default** using XChaCha20-Poly1305 with a 256-bit key stored in the system keychain. Includes conversations, generated images, indexes, projects, and `mcp.json`. A recovery key can be saved to your password manager under Settings → General. |
| Backups | Export/import all data using a **passphrase-encrypted** `.vdbk` file (Argon2id with 64 MiB + XChaCha20-Poly1305, authenticated header), independent of the system keychain, allowing migration between computers. API keys are never included. Imported data is re-encrypted using the local key. |
| E2EE | 🔐 models use locally verified enclave attestation and encrypt messages before they leave the machine. See above. |
| WebView | Strict CSP (no remote resources, preventing tracking pixels), HTML sanitized using DOMPurify, and links opened in the system browser. |
| Coding agent | Directories can only be authorized through the native file dialog or a validated SSH connection. In **Autonomous** mode, commands execute with your permissions without confirmation. Use only with trusted projects. |
| Voice | Microphone is active only during recording or voice conversations. Audio remains in memory. Speech synthesis is played from memory and never saved. |
| Generated media | Video and music files are deleted from Venice immediately after retrieval (`delete_media_on_completion`) and stored locally in encrypted form. |
| Self-hosting | Configurable API URL supporting any OpenAI-compatible server (vLLM, Ollama, llama.cpp, etc.), such as `http://localhost:11434/v1`. Unencrypted HTTP is accepted only on `localhost`. With SearXNG, local PDF extraction, and a local transcription server, **100% local operation** is possible (image generation, speech synthesis, and integrated search require the Venice API). |

Local storage locations:

| OS | Data (conversations, authorized directories) | Settings (`settings.json`, `mcp.json`) |
| --- | --- | --- |
| Linux | `~/.local/share/dev.r0mish.venice-desktop/` (+ `projects/`) | `~/.config/dev.r0mish.venice-desktop/` |
| macOS | `~/Library/Application Support/dev.r0mish.venice-desktop/` | Same |
| Windows | `%APPDATA%\dev.r0mish.venice-desktop\` | Same |

## Installation

### Binaries

Installers are available under [Releases](https://github.com/r0mish/Venice-Desktop/releases):

- `_arm64.dmg`: macOS Apple Silicon (M1–M4; no Intel version).
- `.exe` / `.msi`: Windows.
- `.deb`, `.rpm`, and `.AppImage`: Linux.

A release is automatically built and published for all operating systems whenever a previously unpublished version (`version` in `src-tauri/tauri.conf.json`) reaches `main`.

Manual releases can also be triggered through Actions → Release → Run workflow.

The binaries are unsigned:

- **macOS** (ad hoc signature, no Apple developer account): macOS blocks the application on its first launch. Open System Settings → Privacy & Security → Open Anyway, or run:

  ```bash
  xattr -cr "/Applications/Venice Desktop.app"
  ```

- **Windows**: SmartScreen → More Info → Run Anyway.

### Signed Updates (Maintainers)

Run once:

```bash
npx @tauri-apps/cli signer generate -w ~/.tauri/venice-desktop.key
```

Then configure the GitHub repository under Settings → Secrets and variables → Actions:

- Secret `TAURI_SIGNING_PRIVATE_KEY`: contents of `~/.tauri/venice-desktop.key`.
- Secret `TAURI_SIGNING_PRIVATE_KEY_PASSWORD`: the chosen password.
- Variable `TAURI_UPDATER_PUBKEY`: contents of `~/.tauri/venice-desktop.key.pub`.

Everything works without these keys, but updates must be downloaded manually.

### Building from Source

Prerequisites: stable [Rust](https://rustup.rs), Node.js ≥ 20, and the following dependencies on Linux:

```bash
# Debian / Ubuntu
sudo apt install libwebkit2gtk-4.1-dev libayatana-appindicator3-dev librsvg2-dev libssl-dev libasound2-dev build-essential

# Fedora
sudo dnf install webkit2gtk4.1-devel libappindicator-gtk3-devel librsvg2-devel openssl-devel alsa-lib-devel
```

```bash
npm ci
npm run tauri dev      # Development
npm run tauri build    # Installers in src-tauri/target/release/bundle/
```

## Architecture

```
src/                    Interface (TypeScript, no framework)
  main.ts               Startup, keyboard shortcuts
  state.ts, ui.ts       Shared state, notifications, theme, models
                        (privacy, automatic selection)
  sidebar.ts            Sidebar: conversations, search, projects
  chrome.ts, thread.ts  Header, composer (Web, Image, format),
                        message thread, sources
  run.ts                Submission, agent loop (streaming, tools,
                        approvals, context), image generation
  speech.ts             Text-to-speech
  voice-ui.ts           Voice conversations
  branches.ts           Message versions
  lightbox.ts           Image viewer
  gallery-ui.ts         Image gallery
  characters-ui.ts     Venice Characters
  templates-ui.ts      Message templates
  budget.ts             Budget alerts
  attachments.ts        Attachments (images, PDFs, text)
  settings-ui.ts        Settings
  plan.ts               Venice subscription meter and billing
  updates-ui.ts         Application updates
  agent.ts              System prompts, API conversion,
                        approval policies, tool cards
  markdown.ts           marked + highlight.js + DOMPurify
  api.ts                Typed IPC calls to Rust
  projects-ui.ts        Projects (instructions, reference files)
  dictation.ts          Voice dictation
  ssh-ui.ts, git-ui.ts  SSH servers, Git panel

src-tauri/src/
  lib.rs                Tauri commands, keychain, cancellation,
                        PDFs, images, voice
  venice.rs             HTTP client: streaming chat
                        (venice_parameters, citations, <think>),
                        models, search, transcription,
                        text-to-speech, images, balances
  tools.rs              Tool registry and execution
  workspace.rs          Coding tools confined to project directories
  web.rs                SearXNG, web page retrieval
                        (local network protection)
  mcp.rs                MCP stdio / HTTP client, dual protocol generations
  storage.rs            Atomic JSON storage, Markdown export,
                        full-text search
  vault.rs              Local encryption (XChaCha20-Poly1305,
                        key stored in keychain)
  e2ee.rs               End-to-end encryption: TDX attestation,
                        ECDH secp256k1, AES-GCM
  backup.rs             Passphrase-encrypted backups (Argon2id)
  semantic.rs           Semantic search: embeddings,
                        incremental encrypted index
  plan.rs               Subscription: key balances and limits,
                        credits since last renewal
  textsearch.rs         Local search: full-text, chunking,
                        BM25 ranking
  knowledge.rs          Project reference files:
                        complete documents or relevant excerpts
  audio.rs              Microphone capture (cpal),
                        16 kHz resampling, in-memory WAV
  target.rs, ssh.rs     Local or remote project directories (OpenSSH),
                        instruction files
  askpass.rs            SSH passwords and 2FA codes
                        (relayed SSH_ASKPASS, keychain)
  git.rs, shell.rs      Git, shell selection
                        (Bash, Git Bash, PowerShell)

e2e/                    End-to-end tests: the actual application
                        controlled through tauri-driver (WebDriver)
                        against a mock Venice server
                        (including a simulated E2EE enclave)
                        and real sshd servers
```

### Tests

```bash
cd src-tauri && cargo test                               # Rust unit tests
npx tauri build --debug --no-bundle                      # Linux: test application
xvfb-run -a npm run test:e2e                             # End-to-end tests (tauri-driver, WebKitWebDriver)
```

Tauri 2 uses the operating system's native WebView (WebKit, WebView2), resulting in a binary size of approximately **10–15 MB**, compared with approximately 150 MB for an Electron application.

## License

MIT
