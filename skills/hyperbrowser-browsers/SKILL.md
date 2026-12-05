---
name: hyperbrowser-browsers
description: Create, control, inspect, fill credentials into, invoke WebMCP tools on, and stop live cloud browser sessions using the hx browser CLI or Hyperbrowser MCP browser toolset. Use when automating interactive or authenticated websites, debugging via Live View or browser logs, or driving a live browser right now.
license: MIT
metadata:
  author: hyperbrowserai
  version: "1.0.0"
---

# Hyperbrowser Cloud Browsers Operator

Use this skill when creating or driving live cloud browser sessions directly.

- For stateless public page reading, search, or crawling, prefer `hyperbrowser-web-api`.
- For writing application code with Playwright/Puppeteer/Selenium or SDKs, use `hyperbrowser-developer`.

## 1. Hosted MCP (`browser` Toolset)

Available at `https://mcp.hyperbrowser.ai/mcp/browser`, `https://mcp.hyperbrowser.ai/mcp/web,browser`, `https://mcp.hyperbrowser.ai/mcp/claude`, `https://mcp.hyperbrowser.ai/mcp/openai`, or `https://mcp.hyperbrowser.ai/mcp`:

- `create_browser_session`: Launch a cloud Chrome browser (`1280x720`) and get `sessionId`, `status`, and `liveUrl`. Supports `region`, `timeoutMinutes` (1–720), `adblock`, `acceptCookies`, `useStealth`, `useUltraStealth`, `useProxy`, `solveCaptchas`, and `useVerified`.
- `browser_action`: Step-by-step actions (`navigate`, `click`, `type_text`, `press_keys`, `scroll`, `move_mouse`, `drag`, `screenshot`). Returns screenshots as MCP image content. Refuses sessions that hold secrets.
- `stop_browser_session`: Stop a session immediately to end billing.

## 2. `hx browser` CLI Workflows

### Create, Inspect, Open & Stop

```bash
# Create interactively and open Live View immediately
hx browser create --stealth --open

# Scriptable creation with --json (envelope is {"data": {"id": ...}})
# Note: --open is ignored under --json; call hx browser open separately
SESSION_ID=$(hx --json browser create --stealth --proxy --proxy-country US --solve-captchas --adblock --accept-cookies | jq -r '.data.id')
hx browser open "$SESSION_ID"
hx browser open "$SESSION_ID" --print-url-only

# Restrict outbound egress or reuse a profile
hx browser create --allow-internet=false --allow-out api.example.com --allow-out 1.1.1.1
hx browser create --profile-id <profile-id> --adblock --accept-cookies

# Inspect, list, and stop
hx browser get "$SESSION_ID"
hx browser get "$SESSION_ID" --reveal
hx browser info "$SESSION_ID"
hx browser list --status active
hx browser stop "$SESSION_ID"
```

Supported `hx browser create` flags:
- **Session & region:** `--region`, `--timeout`, `--profile-id`, `--open`, `--json-body`
- **Stealth, proxy & egress:** `--stealth`, `--ultra-stealth`, `--proxy`, `--proxy-country`, `--use-residential-proxy`, `--proxy-route`, `--allow-internet`, `--allow-out`, `--deny-out`, `--web-bot-auth`, `--web-bot-auth-only-domain`
- **UX, recording & WebMCP:** `--adblock`, `--solve-captchas`, `--accept-cookies`, `--recording`, `--screen`, `--screen-width`, `--screen-height`, `--webmcp`
- **Credentials:** `--credential`, `--vault`, `--1password-token`

### Diagnostic Logs (`hx browser logs`)

```bash
# List available streams or read/follow a specific stream
hx browser logs "$SESSION_ID"
hx browser logs "$SESSION_ID" chrome --tail 200
hx browser logs "$SESSION_ID" captcha --follow
hx browser logs "$SESSION_ID" proxy --all
```

Available stream types include `chrome`, `captcha`, `proxy`, `window-manager`, `vnc`, `selenium`, `ffmpeg`, `port-forward`, and `xvfb`.

### Authenticated Login Without Exposing Passwords (`hx browser fill`)

Attach credentials, a vault, or a 1Password token at creation time, then fill inputs server-side so raw secret values never enter prompts or shell history. Secrets require matching `--allowed-origin` rules before fill is permitted.

```bash
# Fill from a vault
SESSION_ID=$(hx --json browser create --vault app-login | jq -r '.data.id')
hx browser fill "$SESSION_ID" --vault app-login \
  --field USERNAME=#email \
  --field PASSWORD=#password

# Fill a single secret on a specific tab
SESSION_ID=$(hx --json browser create --credential app-password | jq -r '.data.id')
hx browser fill "$SESSION_ID" --credential app-password \
  --selector '#password' \
  --page-url https://app.example.com/login

# Fill directly from 1Password
SESSION_ID=$(hx --json browser create --1password-token op-token | jq -r '.data.id')
hx browser fill "$SESSION_ID" \
  --1password-token op-token \
  --1password-vault "Team Vault" \
  --allowed-origin https://app.example.com \
  --1password-ref "example login/username" --selector '#email' \
  --1password-ref "example login/password" --selector '#password'
```

Targeting flags: `--page-id`, `--page-url`, `--frame-url`.

### Page-Provided WebMCP Tools (`hx browser webmcp`)

Create the session with `--webmcp` (disabled by default), navigate to a page that registers WebMCP tools, then discover and call them:

```bash
SESSION_ID=$(hx --json browser create --webmcp | jq -r '.data.id')
hx browser webmcp list "$SESSION_ID"
hx browser webmcp invoke "$SESSION_ID" <tool-ref> --input '{"query":"docs"}' --timeout 60

# Non-blocking invocation + poll/cancel
hx browser webmcp start "$SESSION_ID" <tool-ref> --input '{"query":"docs"}' --timeout 600
hx browser webmcp result "$SESSION_ID" <invocation-id> --wait 30
hx browser webmcp cancel "$SESSION_ID" <invocation-id>
```

Rediscover tools after any page navigation. Terminal results expire after 10 minutes or earlier eviction.

## 3. Mandatory Operational Rules

- **Always stop sessions:** Call `hx browser stop <id>` or `stop_browser_session` as soon as you finish so idle billing stops.
- **Never paste raw passwords into prompts:** Always use Hyperbrowser Secrets, Vaults, or 1Password integration with `hx browser fill` / `POST /api/session/{id}/credentials/fill`.
- **Live View TTL:** Live View URLs expire after **24 hours** by default (customizable between `30` and `86400` seconds via `liveViewTtlSeconds` / `live_view_ttl_seconds` on create or `GET /api/session/{id}`). Treat Live View URLs as sensitive secrets unless `viewOnlyLiveView` is enabled.
- **CDP disconnect & snapshots:** Disconnecting a Playwright or Puppeteer CDP client automatically stops the session unless `&keepAlive=true` is appended to `wsEndpoint` (and at least one page stays open). Keep the connection open (or enable `keepAlive=true`) before creating a session snapshot.
- **Visual agents:** Keep the default `1280x720` screen size when running cloud browser agents; larger viewports can degrade accuracy.

## Reference Docs

- `https://www.hyperbrowser.ai/docs/cli/browsers.md`
- `https://www.hyperbrowser.ai/docs/sessions/create.md`
- `https://www.hyperbrowser.ai/docs/sessions/credentials.md`
- `https://www.hyperbrowser.ai/docs/sessions/webmcp.md`
- `https://www.hyperbrowser.ai/docs/sessions/live-view.md`
- `https://www.hyperbrowser.ai/docs/sessions/lifecycle.md`
