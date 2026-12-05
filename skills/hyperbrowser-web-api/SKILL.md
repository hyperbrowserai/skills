---
name: hyperbrowser-web-api
description: Fetch, search, crawl, and extract structured JSON from public web pages using Hyperbrowser Web API (hx web CLI, Hosted MCP web toolset, @hyperbrowser/sdk, hyperbrowser Python SDK, or REST /api/web/*). Use when reading public pages, searching the web, crawling documentation or sites, or extracting structured data without needing an interactive browser session.
license: MIT
metadata:
  author: hyperbrowserai
  version: "1.0.0"
---

# Hyperbrowser Web API Operator

Use this skill for stateless public web reading, web search, site crawling, and structured JSON extraction.

- Prefer **Web API** (`/api/web/fetch`, `/api/web/batch-fetch`, `/api/web/crawl`, `/api/web/search`) over launching full interactive browser sessions or legacy endpoints whenever the task only needs page content, links, screenshots, branding, search results, or JSON extraction.
- For interactive or authenticated browser control, use `hyperbrowser-browsers`.
- For building production application code, also consult `hyperbrowser-developer`.

## 1. Hosted MCP (`web` Toolset)

When connected to `https://mcp.hyperbrowser.ai/mcp/web` (recommended default):

- `search_web`: Search the web by `query`.
- `web_fetch`: Fetch a URL (`outputFormat`: `"markdown" | "html" | "screenshot"`, optional stealth/proxy/CAPTCHA flags).
- `crawl_website`: Crawl linked pages (`url`, `maxPages` 1–50, `maxDepth` 1–5, `sameDomainOnly`, optional regex `urlPattern`).
- `extract_json_from_webpage`: Extract structured JSON from one or more `urls` using a `prompt` and optional JSON `schema`.
- `run_browser_task`: Delegate a multi-step web task in natural language when stateless fetch is not enough.

## 2. `hx web` CLI

Fetch, crawl, and search run synchronously by default. Pass `--async` on `fetch` or `crawl` to enqueue a background job.

### Fetch (`hx web fetch`)

`--format` accepts `markdown`, `html`, `links`, `screenshot`, and `branding`. Structured JSON extraction requires a prompt or schema object, so pass it with `--json-body` (do not pass `--format json`).

```bash
# Synchronous markdown fetch
hx web fetch https://news.ycombinator.com --format markdown

# Multiple formats and saving outputs locally
hx web fetch https://example.com --format markdown --format links --output ./out.md
hx web fetch https://example.com --format screenshot --save-screenshot ./page.png

# Structured JSON extraction or advanced options via --json-body
hx web fetch --json-body '{"url":"https://example.com","outputs":{"formats":["markdown","branding"]}}'

# Async job workflow (subcommand-specific flags)
hx web fetch https://example.com --async
hx web fetch status <job-id>
hx web fetch wait <job-id> --poll-interval 2s --timeout 2m
hx web fetch get <job-id>
hx web fetch list --status completed --page 1 --limit 20
hx web fetch stop <job-id>
```

Subcommand flag scoping:
- `hx web fetch [url]`: `--format`, `--save-screenshot`, `--output`, `--raw`, `--async`, `--timeout`, `--body`, `--json-body`
- `hx web fetch create [url]`: `--url`, `--body`, `--json-body`
- `hx web fetch wait <job-id>`: `--poll-interval`, `--timeout`
- `hx web fetch list`: `--url`, `--status`, `--since`, `--page`, `--limit`

### Crawl (`hx web crawl`)

`--include-patterns` and `--exclude-patterns` accept **regular expressions** (for example `'/docs/.*'`), not shell globs. Crawl pagination (`--page`) is **1-indexed** (`page >= 1`).

```bash
# Synchronous crawl with regex include/exclude patterns
hx web crawl https://example.com \
  --max-pages 25 \
  --include-patterns '/docs/.*' \
  --exclude-patterns '/docs/archive/.*' \
  --follow-links

# Async crawl and 1-indexed batch retrieval
hx web crawl https://example.com --max-pages 50 --async
hx web crawl status <job-id>
hx web crawl wait <job-id> --poll-interval 2s --timeout 5m
hx web crawl get <job-id> --page 1 --batch-size 20
hx web crawl page <job-id> <page-id>
hx web crawl list --page 1 --limit 10
hx web crawl stop <job-id>
```

### Search (`hx web search`) & Job History (`hx web jobs`)

```bash
# Synchronous web search
hx web search 'hyperbrowser browser automation'

# Escape queries matching subcommand names (e.g. "status", "list") with `--`
hx web search -- status

# Location/site filters via --json-body
hx web search --json-body '{"query":"machine learning","location":{"country":"US"},"filters":{"site":"arxiv.org"}}'

# Unified history across web jobs
hx web jobs --kind fetch,web_crawl --status completed --limit 20
```

## 3. SDK & REST Quick Patterns

**TypeScript (`@hyperbrowser/sdk`):**

```ts
import { Hyperbrowser } from "@hyperbrowser/sdk";

const client = new Hyperbrowser({ apiKey: process.env.HYPERBROWSER_API_KEY });
const res = await client.web.fetch({
  url: "https://news.ycombinator.com",
  outputs: { formats: ["markdown"] },
});
console.log(res.data?.markdown?.slice(0, 200));
```

**Python (`hyperbrowser` 1.0+):**

Always pass `outputs` as a mapping (`{"formats": [...]}`), never as a bare list. Access extracted JSON via `.json_` (trailing underscore).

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

**REST (`https://api.hyperbrowser.ai`):**

- Auth header: `x-api-key: $HYPERBROWSER_API_KEY`
- Endpoints: `POST /api/web/fetch`, `POST /api/web/batch-fetch`, `POST /api/web/crawl`, `GET /api/web/crawl/{id}?page=1&batchSize=20`, `POST /api/web/search`.

## Reference Docs

- `https://www.hyperbrowser.ai/docs/web/overview.md`
- `https://www.hyperbrowser.ai/docs/web/fetch.md`
- `https://www.hyperbrowser.ai/docs/web/crawl.md`
- `https://www.hyperbrowser.ai/docs/cli/web.md`
- `https://www.hyperbrowser.ai/docs/mcp/tools.md`
