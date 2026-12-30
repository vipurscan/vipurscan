# VipurScan for AI assistants

Live crypto derivatives data inside Claude, Grok, Cursor and other assistants: funding rates, open interest, liquidations and positioning for 1,000+ coins across 22 venues, from Binance, Bybit and OKX to Hyperliquid, Lighter and Solana perp exchanges.

Free. No account and no API key.

[vipurscan.xyz](https://vipurscan.xyz)

## Ask it things like

- What is the crypto market doing right now?
- Which coins have the most extreme funding?
- How much was liquidated in the last 24 hours, longs against shorts?
- Where is SOL's open interest, by exchange?
- Alert me when ETH funding flips negative.

## Install

**Claude Code, as a plugin:**

```
/plugin marketplace add vipurscan/vipurscan
/plugin install vipurscan@vipurscan
```

**Skill only:**

```bash
npx skills add vipurscan/vipurscan
```

**Other assistants:** see the [setup page](https://vipurscan.xyz/mcp/public).

## What's inside

| File | What it does |
|---|---|
| `skills/vipurscan/SKILL.md` | Which tool answers which question, and how to read the numbers correctly |
| `mcp.json` | The free connection |

There are no scripts, hooks or binaries.

## Network and credentials

- The plugin connects to one host: `vipurscan.xyz`.
- It needs no credentials and doesn't read any from your machine.
- All 7 tools are read-only. `create_alert` prepares an alert and returns a link. The alert is set only when you open that link, sign in and confirm.

## What it doesn't cover

The data is live only. History, rankings across every coin and liquidation records are on [vipurscan.xyz](https://vipurscan.xyz).

## About the data

Funding is normalised to 8 hours and weighted by open interest, so coins and venues compare directly. Totals cover the venues VipurScan tracks, not every exchange. This is market data, not financial advice.

Questions or a wrong number: support@vipurscan.xyz

[Privacy policy](https://vipurscan.xyz/privacy) · MIT licence
