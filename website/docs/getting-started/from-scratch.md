---
sidebar_position: 2
title: "From-Scratch Setup"
description: "Install, configure, verify, and operate Hermes Agent from a clean machine."
---

# From-Scratch Setup

This guide takes a clean machine to a working Hermes Agent install, then adds the common layers people usually need: provider setup, tool verification, gateway, dashboard, updates, and recovery.

Use the [Quickstart](/getting-started/quickstart) if you want the shortest path. Use this page when you are installing for yourself, a team, a server, a bot, or a machine you will need to support later.

## What You Will Build

By the end, you should have:

- A working `hermes` command on your PATH
- A configured model provider with at least a 64K context window
- Valid config and secret files under the Hermes home directory
- A verified first chat and resumable session history
- Optional browser, dashboard, gateway, skills, and sandbox setup where needed
- A recovery path for updates, logs, diagnostics, and common failures

## Choose an Install Path

Pick one path and follow it all the way through.

| Situation | Recommended path | Notes |
|---|---|---|
| Personal Linux, macOS, WSL2, or Termux install | Git installer | Tracks `main` and provisions dependencies automatically |
| Native Windows install | PowerShell installer | Installs Python, Node.js, PortableGit, ripgrep, ffmpeg, and Hermes |
| Desktop-first usage | Desktop release installer | Uses the same backend install and data directories |
| Tagged release from PyPI | `pip install hermes-agent` plus `hermes postinstall` | Simple, but PyPI releases may lag `main` |
| Contributing or branch work | Manual source install | Use the repo checkout and editable install |
| Shared server or service account | Git installer as the target user | Keep per-user config in that user's Hermes home |

:::tip
Do not configure gateway, cron, voice, or remote terminal backends until a plain local chat works. Install, configure one provider, verify a chat, then add layers.
:::

## System Requirements

Hermes itself requires:

- Python 3.11 or newer
- A model provider or local endpoint with at least 64,000 tokens of context
- Network access to the selected provider, unless you are using a local model

The installers can provision most supporting tools automatically:

| Tool | Why Hermes uses it | Installer behavior |
|---|---|---|
| `uv` | Python provisioning and package installs | Installed automatically by managed installers |
| Node.js 22 | Browser tools, dashboard assets, WhatsApp bridge | Installed automatically by managed installers when possible |
| `ripgrep` | Fast file search | Installed automatically when possible |
| `ffmpeg` | Voice and audio conversion | Installed automatically when possible |
| Git or PortableGit | Clone, update, shell support on Windows | Required on Unix; provisioned on native Windows |
| Chromium / Playwright | Browser automation | Installed unless skipped |

## Install Hermes

### Linux, macOS, WSL2, or Termux

Run the one-line installer:

```bash
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
```

The installer clones Hermes, creates a virtual environment, installs dependencies, installs optional system tools when possible, creates the `hermes` command, and runs setup unless you skip it.

Common installer options:

```bash
# Skip the interactive setup wizard
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash -s -- --skip-setup

# Skip Chromium / Playwright browser installation
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash -s -- --skip-browser

# Install a specific branch
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash -s -- --branch my-branch

# Install into a specific code directory and Hermes home
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash -s -- --dir "$HOME/src/hermes-agent" --hermes-home "$HOME/.hermes"
```

After installation, reload your shell:

```bash
source ~/.bashrc
# or
source ~/.zshrc
```

Verify the command is visible:

```bash
hermes version
hermes doctor
```

### Native Windows

Open PowerShell and run:

```powershell
iex (irm https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.ps1)
```

The Windows installer installs or locates:

- `uv`
- Python 3.11
- Node.js 22
- `ripgrep`
- `ffmpeg`
- PortableGit, including Git Bash, when system Git is missing
- Hermes under `%LOCALAPPDATA%\hermes\hermes-agent`

Open a new PowerShell window after the installer finishes so the updated User PATH is loaded.

Useful Windows options when running a downloaded `install.ps1` file:

```powershell
.\install.ps1 -SkipSetup
.\install.ps1 -Branch my-branch
.\install.ps1 -HermesHome "$env:LOCALAPPDATA\hermes"
```

:::note
Native Windows supports the CLI, gateway, TUI, browser tool, cron, and MCP. The dashboard Chat tab that embeds the TUI uses a POSIX PTY and requires WSL2. The rest of the dashboard works natively.
:::

### Desktop App

If you prefer a native app first, download the latest desktop installer from [GitHub Releases](https://github.com/NousResearch/hermes-agent/releases/latest).

The desktop installer provisions the same backend dependencies and uses the same Hermes data directory as the CLI. You can use both the desktop app and terminal command against the same configuration.

### PyPI Install

Use this when you want a packaged release instead of the latest `main` branch:

```bash
python3.11 -m pip install --user hermes-agent
hermes postinstall
```

`hermes postinstall` installs non-Python dependencies that pip cannot provide, such as Node.js, browser support, `ripgrep`, and `ffmpeg`, then runs setup if needed.

### Manual Source Install

Use this for development, local patching, or working from a specific branch:

```bash
git clone https://github.com/NousResearch/hermes-agent.git
cd hermes-agent

curl -LsSf https://astral.sh/uv/install.sh | sh
uv venv .venv --python 3.11
source .venv/bin/activate
uv pip install -e ".[all,dev]"

mkdir -p ~/.local/bin
ln -sf "$(pwd)/.venv/bin/hermes" ~/.local/bin/hermes
hermes doctor
```

This repository also includes `./setup-hermes.sh`, which automates the source-install flow for a cloned checkout.

```bash
git clone https://github.com/NousResearch/hermes-agent.git
cd hermes-agent
./setup-hermes.sh
```

## Understand the Install Layout

Default locations depend on the install method:

| Install method | Code location | Command location | Data directory |
|---|---|---|---|
| Git installer, Unix user install | `~/.hermes/hermes-agent/` | `~/.local/bin/hermes` | `~/.hermes/` |
| Git installer, Linux root install | `/usr/local/lib/hermes-agent/` | `/usr/local/bin/hermes` | `/root/.hermes/` or `$HERMES_HOME` |
| Native Windows installer | `%LOCALAPPDATA%\hermes\hermes-agent` | User PATH shim | `%LOCALAPPDATA%\hermes` |
| pip install | Python site-packages | Python scripts directory | `~/.hermes/` |
| Manual source install | Your clone directory | Your symlink or venv script | `~/.hermes/` |

Important files:

```text
~/.hermes/
├── config.yaml     # Non-secret settings
├── .env            # API keys, tokens, and secrets
├── auth.json       # OAuth provider credentials
├── SOUL.md         # Primary agent identity
├── memories/       # Persistent memory
├── skills/         # Installed and generated skills
├── cron/           # Scheduled jobs
├── sessions/       # Session storage
└── logs/           # agent.log, errors.log, gateway.log
```

Secrets belong in `.env`. Non-secret settings belong in `config.yaml`. Prefer `hermes config set` so Hermes writes values to the right place.

## Configure Hermes

### Fastest Path: Nous Portal

Nous Portal is the easiest first setup because one OAuth flow can configure model access plus the Tool Gateway.

```bash
hermes setup --portal
```

This logs you in, sets Nous as the inference provider, and enables Tool Gateway routing for supported tools. Check it later with:

```bash
hermes portal info
```

### Guided Setup Wizard

For a full interactive setup:

```bash
hermes setup
```

Run a specific setup section when you only need one area:

```bash
hermes setup model
hermes setup terminal
hermes setup gateway
hermes setup tools
hermes setup tts
hermes setup agent
```

Use quick setup on an existing install to fill only missing values:

```bash
hermes setup --quick
```

### Model-Only Setup

If installation succeeded and you only need to pick a provider:

```bash
hermes model
```

Good first provider choices:

| Provider | Why choose it | Setup path |
|---|---|---|
| Nous Portal | One login for many models and tool routing | `hermes setup --portal` or `hermes model` |
| OpenRouter | Broad hosted model catalog | API key |
| OpenAI / Codex | OpenAI-hosted models and Codex flows | OAuth or API key, depending on provider option |
| Anthropic | Claude models directly | OAuth or API key, depending on account type |
| Google Gemini | Gemini models | API key or OAuth option |
| Local endpoint | Ollama, VLLM, SGLang, LM Studio, or compatible API | Custom base URL and model name |

Hermes rejects models with too little context. Use a model with at least 64K context. For local models, configure the server context size accordingly before pointing Hermes at it.

## Verify the Base Install

Run diagnostics first:

```bash
hermes doctor
```

If `doctor` reports fixable problems:

```bash
hermes doctor --fix
```

Start the CLI:

```bash
hermes
```

Or start the TUI:

```bash
hermes --tui
```

Send a concrete test prompt:

```text
Summarize this machine's current working directory and tell me which files look important.
```

Success looks like this:

- The banner shows your selected model/provider
- Hermes responds without provider or auth errors
- Tool calls work when the prompt needs them
- A second turn works in the same conversation
- Resume finds the session later

Verify resume:

```bash
hermes --continue
# or
hermes -c
```

Check logs if anything fails:

```bash
hermes logs
hermes logs --level warning
hermes logs --follow
```

## Add Core Capabilities

### Tools

Inspect and configure tools:

```bash
hermes tools
hermes tools list
```

Keep tool access tight on shared machines. Terminal and file tools are powerful because they operate with the same permissions as the account running Hermes unless you configure a sandboxed backend.

### Sandboxed Terminal

The default terminal backend is local. To isolate shell commands, switch to Docker after Docker Desktop or Docker Engine is installed and running:

```bash
hermes config set terminal.backend docker
```

For a remote host:

```bash
hermes config set terminal.backend ssh
```

Then configure the SSH settings in `~/.hermes/config.yaml` or through the setup wizard:

```bash
hermes setup terminal
```

### Browser Automation

The managed installers install browser support unless you pass `--skip-browser`. If browser tools fail, rerun diagnostics:

```bash
hermes doctor
```

For pip installs, rerun:

```bash
hermes postinstall
```

### Skills

Bundled skills are installed with Hermes. Browse and manage them with:

```bash
hermes skills
hermes skills browse
hermes skills search github
```

Installed skills are available as slash commands in the CLI and messaging platforms.

### MCP Servers

Add MCP servers to `~/.hermes/config.yaml`. Example:

```yaml
mcp_servers:
  github:
    command: npx
    args: ["-y", "@modelcontextprotocol/server-github"]
    env:
      GITHUB_PERSONAL_ACCESS_TOKEN: "${GITHUB_PERSONAL_ACCESS_TOKEN}"
```

Put the token in `~/.hermes/.env`:

```bash
hermes config set GITHUB_PERSONAL_ACCESS_TOKEN ghp_xxx
```

Reload MCP servers from the CLI with:

```text
/reload-mcp
```

## Set Up Messaging Gateway

Only set up the gateway after a local CLI chat works.

Run the platform setup wizard:

```bash
hermes gateway setup
# or
hermes setup gateway
```

Start the gateway in the foreground first:

```bash
hermes gateway run
```

Use foreground mode until you confirm the bot can receive and answer messages. Then install it as a background service:

```bash
hermes gateway install
hermes gateway start
hermes gateway status
```

Useful gateway commands:

```bash
hermes gateway status --deep
hermes gateway restart
hermes gateway stop
hermes gateway list
```

The gateway uses `terminal.cwd` from `config.yaml` as the working directory for messaging-triggered tool calls. Set it deliberately on servers:

```bash
hermes config set terminal.cwd /srv/hermes-workspace
```

## Start the Dashboard

Start the local dashboard:

```bash
hermes dashboard
```

Common options:

```bash
hermes dashboard --port 9119
hermes dashboard --no-open
hermes dashboard --status
hermes dashboard --stop
```

The dashboard binds to localhost by default. Do not expose it to a network unless you understand the security implications:

```bash
hermes dashboard --host 0.0.0.0 --insecure
```

Use a strong `HERMES_DASHBOARD_SESSION_TOKEN` when exposing a dashboard behind a reverse proxy.

## Set Up Voice

Voice is optional. If you installed from the git installer with the curated default extras, voice dependencies may still need to be installed:

```bash
cd ~/.hermes/hermes-agent
uv pip install -e ".[voice]"
```

Then in Hermes:

```text
/voice on
```

Press `Ctrl+B` to record in supported terminal interfaces.

## Keep Hermes Updated

Use the built-in update command:

```bash
hermes update
```

Hermes detects whether it was installed by pip, the git installer, Homebrew, or Nix and prints or runs the appropriate update path.

After updating:

```bash
hermes doctor
hermes config check
```

If config migration is needed:

```bash
hermes config migrate
```

For a manual source checkout:

```bash
git pull
source .venv/bin/activate
uv pip install -e ".[all,dev]"
hermes doctor
```

## Back Up or Move an Install

Back up the Hermes home directory:

```bash
tar -czf hermes-home-backup.tgz ~/.hermes
```

At minimum, preserve:

- `config.yaml`
- `.env`
- `auth.json`
- `SOUL.md`
- `memories/`
- `skills/`
- `sessions/`
- `cron/`

Do not commit `.env` or `auth.json` to a repository.

To use a non-default home:

```bash
export HERMES_HOME=/path/to/hermes-home
hermes doctor
```

## Common Failure Modes

| Symptom | Likely cause | Fix |
|---|---|---|
| `hermes: command not found` | PATH was not reloaded | Open a new terminal or add `~/.local/bin` to PATH |
| Provider auth errors | Missing key, expired OAuth, or wrong provider | Run `hermes model` or `hermes setup --portal` |
| Model rejected at startup | Context window below 64K | Choose a larger-context model or reconfigure the local server |
| Tool calls fail on files | Wrong working directory or permissions | Start Hermes from the project directory, or set `terminal.cwd` for gateway |
| Browser tool fails | Chromium or Node.js missing | Run `hermes doctor`, then `hermes postinstall` for pip installs |
| Gateway starts but receives nothing | Platform token, webhook, allowlist, or service issue | Run `hermes gateway setup`, then `hermes gateway run -v` |
| Dashboard Chat tab missing on Windows | Native Windows lacks POSIX PTY | Use WSL2 for the embedded TUI chat tab |
| Update leaves stale config warnings | New defaults need migration | Run `hermes config check` and `hermes config migrate` |

## Recovery Checklist

When an install is in an unknown state, run this sequence:

```bash
hermes doctor
hermes doctor --fix
hermes model
hermes setup --quick
hermes config check
hermes logs --level warning
```

Then verify a plain chat:

```bash
hermes chat -q "Reply with the active model, current working directory, and whether terminal tools are available."
```

If the plain chat works, re-enable optional layers one at a time: browser, Docker or SSH terminal backend, gateway, dashboard, cron, voice, and MCP.

## Next Steps

- [Quickstart](/getting-started/quickstart) - shortest working path
- [Installation](/getting-started/installation) - install-method details and edge cases
- [Configuration](/user-guide/configuration) - full config reference
- [AI Providers](/integrations/providers) - supported providers and setup details
- [CLI Guide](/user-guide/cli) - commands and terminal usage
- [TUI Guide](/user-guide/tui) - modern terminal interface
- [Messaging Gateway](/user-guide/messaging/) - platform setup
- [Tools](/user-guide/features/tools) - toolsets and safety
- [Skills](/user-guide/features/skills) - bundled and installed skills
- [Dashboard](/user-guide/features/web-dashboard) - web UI operations
