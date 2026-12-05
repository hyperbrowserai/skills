---
name: hyperbrowser-sandboxes
description: Provision, execute commands in, manage background processes, transfer or watch files in, expose ports on, configure outbound network policies for, and stop isolated Linux and macOS Hyperbrowser sandboxes via hx vm, hx file, or the Hosted MCP sandbox toolset.
license: MIT
metadata:
  author: hyperbrowserai
  version: "1.0.0"
---

# Hyperbrowser Sandboxes Operator

Use this skill when creating or operating isolated Linux and macOS cloud sandboxes directly.

- For browser sessions, use `hyperbrowser-browsers`.
- For writing application SDK code, use `hyperbrowser-developer`.

## 1. Hosted MCP (`sandbox` Toolset)

Available at `https://mcp.hyperbrowser.ai/mcp/sandbox`, `https://mcp.hyperbrowser.ai/mcp/browser,sandbox`, or `https://mcp.hyperbrowser.ai/mcp`:

- `create_sandbox`: Start a Linux sandbox from an `imageName` (default: `default`) or `snapshotName`. Supports `region`, `cpu` (1–32), `memoryMiB`, `diskMiB`, and `timeoutMinutes` (1–1440).
- `sandbox_exec`: Run a shell command (waits up to 40s, or set `background: true` for long-running jobs). Refuses sandboxes that hold secrets.
- `sandbox_process`: Wait for (up to 30s per call) or kill a background process.
- `stop_sandbox`: Stop the sandbox when done.

## 2. Create, Inspect & Stop (`hx vm`)

`hx --json vm create` returns a wrapped envelope (`{"data": {"id": ...}}`), so extract the ID with `jq -r '.data.id'`.

```bash
# Linux sandbox from a built-in image (node, python, or custom team image)
SANDBOX_ID=$(hx --json vm create node --timeout-minutes 15 | jq -r '.data.id')

# Linux sandbox with exposed port, mounted volume, and restricted outbound network
SANDBOX_ID=$(hx --json vm create python \
  --port 3000:auth \
  --mount <volume-id>:/mnt/workspace \
  --allow-internet=false \
  --allow-out api.example.com | jq -r '.data.id')

# Restore from a memory snapshot
SANDBOX_ID=$(hx --json vm create my_snapshot --snapshot | jq -r '.data.id')

# macOS sandbox (Beta) or launch from a persistent Mac disk
MAC_ID=$(hx --json vm create --macos --region us --cpu 8 --memory 8g --timeout-minutes 60 | jq -r '.data.id')
MAC_ID=$(hx --json vm create --disk-id <disk-id> --region us --cpu 8 --memory 8g | jq -r '.data.id')

# Inspect, list, logs, and stop
hx vm list --status active
hx vm get "$SANDBOX_ID"
hx vm logs "$SANDBOX_ID"
hx vm stop "$SANDBOX_ID"
```

## 3. Commands, Background Processes & Interactive Shell

```bash
# One-shot command execution
hx vm exec "$SANDBOX_ID" 'node -v'
hx vm exec --cwd /workspace --env NODE_ENV=test --timeout-ms 30000 "$SANDBOX_ID" 'npm test'

# Inject secrets or a vault into a command (Linux)
hx vm exec "$SANDBOX_ID" --vault app-env -- node app.js
hx vm exec "$SANDBOX_ID" --secret API_KEY=provider-key -- node app.js

# Long-running background processes
hx vm process start "$SANDBOX_ID" 'python3 -m http.server 3000 --bind 0.0.0.0'
hx vm process list "$SANDBOX_ID" --status running --limit 20
hx vm process get "$SANDBOX_ID" <process-id>
hx vm process wait "$SANDBOX_ID" <process-id> --timeout-ms 60000
hx vm process stream "$SANDBOX_ID" <process-id> --from-seq 120 --show-seq
printf 'hello\n' | hx vm process stdin "$SANDBOX_ID" <process-id> --from-stdin --eof
hx vm process signal "$SANDBOX_ID" <process-id> --signal TERM
hx vm process kill "$SANDBOX_ID" <process-id>

# Interactive terminal (defaults to /bin/bash -i -l)
hx vm connect "$SANDBOX_ID"
```

## 4. Filesystem Operations (`hx file`)

`hx file` is the canonical command path (`hx vm file` is a compatibility alias).

```bash
# Inspect, read, write, upload, and download
hx file ls "$SANDBOX_ID" /workspace --depth 2 --long
hx file cat "$SANDBOX_ID" /workspace/README.md
hx file write "$SANDBOX_ID" /workspace/hello.txt --data 'hello world'
hx file upload "$SANDBOX_ID" ./local.tar.gz /tmp/local.tar.gz --overwrite
hx file download "$SANDBOX_ID" /tmp/output.json ./output.json --overwrite

# Quick copy and read shorthands
hx vm cp ./local.txt "$SANDBOX_ID":/tmp/local.txt --overwrite
hx vm read "$SANDBOX_ID" /tmp/local.txt

# Watch filesystem changes
hx file watch "$SANDBOX_ID" /tmp/watch --recursive

# Resume an existing watch from a cursor:
# IMPORTANT: omit [path] and --recursive when passing --from-cursor,
# and pass the full <watch-id>:<sequence> cursor (watch ID starts with watch_).
# Watches are retained for 10 minutes after disconnect (up to 2000 recent events).
hx file watch "$SANDBOX_ID" --from-cursor watch_8cbb412fc0727d1a:42
```

Other `hx file` subcommands: `exists`, `stat`, `write-batch`, `presign-upload`, `presign-download`, `mkdir`, `rm`, `mv`, `cp`, `chmod`, `chown`.

## 5. Ports & Outbound Network Policies

- Servers inside a sandbox **must bind to `0.0.0.0`** (not `127.0.0.1` / `localhost`) to be reachable through an exposed port.
- Port **`4001`** is reserved for the sandbox runtime.
- `allowOut` takes precedence over `denyOut`. Domain entries in `--allow-out` require a default-deny boundary (`--allow-internet=false` or `--deny-out 0.0.0.0/0`).

```bash
# Expose or unexpose ports on a running sandbox
hx vm expose "$SANDBOX_ID" --port 3000
hx vm expose "$SANDBOX_ID" --port 3000:auth
hx vm unexpose "$SANDBOX_ID" --port 3000

# Update or clear outbound network rules live
hx vm network set "$SANDBOX_ID" --allow-internet=false --allow-out api.example.com --allow-out 1.1.1.1
hx vm network set "$SANDBOX_ID" --deny-out 203.0.113.0/24
hx vm network clear "$SANDBOX_ID"
```

## 6. Volumes, Images, Snapshots & Persistent Mac Disks

JSON envelope note: `hx --json vm volumes create`, `hx --json vm image build`, and `hx --json vm disks create` return unwrapped top-level `.id` (whereas `hx --json vm create` returns `.data.id`).

```bash
# Persistent Linux volumes
VOL_ID=$(hx --json vm volumes create my-workspace | jq -r '.id')
hx vm volumes ls
hx vm create node --mount "$VOL_ID":/mnt/workspace
hx vm create node --mount "$VOL_ID":/mnt/cache:ro

# Remote Dockerfile image builds (no local Docker required)
hx vm image build --remote ./my-app app-prod --dockerfile Dockerfile
hx vm image status <build-id>
hx vm image wait <build-id> --wait-timeout 35m
hx vm image list --source team

# Memory snapshots (Linux)
hx vm snapshot create "$SANDBOX_ID" my_snapshot
hx vm snapshot list --image-name node --status created

# Persistent Mac disks (Beta)
hx vm disks list --defaults --region us
DISK_ID=$(hx --json vm disks create --source <default-or-snapshot-id> --name workspace --region us | jq -r '.id')
hx vm create --disk-id "$DISK_ID" --region us --cpu 8 --memory 8g --timeout-minutes 60
hx vm stop "$MAC_ID"
hx vm disks get "$DISK_ID"  # Wait for status=ready and attachedSessionId=null before reuse or snapshot
hx vm disks snapshot "$DISK_ID" --name before-install
hx vm disks delete "$DISK_ID"
```

## 7. Mandatory Operational Rules

- **Always stop sandboxes when finished:** Running sandboxes accrue idle billing while active. Always run `hx vm stop <sandbox-id>` (or `stop_sandbox`) on completion or failure.
- **Bind exposed services to `0.0.0.0`:** Services listening only on `localhost` / `127.0.0.1` will fail health checks through `hx vm expose`.
- **macOS constraints:** Use `hx vm` / `hx vm disks` or the REST API (`/api/sandbox`, `/api/disks`). Requires `--macos` (or `--disk-id`), `region: us`, and at least 2 vCPUs and 4 GiB RAM (whole GiB increments); startup can take several minutes. Share the desktop by exposing port **`6080`** (`--port 6080 --auth`). Outbound network rules on macOS accept IPv4/CIDR only (no domain rules). Wait for `status=ready` and `attachedSessionId=null` after stopping before reusing or snapshotting a disk.

## Reference Docs

- `https://www.hyperbrowser.ai/docs/sandboxes/introduction.md`
- `https://www.hyperbrowser.ai/docs/cli/sandboxes.md`
- `https://www.hyperbrowser.ai/docs/sandboxes/filesystem/watch.md`
- `https://www.hyperbrowser.ai/docs/sandboxes/networking.md`
- `https://www.hyperbrowser.ai/docs/sandboxes/runtime.md`
- `https://www.hyperbrowser.ai/docs/sandboxes/macos.md`
