---
name: hyperbrowser-developer
description: Write production application code integrating Hyperbrowser with @hyperbrowser/sdk (Node.js/TypeScript), hyperbrowser 1.0+ (Python sync/async), or the REST API (https://api.hyperbrowser.ai). Use when writing scripts, backend services, scrapers, Playwright/Puppeteer/Selenium automations, sandbox workflows, or webhook handlers.
license: MIT
metadata:
  author: hyperbrowserai
  version: "1.0.0"
---

# Hyperbrowser Application Developer

Use this skill when writing or editing application code that calls Hyperbrowser SDKs or REST endpoints.

- For driving live browsers, Web API, or sandboxes directly from the terminal or MCP, use `hyperbrowser-web-api`, `hyperbrowser-browsers`, `hyperbrowser-sandboxes`, or `hyperbrowser-cli`.

## 1. Packages & Authentication

- **Node.js / TypeScript:** `npm install @hyperbrowser/sdk` (`import { Hyperbrowser } from "@hyperbrowser/sdk"`)
- **Python (1.0+):** `pip install hyperbrowser` (`from hyperbrowser import Hyperbrowser, AsyncHyperbrowser`)
- **REST API:** Base URL `https://api.hyperbrowser.ai`, auth header `x-api-key: $HYPERBROWSER_API_KEY`. OpenAPI spec: `https://www.hyperbrowser.ai/docs/openapi.json`.
- Always read `HYPERBROWSER_API_KEY` from environment variables; never hardcode keys.

## 2. Choose the Right Surface

- **Stateless public web retrieval:** Use `client.web.fetch`, `client.web.batchFetch` (`batch_fetch`), `client.web.crawl`, and `client.web.search` over legacy endpoints or full browser sessions.
- **Interactive / authenticated browsers:** Use `client.sessions.create(...)` and connect via `playwright-core`, `puppeteer-core`, `selenium-webdriver`, Computer Action, or WebMCP.
- **Autonomous cloud browser agents:** Use `client.agents.browserUse`, `claudeComputerUse`, `geminiComputerUse`, `grokComputerUse`, `jevComputerUse`, `metaComputerUse`, `openaiCua`, or `hyperAgent`. Always check `https://www.hyperbrowser.ai/docs/agents/model-mappings.md` for current supported model identifiers rather than hardcoding outdated models.
- **Linux & macOS sandboxes:** Use `client.sandboxes.create(...)` for Linux sandboxes. For **macOS sandboxes** and **persistent Mac disks**, call the REST API (`/api/sandbox`, `/api/disks`) or the `hx` CLI (`hx vm`, `hx vm disks`).

## 3. Verified SDK & API Contracts

### Mandatory Cleanup (`try` / `finally`)

Always stop browser sessions and sandboxes in a `finally` block so idle billing stops even when errors occur:

```ts
import { Hyperbrowser } from "@hyperbrowser/sdk";

const client = new Hyperbrowser({ apiKey: process.env.HYPERBROWSER_API_KEY });
const session = await client.sessions.create({ useStealth: true });
try {
  // Drive session via Playwright/Puppeteer/Selenium or WebMCP
} finally {
  await client.sessions.stop(session.id);
}
```

### Python 1.0+ TypedDict Payloads & Response Attributes

- Pass plain `dict` payloads (TypedDicts), not legacy Pydantic request classes.
- `outputs` on `hb.web.fetch` must be a dict containing `"formats": [...]`, never a bare list:

```python
import os
from hyperbrowser import Hyperbrowser

hb = Hyperbrowser(api_key=os.environ["HYPERBROWSER_API_KEY"])
res = hb.web.fetch({
    "url": "https://news.ycombinator.com",
    "outputs": {"formats": ["markdown"]},
})
print((res.data.markdown or "")[:200] if res.data else "")
```

- Read extracted JSON from `FetchResponseData` via **`res.data.json_`** (trailing underscore; `.json` resolves to Pydantic's deprecated method).
- Always **`await`** every call on `AsyncHyperbrowser` (for example `result = await client.sessions.evaluate_captcha(session.id, {...})`).
- Use exact snake_case key `disable_software_webgl` in Python session params.

### Node.js / TypeScript Pitfalls to Avoid

- **Never shadow global `process`:** Name sandbox process handles `proc` (not `process`) so `process.env` stays intact and `await proc.writeStdin(...)` compiles cleanly.
- **Guard optional `.data` fields** under strict TypeScript (`res.data?.markdown`, `searchResult.data?.results ?? []`).
- **Narrow caught errors:** Use `err instanceof Error ? err.message : String(err)` in `catch (err)` blocks.

### Secrets & Vaults (`addVersion` / `add_version`)

The second positional argument is the raw secret value, **not** an options object:

- **Node.js:** `await client.secrets.addVersion(idOrName, value, options?)`
- **Python:** `client.secrets.add_version(id_or_name, value, *, customer_key=None)`

### Sessions, Snapshots & Recordings

- **Live View TTL:** Defaults to **24 hours** (`liveViewTtlSeconds` / `live_view_ttl_seconds`, range `30–86400`).
- **Video recording:** Setting `enableVideoWebRecording: true` automatically enables `enableWebRecording` on the server.
- **Playwright CDP & Snapshots:** Disconnecting CDP stops the session unless `keepAlive=true` is on the WebSocket URL. Call `createSnapshot` / `create_snapshot` **before** closing the CDP connection (or connect with `keepAlive=true`).

### Webhooks & Pagination

- **`X-Webhook-Timestamp` is Unix milliseconds** (not seconds). Compare against `Date.now()` / `int(time.time() * 1000)` when enforcing replay windows (for example 5 minutes = `300_000` ms). Always assert `HYPERBROWSER_WEBHOOK_SECRET` is non-empty before computing HMAC signatures.
- **Crawl pagination is 1-indexed:** Always pass `page >= 1` to `GET /api/web/crawl/{id}`.

## 4. Docs-First Verification

Before using any unfamiliar endpoint, field, or agent model slug:

1. Fetch the exact Markdown page at `https://www.hyperbrowser.ai/docs/<path>.md` (for example `https://www.hyperbrowser.ai/docs/sdks/node.md` or `https://www.hyperbrowser.ai/docs/sdks/python.md`).
2. Or inspect the index at `https://www.hyperbrowser.ai/docs/llms.txt` and OpenAPI schema at `https://www.hyperbrowser.ai/docs/openapi.json`.
3. Never invent undocumented parameters or methods.
