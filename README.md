<img width="1920" height="1050" alt="chat_agentic" src="https://github.com/user-attachments/assets/25663366-4b24-4087-b676-ed43e4414a3e" />
<img width="1920" height="1047" alt="installer_agentic" src="https://github.com/user-attachments/assets/7a7c001f-0f23-47a7-8453-376cd2e45a77" />
<img width="1920" height="1047" alt="orch_agentic" src="https://github.com/user-attachments/assets/f62bd7c8-a157-4090-aaef-ddb489a0e77d" />


# 🤖 Agentic

**Multi-backend LLM chat workbench with a local, tool-using coding orchestrator.**

![Flutter](https://img.shields.io/badge/Flutter-3.19%2B-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.3%2B-0175C2?logo=dart&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Platforms](https://img.shields.io/badge/desktop-Windows%20%7C%20macOS%20%7C%20Linux-6E7681)
![License](https://img.shields.io/badge/license-MIT-3DA639)

Agentic is a Flutter **desktop** application that puts six LLM providers behind one chat UI and hands the model **real tools on your machine** through a local Python orchestrator: read / write / patch files, search a repository, run shell commands, query databases, execute `flutter analyze` / `pytest` / `ruff`, and commit with git.

The Flutter client owns the interface, persistence and session lifecycle. The orchestrator owns the agent loop, tool execution and sandbox policy. The two talk over a line-delimited JSON protocol on the subprocess's stdin/stdout — no HTTP server, no ports, no cloud relay.

---

## ✨ Highlights

| Area | What it gives you |
|------|-------------------|
| **Backends** | HuggingFace Inference, Ollama (local + cloud), Groq, Gemini, OpenRouter, GitHub Models — switchable per chat |
| **Agent loop** | Iterative tool calling with strict wire-format parsing, malformed-call repair, circuit breaker and retry handling |
| **Toolbox** | 30+ tools: filesystem, search, git, shell, web, database, plus Flutter / Python / Dart / Node validators |
| **Task flow** | Structured `plan → execute → report` mode; every plan step is mirrored into a live checklist in the UI |
| **Workflow Agents** | Two model slots — a *Reasoner* that does the work and an independent *User* agent that reviews it in auto-input mode |
| **Multi-session** | One orchestrator subprocess per open chat, so long runs in different conversations never block each other |
| **Project Explorer** | Folder tree with Dart/Python symbol extraction; drag any file, class or method into the prompt as a compact reference |
| **Context control** | Per-backend context windows, token-per-minute throttling, rolling context summaries for long chats |
| **Code-aware UI** | Markdown + syntax highlighting, thinking/reasoning panel, live orchestrator log, token counter, dark developer theme |
| **Safety** | Read-only sandbox mode, per-project discovery filters, command blocklist, file-size caps, append-only audit log |
| **Distribution** | Windows installer generated straight from the app's Developer panel (Inno Setup) |

---

## 🏗️ Architecture

    Flutter desktop UI (lib/)  ──  sidebar · chat view · settings · project explorer
             │
             │  ⇄  one JSON object per line on stdin
             │     answer + __RESPONSE_END__ on stdout, diagnostics on stderr
             ▼
    Python orchestrator (bin/)
             │
             ├── agent/loop/run_loop.py     agent loop · task protocol · history
             ├── agent/tools/registry.py    30+ tools · policy · audit · circuit breaker
             ├── agent/backends/            huggingface · ollama · groq · gemini ·
             │                              openrouter · github models
             ├── agent/core/policy.py       sandbox mode · blocklist · size caps
             └── agent/core/path_filter.py  discovery filters per project
             │
             │  REST (single dependency: requests)
             ▼
    HF Inference · Ollama · Groq · Gemini · OpenRouter · GitHub Models

**Request lifecycle**

1. The UI writes one JSON envelope to the orchestrator's stdin.
2. The orchestrator appends it to the session history, trims it against the model's context window, and calls the backend.
3. If the reply is a tool call it is parsed, policy-checked and executed locally; the result is fed back to the model.
4. When the model answers in prose, the text is written to stdout followed by a single `__RESPONSE_END__` line.
5. Diagnostics go to stderr, so they can never corrupt the response stream.

---

## 📁 Project structure

    agentic/
    ├── lib/                          # Flutter application (Dart)
    │   ├── main.dart                 # DB init, defaults, project restore, turn reaper
    │   ├── app.dart                  # MaterialApp, theme, exit teardown of all sessions
    │   ├── core/                     # Theme, API constants, prompt templates, helpers
    │   ├── data/                     # sqflite database, models, repositories
    │   ├── services/                 # Orchestrator manager, LLM backends, context
    │   │                             # summaries, project service, Ollama managers
    │   ├── statemanagement/          # StateManager + MethodListener pattern
    │   ├── ui/                       # screens/ (home, settings) and widgets/
    │   └── utils/                    # Cache, circuit breaker, logger, retry, perf monitor
    ├── bin/                          # Python orchestrator
    │   ├── orchestrator.py           # Single-agent CLI + interactive JSON protocol
    │   ├── orchestrator_multi.py     # Workflow Agents (Reasoner + User slots)
    │   ├── orchestrator_base.py      # Shared CLI plumbing (history, filters, DB config)
    │   ├── agent/
    │   │   ├── backends/             # huggingface, ollama, groq, gemini, openrouter, github
    │   │   ├── core/                 # Security policy, path filter, project context, state
    │   │   ├── loop/                 # run_loop, task protocol, tool detection, history
    │   │   ├── tools/                # fs_read, fs_write, git, shell, web, database,
    │   │   │                         # flutter, python_tools, registry
    │   │   ├── utils/                # IO protocol, audit, bootstrap, circuit breaker,
    │   │   │                         # rate limit, token estimator, session env
    │   │   └── prompts.py            # Prompt registry + XML override loader
    │   └── requirements.txt          # requests (the single HTTP dependency)
    ├── configs/prompts_config.xml    # Overrides for every model-facing prompt
    ├── installer/agentic.iss         # Inno Setup script generated by the Developer panel
    ├── test/                         # Flutter tests (flutter_test)
    ├── tests/                        # Python tests (pytest)
    ├── android/ ios/ linux/ macos/ windows/ web/   # Flutter platform shells
    └── pubspec.yaml

---

## 🚀 Getting started

### Prerequisites

- **Flutter** >= 3.19.0 ([install guide](https://docs.flutter.dev/get-started/install))
- **Dart** >= 3.3.0 (bundled with Flutter)
- **Python** >= 3.10 ([install guide](https://www.python.org/downloads/))
- At least one LLM backend:
  - A HuggingFace API token ([get one](https://huggingface.co/settings/tokens)), or
  - Ollama installed locally ([download](https://ollama.com)), or
  - A Groq API key ([get one](https://console.groq.com/keys)), or
  - A Google AI Studio API key ([get one](https://aistudio.google.com/app/apikey)), or
  - An OpenRouter API key ([get one](https://openrouter.ai/keys)), or
  - A GitHub PAT with `models:read` scope

### Install & run

    # 1. Clone
    git clone https://github.com/YOUR_USERNAME/agentic.git
    cd agentic

    # 2. Flutter dependencies
    flutter pub get

    # 3. Orchestrator dependencies (installs `requests`)
    python bin/orchestrator.py --install-deps

    # 4. Run the desktop app
    flutter run -d windows      # or: macos / linux

### Configure your backend

1. Launch the app
2. Open **Settings** (gear icon)
3. Choose your backend (HuggingFace, Ollama, Groq, Gemini, OpenRouter, or GitHub Models)
4. Enter your API key / configure the local server
5. Select a model
6. Start chatting!

The first launch seeds default model settings and asks for a **project folder**. That folder becomes the orchestrator's `--base-path`: the model can only touch files inside it, and the Project Explorer, git tools and discovery filters all resolve relative to it.

---

## 🔌 Backends

| Backend | API Key Required | Local/Cloud | Notes |
|---------|:---:|:---:|-------|
| HuggingFace | ✅ | Cloud | Default. Uses the HF Inference router |
| Ollama | ❌ (local) / ✅ (cloud) | Both | Local daemon (`:11434`) or Ollama Cloud for `*-cloud` models |
| Groq | ✅ | Cloud | Ultra-fast LPU inference |
| Gemini | ✅ | Cloud | Google AI Studio |
| OpenRouter | ✅ | Cloud | Routes to 100+ models, with a configurable context window |
| GitHub Models | ✅ (PAT) | Cloud | GitHub Models endpoint (`models:read` scope) |

Every backend is a **plain REST client** — the only Python dependency is `requests`. Per-backend knobs live in Settings:

- **Ollama** — base URL, API key, `num_ctx` (deliberately defaulted to 8192 to keep KV-cache RAM sane), `--temperature`.
- **OpenRouter** — context limit per model, so history trimming matches the real window instead of a generic 128K.
- **All backends** — temperature, max output tokens, tokens-per-minute budget (sliding-window limiter that sleeps before oversize calls), thinking / reasoning effort.

---

## 🛠️ Tool catalog

The model sees these tools grouped by category, and each one is executed under the active security policy.

| Category | Tools |
|----------|-------|
| **Filesystem** | `read_file`, `read_files`, `write_file`, `append_file`, `patch_file`, `delete_file`, `delete_files`, `move_file`, `create_directory`, `create_directories` |
| **Search** | `list_files`, `list_files_recursive`, `find_files`, `search_in_files` |
| **Git** | `git_status`, `git_branches`, `git_log`, `git_diff`, `git_checkout`, `git_commit` |
| **Flutter** | `flutter_analyze` |
| **Python** | `python_check`, `python_lint`, `python_format`, `python_test` |
| **Shell** | `run_command` |
| **Web** | `web_fetch`, `web_search` |
| **Database** | `db_query` |

Tools are registered with JSON schemas, arguments are normalized to workspace-relative paths before execution, results are truncated before they reach the audit log, and repeated failures trip a per-tool circuit breaker.

---

## 🔐 Safety & guardrails

| Guard | Behaviour |
|-------|-----------|
| **Base path confinement** | Every path argument is resolved inside the selected project folder; traversal outside it is rejected |
| **Sandbox mode** (`--sandbox`) | Disables `run_command` and all write/delete tools — read-and-search only, ideal for code review |
| **Command blocklist** | Configurable substrings that may never appear in a `run_command` call |
| **File-size cap** | Hard limit on content written by `write_file` / `append_file` (0 = unlimited) |
| **Discovery filters** | Include/exclude lists for directories and file globs, applied to every listing and search tool |
| **Audit log** | Append-only record of timestamp, tool, sanitized parameters and status (`logs/orchestrator_audit.log`) |
| **Secret redaction** | API keys are redacted before any argument is written to stderr or the audit log |
| **Per-chat logs** | Each session stamps stderr and audit entries with its chat id (`AGENTIC_SESSION_ID`) |

Read/write tools are intentionally **not** gated by the discovery filters: filters cut noise while the model explores, they are not a security wall. Base-path confinement and sandbox mode are the security wall.

---

## 🔁 Orchestrator protocol

The Flutter UI launches the orchestrator once per chat and speaks one JSON object per line:

    {"prompt": "Refactor the auth service", "new_session": false, "history": [],
     "task_mode": "open", "thinking": true, "effort": "medium", "request_id": "9f1c-..."}

| Field | Meaning |
|-------|---------|
| `prompt` | Current user turn |
| `new_session` | Reset the orchestrator-side conversation state |
| `history` | Visible chat turns, used to re-prime the model after a reset |
| `task_mode` | `open`, `user_input` or `auto_input` |
| `thinking` / `effort` | Reasoning controls for capable models |
| `request_id` | Echoed back untouched so a reply for an aborted turn can be discarded |
| `action: "shutdown"` | Control line: the loop leaves cleanly and flushes the audit log |

A completed turn is written to stdout in full, followed by a single line containing exactly `__RESPONSE_END__`. Everything diagnostic goes to stderr, which is why the UI can stream a live log panel without corrupting the answer.

---

## ⌨️ Orchestrator CLI

The orchestrator runs perfectly well on its own — useful for scripting or debugging the agent loop.

    # Interactive mode (exactly what the UI uses)
    python bin/orchestrator.py --backend ollama --model qwen2.5-coder:7b --interactive

    # One-shot: read a prompt from stdin, answer once, exit
    echo "List the files in lib/services" | python bin/orchestrator.py \
      --backend groq --groq-api-key YOUR_KEY --model llama-3.3-70b-versatile

    # Read-only code review
    python bin/orchestrator.py --backend gemini --gemini-api-key YOUR_KEY \
      --model gemini-2.5-flash --sandbox --interactive

    # Plain chat, no tool loop (for models without tool-calling support)
    python bin/orchestrator.py --backend openrouter --openrouter-api-key YOUR_KEY \
      --model anthropic/claude-sonnet-4 --disable-tools --interactive

Key flags:

| Flag | Default | Purpose |
|------|---------|---------|
| `--backend` | `huggingface` | `huggingface`, `ollama`, `groq`, `gemini`, `openrouter`, `github` |
| `--model` | — | Model id for the selected backend |
| `--base-path` | `.` | Root folder every tool is confined to |
| `--interactive` | off | JSON-per-line mode used by the UI |
| `--install-deps` | off | Install `requests` and exit |
| `--sandbox` | off | Read-only mode |
| `--disable-tools` | off | Bypass the tool loop entirely |
| `--task-mode` | `user_input` | `open`, `user_input`, `auto_input` |
| `--temperature` | `0.1` | Sampling temperature (lower = more deterministic tool calls) |
| `--max-tokens` | `32768` | Output cap; the UI setting always wins |
| `--tpm-limit` | `0` | Tokens-per-minute budget (0 = unlimited) |
| `--audit-log` | `logs/orchestrator_audit.log` | Audit destination; empty string disables it |
| `--filters-config` | — | Path to a discovery-filter JSON file |
| `--db-connections-config` | — | Path to a database-connection JSON file |
| `--hf-token`, `--groq-api-key`, `--gemini-api-key`, `--openrouter-api-key`, `--github-api-key`, `--ollama-api-key` | — | Provider credentials (redacted in logs) |
| `--ollama-base-url`, `--ollama-num-ctx` | `http://localhost:11434`, `8192` | Local daemon endpoint and context window |
| `--openrouter-context-limit` | `128000` | Context window used for history trimming |
| `--user-provider`, `--user-model`, `--user-api-key`, `--user-base-url`, `--user-num-ctx` | — | Second Workflow Agents slot (the reviewing *User* agent) |

`bin/orchestrator_multi.py` is the Workflow Agents entry point. It drives the same loop with two slots — `--reasoner-*` for the agent that works, `--user-*` for the agent that reviews — and adds `--reasoning-level`, `--max-iterations` and `--max-auto-rounds`.

    python bin/orchestrator_multi.py --reasoner-provider ollama --reasoner-model qwen2.5-coder:7b \
      --user-provider openrouter --user-model anthropic/claude-sonnet-4 \
      --task-mode auto_input --interactive

---

## 🗂️ Filesystem filters

Settings → Developer keeps four lists per project folder — excluded and included **directories** and **files**:

    {
      "exclude_dirs": ["node_modules", "build"],
      "include_dirs": ["lib", "bin"],
      "exclude_files": ["*.exe", "*.dll"],
      "include_files": ["*.dart", "*.py"]
    }

`--filters-config` points the orchestrator at that JSON. Semantics adapt to what you filled in:

- **Whitelist** — only includes set: just those paths (and their descendants) are discoverable.
- **Blacklist with overrides** — excludes and/or includes set: baseline noise dirs (`.git`, `__pycache__`, `.dart_tool`, `build`, `node_modules`, `.gradle`, …) plus your excludes are hidden, and includes punch holes back open. Exact-path matches win ties.
- **Default allow** — nothing set: only the baseline is enforced.

---

## 🗄️ Database connections

Settings → Developer → Database Connections lets you register SQLite files, MariaDB and SQL Server targets. The list is written to a JSON file passed via `--db-connections-config`, and the model reaches them through `db_query`. Credentials stay in the app's secure storage; only what the tool needs is handed to the subprocess.

---

## 🖥️ Project explorer

The sidebar explorer lists the active project with lazy directory expansion, extracts symbols from `.dart` and `.py` files, and supports a bounded search over names and symbols. Dragging a folder, file, class or method onto the chat input inserts a compact reference such as:

    @symbol lib/services/project_service.dart:42 — Future<void> init() async

References identify context without pasting file bodies into every prompt — the agent can read the path itself when it actually needs the source.

---

## 🧠 Prompts & context

- **Prompt registry** — `bin/agent/prompts.py` holds hardcoded defaults; `configs/prompts_config.xml` overrides any of them at runtime without touching code.
- **Task flow** — plans are emitted as structured tags, become checklist rows in SQLite, and update live as the agent moves through them.
- **Context summaries** — long conversations are rolled up into summaries that replace raw history, keeping the prompt inside the model's window.
- **Code context index** — an on-device index of the selected project so relevant files can be surfaced without a full re-read.
- **Budgets** — per-backend context window, max output tokens and a tokens-per-minute limiter are all enforced by the orchestrator before a request leaves the machine.

---

## 📦 Build & distribution

### Desktop builds

    flutter build windows --release
    flutter build macos --release
    flutter build linux --release

Build artifacts are placed in `build/`.

### Windows installer

Settings → Developer → Installer generates `installer/agentic.iss` (Inno Setup), builds the Windows release, and bundles both the app and the `bin/` orchestrator. Compile with the Inno Setup compiler:

    ISCC installer/agentic.iss

The output installer lands in the path configured in `installer/agentic.iss` (`installer/Output/` by default).

---

## 🧪 Testing

    # Flutter: static analysis + widget/unit tests
    flutter analyze
    flutter test

    # Python: syntax, lint and behaviour
    python -m pytest tests
    ruff check bin

The Dart suite under `test/` covers the orchestrator session state machine, turn ownership, git chip, home navigation and settings teardown; the pytest suite under `tests/` covers the IO protocol, tool registry/executor/schema, task protocol modes, token counting, session env and the Workflow Agents slots.

---

## 🩺 Troubleshooting

| Symptom | Fix |
|---------|-----|
| Model answers in prose but never calls tools | Use a model with solid tool-calling ability (≈7B+); small models frequently fail the strict wire format. Lower `--temperature` toward `0.1`. |
| Orchestrator exits immediately | Run `python bin/orchestrator.py --install-deps` and check the stderr panel in Settings → Orchestrator. |
| `run_command` refused | Sandbox mode is on, or the command matches the blocklist. |
| Tools cannot see a folder | Check the project folder is correct and the Developer filters do not exclude it. |
| History gets truncated too early | Raise the backend's context window (Ollama `num_ctx`, OpenRouter context limit) so trimming matches the real model. |
| Run seems stuck | Each chat has its own subprocess; check the live log panel for the last tool call. |

---

## 📝 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 🤝 Contributing

Contributions are welcome! Please read the [contributing guidelines](CONTRIBUTING.md) before opening a pull request.

---

## 📋 Changelog

See [CHANGELOG.md](CHANGELOG.md) for release history.

---

## ⚠️ Disclaimer

Agentic gives the LLM filesystem access on your machine through the Python orchestrator. **Use sandbox mode** (`--sandbox`) if you want read-only access. Always review what the model is doing — the audit log (`logs/orchestrator_audit.log`) records every tool call.

The software is provided "as is", without warranty of any kind. See the [LICENSE](LICENSE) for full terms.
