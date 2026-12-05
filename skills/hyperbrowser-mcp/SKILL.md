---
name: hyperbrowser-mcp
description: Configure, scope toolsets for, authenticate, and troubleshoot the hosted Hyperbrowser MCP server (https://mcp.hyperbrowser.ai/mcp/*) and the Hyperbrowser Docs Search MCP (https://www.hyperbrowser.ai/docs/mcp) across Claude Code, Cursor, Codex, VS Code, Windsurf, Zed, OpenCode, Gemini CLI, Claude Managed Agents, and OpenAI Agents.
license: MIT
metadata:
  author: hyperbrowserai
  version: "1.0.0"
---

# Hyperbrowser MCP Setup & Configuration

Use this skill when connecting AI editors, CLI coding agents, or hosted agent platforms to Hyperbrowser MCP servers.

## 1. Two Distinct MCP Endpoints

Never confuse the live tool server with the documentation search server:

| Server | URL | Auth | Purpose |
| --- | --- | --- | --- |
| **Hosted Hyperbrowser MCP (`hbmcp`)** | `https://mcp.hyperbrowser.ai/mcp/web` (recommended) | OAuth 2.0 (Streamable HTTP) | Execute live web search/fetch/crawl, cloud browsers, Linux sandboxes, and optional admin/usage tools. |
| **Docs Search MCP** | `https://www.hyperbrowser.ai/docs/mcp` | Public (Streamable HTTP) | Search and read Hyperbrowser documentation pages directly from your editor. |

## 2. Hosted MCP Toolsets & URL Paths

Select only the toolsets your agent needs in the URL path to minimize token overhead and enforce least-privilege OAuth scopes:

| Endpoint | Default / Included Toolsets | OAuth Scopes | Notes |
| --- | --- | --- | --- |
| `https://mcp.hyperbrowser.ai/mcp/web` | `web` (`search_web`, `web_fetch`, `crawl_website`, `extract_json_from_webpage`, `run_browser_task`) | `mcp:tools` | **Recommended default.** Smallest context; no browser, sandbox, or admin access. |
| `https://mcp.hyperbrowser.ai/mcp/web,browser` | `web`, `browser` | `mcp:tools` | Adds `create_browser_session`, `browser_action`, `stop_browser_session`. |
| `https://mcp.hyperbrowser.ai/mcp/browser,sandbox` | `browser`, `sandbox` | `mcp:tools` | Interactive browsers + Linux sandboxes (`create_sandbox`, `sandbox_exec`, `sandbox_process`, `stop_sandbox`). |
| `https://mcp.hyperbrowser.ai/mcp` | All (`web`, `browser`, `sandbox`, `admin`, `usage`) | `mcp:tools`, `mcp:admin`, `mcp:usage` | Includes team/API-key administration. Use only when admin/usage tools are required. |
| `https://mcp.hyperbrowser.ai/mcp/claude` | **`browser` only by default** (or explicit subset like `/mcp/claude/browser,sandbox`) | Scope of selected toolsets | Platform layer for Claude Managed Agents; omits `search_web` and `web_fetch` (built into Claude). `admin` and `usage` are opt-in. |
| `https://mcp.hyperbrowser.ai/mcp/openai` | **`browser` only by default** (or explicit subset like `/mcp/openai/web`, `/mcp/openai/browser,sandbox`) | Scope of selected toolsets | Platform layer for OpenAI strict function schemas (nullable optionals; `sandbox_exec` `env` as `{ name, value }[]`). `admin` and `usage` are opt-in. |

Unknown toolset names return `HTTP 404`.

## 3. Editor & Coding Agent Setup

All examples below use the recommended `https://mcp.hyperbrowser.ai/mcp/web` endpoint; swap the path suffix as needed.

### Claude Code

```bash
claude mcp add --transport http hyperbrowser https://mcp.hyperbrowser.ai/mcp/web
```

Run `/mcp` inside Claude Code (or call a tool) to complete browser OAuth login and team selection.

### Codex

Add the server and complete the required OAuth login step:

```bash
codex mcp add hyperbrowser --url https://mcp.hyperbrowser.ai/mcp/web
codex mcp login hyperbrowser
```

(Or add `[mcp_servers.hyperbrowser]` with `url = "https://mcp.hyperbrowser.ai/mcp/web"` to `~/.codex/config.toml` and run `codex mcp login hyperbrowser`.)

### Cursor

Add the Docs Search MCP (or a Streamable HTTP MCP entry) in `.cursor/mcp.json` or `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "hyperbrowser-docs": {
      "url": "https://www.hyperbrowser.ai/docs/mcp"
    }
  }
}
```

For `https://mcp.hyperbrowser.ai/mcp/web` in clients that require static headers instead of interactive OAuth redirect callbacks, pass a refreshed OAuth bearer token via `"headers": { "Authorization": "Bearer <MCP_OAUTH_ACCESS_TOKEN>" }`.

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "hyperbrowser": {
      "type": "http",
      "url": "https://mcp.hyperbrowser.ai/mcp/web"
    }
  }
}
```

### Windsurf (`~/.codeium/windsurf/mcp_config.json`)

```json
{
  "mcpServers": {
    "hyperbrowser": {
      "serverUrl": "https://mcp.hyperbrowser.ai/mcp/web"
    }
  }
}
```

### Zed (`settings.json`)

```json
{
  "context_servers": {
    "hyperbrowser": {
      "url": "https://mcp.hyperbrowser.ai/mcp/web"
    }
  }
}
```

### OpenCode (`opencode.json`)

```json
{
  "mcp": {
    "hyperbrowser": {
      "type": "remote",
      "url": "https://mcp.hyperbrowser.ai/mcp/web",
      "enabled": true
    }
  }
}
```

Then run `opencode mcp auth hyperbrowser`.

### Gemini CLI

```bash
gemini mcp add --transport http hyperbrowser https://mcp.hyperbrowser.ai/mcp/web
```

## 4. Non-Interactive & Agent Platform Rules

- **Token lifetime:** MCP OAuth access tokens expire after **10 minutes**. Non-interactive runtimes (Claude Managed Agents, OpenAI Agents API/SDK, Python `mcp` SDK) must refresh tokens externally before expiry.
- **OpenAI Agents SDK timeout:** When using `MCPServerStreamableHttp`, raise `client_session_timeout_seconds=60` (above the 5s default) so `create_sandbox` and `sandbox_exec` do not time out.
- **Tool name accuracy:** The web search tool is named `search_web` (not `web_search`).

## Reference Docs

- `https://www.hyperbrowser.ai/docs/mcp/overview.md`
- `https://www.hyperbrowser.ai/docs/mcp/toolsets.md`
- `https://www.hyperbrowser.ai/docs/mcp/tools.md`
- `https://www.hyperbrowser.ai/docs/mcp/authentication.md`
