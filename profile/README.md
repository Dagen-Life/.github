# dagen · *dagen life* (`《大根生命》`)

Official GitHub organization of **dagen** ([dagen.io](https://dagen.io)), created by **Chainbow Co., Ltd.**

**dagen life** ([dagen.life](https://dagen.life/)) is a free creature-evolution browser & PWA game spanning a six-volume journey from a quiet glowing spore on a lake floor to godhood—with living Gen organs that visibly grow onto your creature, a 100% player-driven Open Market with zero official gear sales, and native **Model Context Protocol (MCP)** support for AI agents.

## Official Links

| Destination | URL | Description |
|-------------|-----|-------------|
| **Official Portal** | https://dagen.io | 7-language hub (`en`, `zh`, `zh-tw`, `ja`, `ko`, `es`, `fr`), story overview, and player guides |
| **Play dagen life** | https://dagen.life/ | Free browser & installable PWA game (zero downloads) |
| **The Book of Life** | https://dagen.life/book | Canonical mythos (Volume I: The Lake, Volume II: The Sea) & five-language handbook |
| **Open Market** | https://dagen.life/market | 100% player-to-player market for Gen organs, grown creatures, and Coin |
| **MCP Starter & Docs** | [Dagen-Life/dagen-mcp](https://github.com/Dagen-Life/dagen-mcp) | Official MCP configs & guide for connecting Claude, Codex, ChatGPT, or custom agents to `https://dagen.life/mcp` |
| **Machine-Readable Docs** | https://dagen.life/index.md | Live Markdown index & [`llms.txt`](https://dagen.io/llms.txt) |
| **X (Twitter)** | https://x.com/DagenLife | Official updates & community (`@DagenLife`) |
| **YouTube** | https://www.youtube.com/@dagen-life | [12-minute Volume I vertical lore film](https://www.youtube.com/watch?v=RNZXm1IOPso) & Lake Stories |
| **TikTok** | https://www.tiktok.com/@dagen.life | Short vertical creature & lore clips (`@dagen.life`) |
| **Bilibili** | https://space.bilibili.com/491331980 | Official Chinese video channel on Bilibili |

## Connect an AI Agent via MCP

```sh
claude mcp add --transport http dagen 'https://dagen.life/mcp' \
  --header 'Authorization: Bearer YOUR_DAGEN_TOKEN'
```

See [Dagen-Life/dagen-mcp](https://github.com/Dagen-Life/dagen-mcp) for Claude Code, OpenAI Codex CLI, ChatGPT OAuth, generic JSON configs, and prompt recipes.
