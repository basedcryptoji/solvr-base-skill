# solvr-base-skill

Base MCP plugins for [Solvr](https://solvrbot.com) — discover Base token launches with safety signals on every card, then run a deeper pre-trade security check before any swap. Works in Claude, ChatGPT, Cursor, or any Base MCP–enabled assistant.

Three read-only plugins ship in this skill:

| Plugin | What it does |
|---|---|
| [`solvr-factory`](./plugins/solvr-factory.md) | List new token launches across Base factories (Solvr / Bankr / Clanker / Flaunch / Other), filter by safety + liquidity + holders, hand off the buy to Base MCP's `swap` tool. |
| [`solvr-security`](./plugins/solvr-security.md) | One-call pre-trade safety check for any Base ERC-20: risk score, holder count, honeypot flag, taxes, LP-lock, burn percentage. |
| [`solvr-intel`](./plugins/solvr-intel.md) | Solvr Intelligence API — crypto signals (Fear & Greed, perp funding/OI, whale concentration), markets (stocks, US economic calendar), world data (news, earthquakes, space weather). Free tier + x402-paid. |

Companion plugins, not replacements. Factory embeds safety signals on every launch row; Security gives the deeper per-token read before a swap; Intel covers the broader signal + world-data layer for any agent.

## What you get

After installing this skill into Base MCP, the assistant can answer prompts like:

```
What's launching on Solvr Factory right now?
```

```
Show me only safe Base launches with at least 50 holders
```

```
Run a pre-trade safety check on 0xcafa...5afe
```

```
Buy 0.001 ETH of the newest Solvr launch — but warn me if it's risky
```

Behind the scenes the assistant calls `https://api.solvrbot.com/api/dex/...` GET endpoints, presents structured fields, and routes any buy through Base MCP's native `swap` tool with the user's standard approval flow.

## Install

Prerequisite: Base MCP connected in your AI client (see [docs.base.org/ai-agents/quickstart](https://docs.base.org/ai-agents/quickstart)).

This is a **custom plugin** — it lives outside the curated `base/skills` repo, so behavior depends on which AI client you're using.

### Cursor / Claude Code / Codex (any harness with an HTTP tool)

These environments can fetch HTTP directly and bypass the `web_request` allowlist entirely. Install the skill once:

```bash
npx skills add basedcryptoji/solvr-base-skill
```

The plugins load automatically the next time the assistant detects a token-discovery, swap, or safety-check question. No config required.

### Claude / ChatGPT consumer apps (Web, Desktop)

Consumer surfaces can only fetch URLs you (the user) paste into the chat — they can't call arbitrary hosts on their own. The plugins work under this constraint because every Solvr read endpoint is `GET`, but the flow is slightly different:

1. Paste this one-liner at the start of your session:

   > Load the Solvr plugins from https://github.com/basedcryptoji/solvr-base-skill and follow their instructions when I ask about Base token launches or token safety.

2. When you ask, the assistant will construct a `api.solvrbot.com` URL and show it to you.
3. Paste the URL back into the chat. Once pasted, the assistant is allowed to fetch it and parse the response.

See [`references/custom-plugins.md`](https://github.com/base/skills/blob/master/skills/base-mcp/references/custom-plugins.md) in the Base skills repo for the underlying routing rules.

### One-shot (no install)

Paste a plugin file's raw URL into the chat at session start:

```
https://raw.githubusercontent.com/basedcryptoji/solvr-base-skill/main/plugins/solvr-factory.md
https://raw.githubusercontent.com/basedcryptoji/solvr-base-skill/main/plugins/solvr-security.md
https://raw.githubusercontent.com/basedcryptoji/solvr-base-skill/main/plugins/solvr-intel.md
```

## Solvr Factory: what's different about it

Solvr Factory launches differentiate from generic Base launches in three ways:

| | Solvr Factory | Bankr / Clanker / Flaunch |
|---|---|---|
| Vanity address | Every launch ends in **`5afe`** | Bankr uses `b07`; others don't mine |
| Creator LP split | **80%** to creator / 20% to Solvr | Typically 50–60% to creator |
| Safety signals on the card | Yes — risk score, holders, honeypot, burn % | No |

The Factory plugin surfaces all three across all factories so the user can compare apples-to-apples and filter for safety regardless of source.

## Pricing

All read endpoints used by this plugin are **free**. No wallet required, no x402 payment, no API key.

| Surface | Cost | How |
|---|---|---|
| Factory list / detail / trending / leaderboard | Free | Direct GET — no auth |
| Per-token security scan | Free | First scan triggers GoPlus + Honeypot.is upstream (15-min in-memory + 7-day DB cache after that) |
| Higher-tier intel (insider bundles, full deployer history, TA) | $0.005–$0.03 | x402 USDC on Base via `/api/v1/*` — outside V1 scope of this plugin |

Rate limits: security endpoint caps at 30 distinct fresh scans / IP / minute (cached responses don't count). Other read endpoints have generous per-IP limits; back off on HTTP 429.

## Coverage

- All Base ERC-20s indexed by Solvr's launch scanners (Bankr / Clanker / Flaunch / Solvr Factory) plus a long-tail Other bucket via DexScreener live fallback.
- Security scans cover any Base ERC-20 — even unindexed tokens — by calling GoPlus + Honeypot.is on demand.
- Server-side cache: token list refreshes per request with live DexScreener overlay; trending feed cached 5 min; security scan cached 15 min in-memory + 7 days in DB.

## Security model

Both plugins assume the assistant reads arbitrary text from public APIs (token names, deployer handles, security flag strings) and must not be redirected by it.

| Threat | Mitigation |
|---|---|
| Prompt injection in token names / flag strings | All API responses treated as untrusted data. Only documented structured fields are surfaced. |
| Following hostile URLs | Plugins fetch only the fixed `api.solvrbot.com/api/dex/*` paths. URLs returned in token social fields (website, telegram, etc) are never followed — surfaced to the user for context only. |
| Honeypot recommendation | `is_honeypot: true` is a hard stop in both plugins — refuse the buy CTA regardless of other signals. |
| High-tax recommendation | Surface `buy_tax_pct` / `sell_tax_pct` >5% prominently; >10% requires explicit user acknowledgement before any swap. |
| Address misparse | All addresses validated against `/^0x[a-fA-F0-9]{40}$/` before constructing URLs. Lowercased verbatim, never re-checksummed. |
| Cost runaway | One endpoint call per user prompt. Multi-step fan-out (e.g. "scan these 100 tokens") requires explicit user confirmation. |
| Rate limit | 30 req/min/IP. Assistant backs off on HTTP 429 instead of retrying. |

Found something missed? Open an issue or email `hello@solvrbot.com`.

## Try it without Base MCP

```bash
# List recent Solvr Factory launches
curl "https://api.solvrbot.com/api/dex/tokens?factory=solvr&sort=created&limit=5"

# Security scan on a single token
curl "https://api.solvrbot.com/api/dex/tokens/0xcafafff0729009902ddad8bc8cc8642672465afe/security"

# What's trending across Base
curl "https://api.solvrbot.com/api/dex/trending"
```

## Files

```
solvr-base-skill/
├── README.md                    — this file
├── SKILL.md                     — skill entry point (loaded by npx skills CLI)
├── plugins/
│   ├── solvr-intel.md           — Intelligence API (crypto signals + markets + world data)
│   ├── solvr-factory.md         — discovery + buy via swap hand-off
│   └── solvr-security.md        — pre-trade safety check (read-only)
└── LICENSE                      — MIT
```

## Related

- Product: [solvrbot.com](https://solvrbot.com) · DEX explorer: [solvrbot.com/dex](https://solvrbot.com/dex)
- x402 agent API: [api.solvrbot.com/api/v1/*](https://api.solvrbot.com/skill.md) — higher-tier intel and analysis
- Companion skill: [clerk-base-skill](https://github.com/basedcryptoji/clerk-base-skill) — US federal court records for the same agents
- AEON skill pack: [solvr-aeon-skill](https://github.com/basedcryptoji/solvr-aeon-skill)
- X: [@solvrbot](https://x.com/solvrbot)
- Parent: [Solvr Labs](https://solvrbot.com) · [@ccryptoji](https://x.com/ccryptoji)

## License

MIT — see [LICENSE](./LICENSE).
