---
name: hyperbrowser-cli
description: Install, authenticate, configure profiles, manage encrypted secrets and vaults, launch the TUI dashboard, and script reliable JSON pipelines with the Hyperbrowser hx CLI across browsers, Web API, and sandboxes. Use when setting up hx or driving Hyperbrowser from the terminal.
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

Pin a specific version:

```bash
curl -fsSL https://www.hyperbrowser.ai/cli/install.sh | sh -s -- --version <version>
```

**macOS & Linux (Homebrew):**

```bash
brew install hyperbrowserai/tap/hx
```

**Windows (PowerShell):**

```powershell
$version = (Invoke-WebRequest -UseBasicParsing https://www.hyperbrowser.ai/cli/LATEST).Content.Trim()
$url = "https://www.hyperbrowser.ai/cli/hx_${version}_windows_amd64.tar.gz"
Invoke-WebRequest -UseBasicParsing $url -OutFile hx.tar.gz
tar -xzf hx.tar.gz
Move-Item .\hx.exe "$env:USERPROFILE\AppData\Local\Microsoft\WindowsApps\hx.exe"
```

(Replace `windows_amd64` with `windows_arm64` on ARM64 Windows.)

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

Profiles are stored in `~/.hx_config/config`.

```bash
# Interactive browser OAuth login (saves to default profile)
hx auth login

# Headless / SSH device-code flow
hx auth login --device --no-browser

# Named profiles
hx auth login --profile staging
hx auth status
hx auth logout

# Configure directly with an API key (non-interactive / CI)
hx configure --api-key "$HYPERBROWSER_API_KEY"
hx configure --profile staging --api-key "$STAGING_KEY"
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
- `--no-color`: Disable ANSI color output (also honors `NO_COLOR`).
- `--debug`: Enable verbose HTTP/diagnostic logging (also via `HX_DEBUG=1`).
- `--run-as <target>`: Override execution identity where supported.

## 4. Exact `--json` Envelope Rules (`jq` Scripting)

Not every `hx --json` command uses the same top-level JSON shape. Use the verified selectors below to avoid `null` IDs and leaked resources:

| Command | JSON Shape | Correct `jq` Selector |
| --- | --- | --- |
| `hx --json browser create ...` | `{"data": {"id": "...", ...}}` | `jq -r '.data.id'` |
| `hx --json vm create ...` | `{"data": {"id": "...", ...}}` | `jq -r '.data.id'` |
| `hx --json vm volumes create ...` | `{"id": "...", ...}` (unwrapped) | `jq -r '.id'` |
| `hx --json vm image build ...` | `{"id": "...", ...}` (unwrapped) | `jq -r '.id'` |
| `hx --json vm disks create ...` | `{"id": "...", ...}` (unwrapped) | `jq -r '.id'` |
| `hx --json secrets create ...` | `{"id": "...", ...}` (unwrapped) | `jq -r '.id'` |
| `hx --json vaults create ...` | `{"id": "...", ...}` (unwrapped) | `jq -r '.id'` |

**Important:** `--open` on `hx browser create` is ignored when `--json` is set. Extract `.data.id` first, register cleanup with `trap`, and call `hx browser open` separately:

```bash
SESSION_ID=$(hx --json browser create --stealth | jq -r '.data.id')
trap 'hx browser stop "$SESSION_ID" >/dev/null 2>&1 || true' EXIT
hx browser open "$SESSION_ID"
```

## 5. Secrets & Vaults (`hx secrets`, `hx vaults`)

Secret values are encrypted client-side from files or stdin and are never returned by the API:

```bash
# Create & rotate secrets (supports --type secret|totp|op_token)
hx secrets create provider-key --from-file ./key.txt --description "Upstream API key"
printf '%s' "$NEW_KEY" | hx secrets set provider-key --stdin
hx secrets create github-password --allowed-origin https://github.com --from-file ./pw.txt
hx secrets create ci-otp --type totp --from-file ./otp-seed.txt
printf '%s' "$OP_TOKEN" | hx secrets create op-token --type op_token --stdin
hx secrets list
hx secrets get provider-key
hx secrets delete-version provider-key 1
hx secrets delete provider-key --force

# Group related secrets into a vault (ENV_NAME=secret-name[@version])
hx vaults create app-env --entry DB_URL=app-db-url --entry API_KEY=provider-key@2
hx vaults list
hx vaults get app-env
hx vaults update app-env --entry API_KEY=provider-key --remove DB_URL
hx vaults delete app-env --force
```

Attach secrets or vaults to Linux sandboxes (`hx vm create node --secret ... --vault ...`, `hx vm exec ...`) or browser sessions (`hx browser create --vault app-login` + `hx browser fill ...`). Customer-protected secrets can be listed and inspected with `hx secrets get` / `hx vaults get`, but unwrapping or adding versions requires the Node.js or Python SDK.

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
