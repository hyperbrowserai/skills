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

- **Node.js / TypeScript:** `npm install @hyperbrowser/sdk` (`import { Hyperbrowser } from "@hyperbrowser/sdk"`; types from `@hyperbrowser/sdk/types`).
- **Python (1.0+):** `pip install hyperbrowser` (`from hyperbrowser import Hyperbrowser, AsyncHyperbrowser`).
- **REST API:** Base URL `https://api.hyperbrowser.ai`, auth header `x-api-key: $HYPERBROWSER_API_KEY`. OpenAPI spec: `https://www.hyperbrowser.ai/docs/openapi.json`.
- Always read `HYPERBROWSER_API_KEY` from environment variables; never hardcode keys.

## 2. Choose the Right Surface

- **Stateless public web retrieval:** Use `client.web.fetch`, `client.web.batchFetch` (`batch_fetch`), `client.web.crawl`, and `client.web.search` over legacy scraping endpoints or full browser sessions. Multi-URL AI extraction lives directly on `client.extract.startAndWait` (`start_and_wait`, `POST /api/extract`), not under `client.web`.
- **Interactive / authenticated browsers:** Use `client.sessions.create(...)` and connect via `playwright-core`, `puppeteer-core`, `selenium-webdriver`, `client.computerAction` (`computer_action`), or `client.sessions.webmcp`.
- **Autonomous cloud browser agents:** Use `client.agents.browserUse` (`browser_use`), `claudeComputerUse` (`claude_computer_use`), `cua`, `geminiComputerUse` (`gemini_computer_use`), `metaComputerUse` (`meta_computer_use`), `grokComputerUse` (`grok_computer_use`), `jevComputerUse` (`jev_computer_use`), or `hyperAgent` (`hyper_agent`). Keep the default `1280x720` screen size for visual agents, and check `https://www.hyperbrowser.ai/docs/agents/model-mappings.md` for current model slugs rather than hardcoding outdated models.
- **Linux & macOS sandboxes:** Use `client.sandboxes.create(...)` for Linux sandboxes. For **macOS sandboxes** (`runtimeClass: "macos"`, `diskId`) and **persistent Mac disks** (`/api/disks`), call the REST API or the `hx` CLI (`hx vm`, `hx vm disks`).

## 3. Verified SDK & API Contracts

### Mandatory Cleanup (`try` / `finally`)

Always stop browser sessions and sandboxes in a `finally` block so idle billing ends even on exceptions:

```ts
import { Hyperbrowser } from "@hyperbrowser/sdk";

const client = new Hyperbrowser({ apiKey: process.env.HYPERBROWSER_API_KEY });
const session = await client.sessions.create({ useStealth: true, acceptCookies: true });
try {
  // Drive session via Playwright/Puppeteer/Selenium or WebMCP
} finally {
  await client.sessions.stop(session.id);
}
```

```python
import asyncio
import os
from hyperbrowser import AsyncHyperbrowser

async def run() -> None:
    hb = AsyncHyperbrowser(api_key=os.environ["HYPERBROWSER_API_KEY"])
    sandbox = await hb.sandboxes.create({"image_name": "node", "timeout_minutes": 15})
    try:
        res = await sandbox.exec("node -v")
        print(res.stdout.strip())
    finally:
        await sandbox.stop()

asyncio.run(run())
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
- **Schema helpers:** Node `outputs.formats` JSON extraction accepts a Zod schema directly; Python accepts a Pydantic `BaseModel` class directly.
- **Check `data.statusCode`:** A `completed` web job can still represent a `403`, `404`, or `5xx` target response.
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

### Sessions, Snapshots, WebMCP & Recordings

- **Live View TTL:** Defaults to **24 hours** (`liveViewTtlSeconds` / `live_view_ttl_seconds`, range `30–86400`).
- **Video recording:** Setting `enableVideoWebRecording: true` (`enable_video_web_recording: True`) automatically enables `enableWebRecording` on the server.
- **Playwright CDP & Snapshots:** Disconnecting CDP stops the session unless `&keepAlive=true` is on `session.wsEndpoint` (and at least one page stays open). Call `createSnapshot` / `create_snapshot` **before** closing the CDP connection (or connect with `keepAlive=true`).
- **WebMCP:** Opt-in via `enableWebMcp: true` (`enable_web_mcp: True`); rediscover tools after page navigation.

### Webhooks & Pagination

- **`X-Webhook-Timestamp` is Unix milliseconds** (not seconds, from `Date.now()`). Verify `X-Webhook-Signature` against the **raw request body** with timing-safe HMAC-SHA256 of `"${timestamp}.${rawBody}"`. Compare against `Date.now()` / `int(time.time() * 1000)` when enforcing replay windows (for example 5 minutes = `300_000` ms), assert `HYPERBROWSER_WEBHOOK_SECRET` is non-empty, and deduplicate with `X-Webhook-Event-Id`.
- **Crawl pagination is 1-indexed:** Always pass `page >= 1` to `GET /api/web/crawl/{id}`.

## 4. Docs-First Verification

Before using any unfamiliar endpoint, field, or agent model slug:

1. Fetch the exact Markdown page at `https://www.hyperbrowser.ai/docs/<path>.md` (for example `https://www.hyperbrowser.ai/docs/sdks/node.md` or `https://www.hyperbrowser.ai/docs/sdks/python.md`).
2. Or inspect the index at `https://www.hyperbrowser.ai/docs/llms.txt` and OpenAPI schema at `https://www.hyperbrowser.ai/docs/openapi.json`.
3. Never invent undocumented parameters or methods.
