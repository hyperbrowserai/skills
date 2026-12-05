---
name: hyperbrowser-web-api
description: Fetch, batch-fetch, crawl, search, and extract structured JSON from public web pages using Hyperbrowser Web API via the hx web CLI, Hosted MCP web toolset, @hyperbrowser/sdk, hyperbrowser Python SDK, or REST (/api/web/*). Use when reading public pages, searching the web, crawling sites, or extracting structured data without an interactive browser session.
license: MIT
metadata:
  author: hyperbrowserai
  version: "1.0.0"
---

# Hyperbrowser Web API

Use this skill for stateless public web reading, web search, site crawling, and structured JSON extraction.

- Prefer **Web API** (`/api/web/fetch`, `/api/web/batch-fetch`, `/api/web/crawl`, `/api/web/search`) over launching full interactive browser sessions or legacy scraping endpoints whenever the task only needs page content, links, screenshots, branding, search results, or JSON extraction.
- For interactive or authenticated browser control, use `hyperbrowser-browsers`.
- For building production application code, also consult `hyperbrowser-developer`.

## 1. Hosted MCP (`web` Toolset)

When connected to `https://mcp.hyperbrowser.ai/mcp/web` (recommended default):

- `search_web`: Search the web by `query`.
- `web_fetch`: Fetch a single URL (`outputFormat`: `"markdown" | "html" | "screenshot"`, optional `useStealth`, `useUltraStealth`, `useProxy`, `solveCaptchas`, `useVerified`).
- `crawl_website`: Crawl linked pages (`url`, `maxPages` 1–50, `maxDepth` 1–5, `sameDomainOnly`, optional regex `urlPattern`, `outputFormat`).
- `extract_json_from_webpage`: Extract structured JSON from one or more `urls` using a `prompt` and optional JSON `schema`.
- `run_browser_task`: Delegate a multi-step autonomous web task when stateless fetch is insufficient.

## 2. `hx web` CLI

Fetch, crawl, and search run synchronously by default. Pass `--async` on `fetch` or `crawl` to enqueue a background job.

### Fetch (`hx web fetch`)

`--format` accepts `markdown`, `html`, `links`, `screenshot`, and `branding`. Structured JSON extraction requires a `prompt` and/or `schema` object, so pass it via `--json-body` rather than `--format json`.

```bash
# Synchronous markdown fetch
hx web fetch https://news.ycombinator.com --format markdown

# Multiple formats and saving outputs locally
hx web fetch https://example.com --format markdown --format links --output ./out.md
hx web fetch https://example.com --format screenshot --save-screenshot ./page.png

# Structured JSON extraction via --json-body (do not pass --format json)
hx web fetch --json-body '{
  "url": "https://example.com",
  "outputs": {
    "formats": [
      {
        "type": "json",
        "prompt": "Extract the main heading and a brief summary",
        "schema": {
          "type": "object",
          "properties": {
            "heading": { "type": "string" },
            "summary": { "type": "string" }
          },
          "required": ["heading", "summary"],
          "additionalProperties": false
        }
      }
    ]
  }
}'

# Async job workflow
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

`--include-patterns` and `--exclude-patterns` accept **regular expressions** (for example `'/docs/.*'`), not shell globs (`'/docs/*'`). Crawl pagination (`--page`) is **1-indexed** (`page >= 1`).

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

# Location and search filters via --json-body
hx web search --json-body '{"query":"machine learning","location":{"country":"US"},"filters":{"site":"arxiv.org","filetype":"pdf"}}'

# Unified history across web jobs (fetch, web_crawl, scrape, extract, web_search)
hx web jobs --kind fetch,web_crawl --status completed --limit 20
```

## 3. SDK & REST Quick Patterns

**TypeScript (`@hyperbrowser/sdk`):**

```ts
import { Hyperbrowser } from "@hyperbrowser/sdk";

const client = new Hyperbrowser({ apiKey: process.env.HYPERBROWSER_API_KEY });
const res = await client.web.fetch({
  url: "https://news.ycombinator.com",
  outputs: { formats: ["markdown", "links"] },
  stealth: "auto",
  navigation: { waitUntil: "domcontentloaded", waitFor: 1000 },
});
// Always check res.data?.statusCode (e.g. 200 vs 403/404)
console.log(res.data?.markdown?.slice(0, 200));
```

**Python (`hyperbrowser` 1.0+):**

Always pass `outputs` as a mapping (`{"formats": [...]}`), never a bare list. Access extracted JSON via `res.data.json_` (trailing underscore).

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
- Endpoints: `POST /api/web/fetch` (or async `POST /api/web/fetch/job`), `POST /api/web/batch-fetch`, `POST /api/web/crawl`, `GET /api/web/crawl/{id}?page=1&batchSize=20`, `POST /api/web/search`.
- Multi-URL AI extraction lives on `POST /api/extract` (`client.extract.startAndWait` / `client.extract.start_and_wait`), not under `client.web`.

## 4. Operational Guardrails

- **Check HTTP status codes:** `status: "completed"` means the page loaded and outputs were collected—even for `403`, `404`, `5xx`, or challenge pages. Inspect `data.statusCode` and `data.finalUrl` before trusting extracted content.
- **No duplicate output types:** `outputs.formats` cannot repeat the same format type (for example, two screenshot entries).
- **Screenshot cropping:** `fullPage` and `cropToContent` are mutually exclusive; crop bounds must be between `100` and `8000` pixels.
- **Interactive pre-capture steps:** Use `actions.steps` (`click`, `type`, `scroll`, `wait`, `js`; max 25 steps) on `POST /api/web/fetch` to dismiss modals or scroll feeds before capture, without managing a standalone browser session.
- **Batch many URLs:** Use `client.web.batchFetch.startAndWait` (`batch_fetch.start_and_wait` in Python, `POST /api/web/batch-fetch`) instead of looping single fetches.

## Reference Docs

- `https://www.hyperbrowser.ai/docs/web/overview.md`
- `https://www.hyperbrowser.ai/docs/web/fetch.md`
- `https://www.hyperbrowser.ai/docs/web/crawl.md`
- `https://www.hyperbrowser.ai/docs/web/search.md`
- `https://www.hyperbrowser.ai/docs/cli/web.md`
- `https://www.hyperbrowser.ai/docs/mcp/tools.md`
