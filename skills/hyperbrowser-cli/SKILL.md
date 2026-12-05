---
name: hyperbrowser-cli
description: Install, authenticate, configure profiles, manage encrypted secrets and vaults, and script reliable JSON pipelines with the Hyperbrowser hx CLI across browsers, Web API, and sandboxes. Use when setting up hx or driving Hyperbrowser from the terminal.
license: MIT
metadata:
  author: hyperbrowserai
  version: "1.0.0"
---

# Hyperbrowser CLI (`hx`) Operator

Use this skill for installing, authenticating, configuring, and scripting the unified `hx` CLI (`hx web`, `hx browser`, `hx vm`, `hx file`, `hx secrets`, `hx vaults`, `hx dash`).

## 1. Install & Update

**macOS & Linux (shell installer):**

```bash
curl -fsSL https://www.hyperbrowser.ai/cli/install.sh | sh
```

**macOS & Linux (Homebrew):**

```bash
brew install hyperbrowserai/tap/hx
```

**Verify & update:**

```bash
hx version
# For shell-script installs:
hx update --dry-run
hx update
# For Homebrew installs:
brew upgrade hyperbrowserai/tap/hx
```

## 2. Authentication & Profiles

```bash
# Interactive browser OAuth login (saves to default profile)
hx auth login

# Headless / SSH device-code flow
hx auth login --device --no-browser

# Named profiles
hx auth login --profile staging
hx auth status
hx auth logout

# Configure directly with an API key (saved to ~/.hx_config/config)
hx configure --api-key "$HYPERBROWSER_API_KEY"
hx configure --print-path

# List and switch profiles
hx profile list
hx --profile staging vm list
```

Alternatively, export `HYPERBROWSER_API_KEY` in your shell or pass `--api-key <key>` before any subcommand.

## 3. Global Flags

Place global flags **before** the subcommand:

- `--api-key <key>`: Override API key for this invocation.
- `--base-url <url>`: Override Hyperbrowser API base URL.
- `--profile <name>`: Select named profile from `~/.hx_config/config`.
- `--json`: Emit machine-readable JSON output for scripting and `jq`.
- `--help-json`: Print command flags and metadata as JSON.
- `--no-color`: Disable ANSI color output.
- `--debug`: Enable verbose HTTP/diagnostic logging.
- `--run-as <target>`: Override execution identity where supported.

## 4. Exact `--json` Envelope Rules (`jq` Scripting)

Not every `hx --json` command uses the same top-level JSON shape. Use the verified selectors below to avoid `null` IDs and leaked resources:

| Command | JSON Shape | Correct `jq` Selector |
| --- | --- | --- |
| `hx --json browser create ...` | `{"data": {"id": "...", ...}}` | `jq -r '.data.id'` |
| `hx --json vm create ...` | `{"data": {"id": "...", ...}}` | `jq -r '.data.id'` |
| `hx --json vm volumes create ...` | `{"id": "...", ...}` | `jq -r '.id'` |
| `hx --json vm image build ...` | `{"id": "...", ...}` | `jq -r '.id'` |
| `hx --json vm disks create ...` | `{"id": "...", ...}` | `jq -r '.id'` |

**Important:** `--open` on `hx browser create` is ignored when `--json` is set. Extract `.data.id` first and call `hx browser open` separately:

```bash
SESSION_ID=$(hx --json browser create --stealth | jq -r '.data.id')
hx browser open "$SESSION_ID"
# ... work ...
hx browser stop "$SESSION_ID"
```

## 5. Secrets & Vaults (`hx secrets`, `hx vaults`)

Store credentials encrypted in Hyperbrowser so secret values never appear in agent prompts or logs:

```bash
# Manage individual secrets
hx secrets create my-api-token
hx secrets set my-api-token
hx secrets list
hx secrets get my-api-token
hx secrets delete-version my-api-token <version>
hx secrets delete my-api-token

# Group related credentials in vaults
hx vaults create app-login
hx vaults list
hx vaults get app-login
hx vaults update app-login
hx vaults delete app-login
```

Attach them at creation time to Linux sandboxes (`hx vm create node --secret ... --vault ...`) or browser sessions (`hx browser create --vault app-login` + `hx browser fill ...`).

## 6. Interactive Dashboard & Shell Completions

```bash
# Terminal UI dashboard (requires an interactive TTY)
hx dash

# User-local shell completions (no root required)
hx completion zsh > "${fpath[1]}/_hx"
mkdir -p ~/.local/share/bash-completion/completions && hx completion bash > ~/.local/share/bash-completion/completions/hx
hx completion fish > ~/.config/fish/completions/hx.fish
```

## Reference Docs

- `https://www.hyperbrowser.ai/docs/cli/overview.md`
- `https://www.hyperbrowser.ai/docs/cli/secrets.md`
- `https://www.hyperbrowser.ai/docs/sandboxes/install.md`
