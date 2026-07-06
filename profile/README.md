# ContinueWith open source

Public packages and starters for [ContinueWith](https://continuewith.ai) — the **AI-native layer for the Web** and [AI Ready Index](https://ready.continuewith.ai) (Lighthouse for AI readiness).

## Packages

| Repo | npm | Description |
|------|-----|-------------|
| [sdk](https://github.com/continuewith-ai/sdk) | [`@continuewith/sdk`](https://www.npmjs.com/package/@continuewith/sdk) | Install snippets, prompts, agent helpers |
| [cli](https://github.com/continuewith-ai/cli) | [`continuewith`](https://www.npmjs.com/package/continuewith) | `npx continuewith add` |
| [mcp](https://github.com/continuewith-ai/mcp) | [`@continuewith/mcp`](https://www.npmjs.com/package/@continuewith/mcp) | MCP server for Cursor and coding agents |

## Starters

| Repo | Description |
|------|-------------|
| [starter-next](https://github.com/continuewith-ai/starter-next) | Next.js App Router — continuation layer + `llms.txt` (**Use this template**) |
| [starter-astro](https://github.com/continuewith-ai/starter-astro) | Astro — continuation layer + `llms.txt` |
| [agent-plugins](https://github.com/continuewith-ai/agent-plugins) | MCP configs — Cursor, VS Code, Claude Code, Windsurf, Codex |
| [wordpress-plugin](https://github.com/continuewith-ai/wordpress-plugin) | WordPress — settings page + widget injection |
| [awesome-continuewith](https://github.com/continuewith-ai/awesome-continuewith) | Curated links and resources |

## Quick start

```bash
npx continuewith add
```

Or clone the Next.js starter:

```bash
git clone https://github.com/continuewith-ai/starter-next.git
```

## Links

- Website: https://continuewith.ai
- Manifesto: https://continuewith.ai/manifesto
- Docs: https://continuewith.ai/docs
- AI Ready Index: https://ready.continuewith.ai
- Scanner: https://ready.continuewith.ai/scan

## Note

Application source (dashboard, billing, directory backend) stays private. Package repos sync from npm releases; starters and plugins sync from this monorepo via release scripts.
