# Hyperbrowser Agent Skills

Official Agent Skills for [Hyperbrowser](https://www.hyperbrowser.ai) covering the Web API, Cloud Browsers, Linux & macOS Sandboxes, the `hx` CLI, Hosted MCP, and SDK/REST application development.

Works with Claude Code, Cursor, Codex, OpenCode, Windsurf, Zed, Gemini CLI, and any agent supporting the open [Agent Skills](https://agentskills.io) format.

## Quick Install

Install all 6 skills with the [skills](https://skills.sh) CLI:

```bash
npx skills add hyperbrowserai/skills
```

Or install a specific skill:

```bash
npx skills add hyperbrowserai/skills --skill hyperbrowser-web-api
npx skills add hyperbrowserai/skills --skill hyperbrowser-browsers
npx skills add hyperbrowserai/skills --skill hyperbrowser-sandboxes
npx skills add hyperbrowserai/skills --skill hyperbrowser-cli
npx skills add hyperbrowserai/skills --skill hyperbrowser-mcp
npx skills add hyperbrowserai/skills --skill hyperbrowser-developer
```

### Claude Code Plugin Marketplace

You can also add this repository directly as a Claude Code plugin marketplace:

```text
/plugin marketplace add hyperbrowserai/skills
/plugin install hyperbrowser@hyperbrowser-skills
```

## Available Skills

Skills are split by role so coding agents cleanly distinguish **operating live cloud resources now** from **writing application SDK code**:

| Skill | Role | What It Covers |
| --- | --- | --- |
| [`hyperbrowser-web-api`](skills/hyperbrowser-web-api/SKILL.md) | Operator + API | Stateless public web reading, search, crawling, and JSON extraction via `hx web`, Hosted MCP (`web` toolset), SDKs, and `/api/web/*`. |
| [`hyperbrowser-browsers`](skills/hyperbrowser-browsers/SKILL.md) | Operator | Live cloud browser sessions via `hx browser` and MCP (`browser` toolset): stealth, proxies, Live View, logs, Secrets/Vaults credential fill, and WebMCP. |
| [`hyperbrowser-sandboxes`](skills/hyperbrowser-sandboxes/SKILL.md) | Operator | Isolated Linux & macOS sandboxes via `hx vm`, `hx file`, and MCP (`sandbox` toolset): exec, background processes, filesystem watch, exposed ports, network policies, volumes, snapshots, and Mac disks. |
| [`hyperbrowser-cli`](skills/hyperbrowser-cli/SKILL.md) | Operator | Installing and authenticating `hx`, managing profiles, Secrets & Vaults, `hx dash`, shell completions, and exact `--json` / `jq` envelope rules. |
| [`hyperbrowser-mcp`](skills/hyperbrowser-mcp/SKILL.md) | Setup / Ops | Configuring Hosted OAuth MCP (`https://mcp.hyperbrowser.ai/mcp/web` and toolset/platform paths) and Docs Search MCP (`https://www.hyperbrowser.ai/docs/mcp`) across editors and agent platforms. |
| [`hyperbrowser-developer`](skills/hyperbrowser-developer/SKILL.md) | App Codegen | Writing production code with `@hyperbrowser/sdk` (Node/TS), `hyperbrowser` 1.0+ (Python sync/async), and the REST API (`https://api.hyperbrowser.ai`). |

## Install the `hx` CLI

```bash
# macOS & Linux (shell installer)
curl -fsSL https://www.hyperbrowser.ai/cli/install.sh | sh

# macOS & Linux (Homebrew)
brew install hyperbrowserai/tap/hx
```

## Documentation & Agent Surfaces

- Documentation: [https://www.hyperbrowser.ai/docs](https://www.hyperbrowser.ai/docs)
- Agent docs index (`llms.txt`): [https://www.hyperbrowser.ai/docs/llms.txt](https://www.hyperbrowser.ai/docs/llms.txt)
- Docs Search MCP: `https://www.hyperbrowser.ai/docs/mcp`
- Hosted MCP (recommended `web` toolset): `https://mcp.hyperbrowser.ai/mcp/web`

## License

MIT
