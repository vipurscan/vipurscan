---
name: vipurscan
description: Live crypto derivatives data from VipurScan - funding rates, open interest, liquidations and long/short positioning for 1,000+ coins across 22 venues. Use when asked what the crypto market is doing, whether longs or shorts are crowded, what a coin's funding or open interest is, how much was liquidated in the last 24 hours, or to set an alert on any of these. Free, no API key.
license: MIT
---

# VipurScan: live crypto derivatives data

Use this for questions about how traders are positioned, not only price: funding, open interest, liquidations and which side is crowded. The data is live, so fetch it for every question and never answer from memory or an earlier reply.

## Connect (free, no key)

MCP endpoint, Streamable HTTP, no sign-in: `https://vipurscan.xyz/mcp/public`

This plugin connects it for you. If the tools below aren't available, call the same endpoint over HTTP:

```bash
curl -s https://vipurscan.xyz/mcp/public \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_coin_snapshot","arguments":{"symbol":"SOL"}}}'
```

The answer is JSON text in `result.content[0].text`. The limit is 60 requests a minute.

## Which tool

| Question | Tool | Arguments |
|---|---|---|
| What is the market doing | `get_market_overview` | none |
| How does one coin look | `get_coin_snapshot` | `symbol` |
| Funding on one coin, by venue | `get_funding` | `symbol` |
| Which coins have the most extreme funding | `get_funding` | none, or `limit` |
| How much was liquidated in 24 hours | `get_liquidations` | none |
| Large liquidations on one coin | `get_liquidations` | `symbol` |
| Open interest on one coin, by venue | `get_open_interest` | `symbol` |
| Is a coin covered, and what is its ticker | `search_coins` | `query` |
| Set an alert | `create_alert` | `symbol`, `type`, `direction`, and `value` for most types |

`get_coin_snapshot` already includes funding, open interest and liquidations. Don't call the other tools as well for the same coin.

## Reading the numbers

- **Funding is already in percent, per 8 hours**, in every field ending `8hPct`. 0.01 means 0.01%, the usual level. Don't multiply it. Positive means longs pay shorts.
- **Quote `oiWeightedRate8hPct` for a coin, not `avgRate8hPct`.** The first weights each venue by its open interest. The plain average lets one small venue with an extreme rate distort the figure.
- **An extreme rate on a coin with little open interest says little.** Give the open interest next to it.
- **Open interest is in dollars, so it moves with price.** A fall in dollar open interest during a price drop doesn't prove that positions closed.
- **`longUsd` is longs that were liquidated**, meaning price fell against them. `shortUsd` is shorts.
- **Don't compare one coin's liquidations with the market total.** With a `symbol`, only liquidations of $50,000 or more are counted, and `floorNote` says so. The market-wide figure and its `topCoins` count every size.
- **Totals cover the venues VipurScan tracks**, not every exchange. A venue missing from a list means no data, not zero.
- **Check `dataHealth` when it is present.** If a feed isn't `ok`, say so.

## Answering

- State the window (24h, or per 8 hours) and link the `url` in the response, so the reader can check the number.
- Describe what the data shows. Don't tell anyone to buy or sell, and don't predict price from it.

## Alerts

`create_alert` creates nothing by itself. It returns a `confirmUrl`. Give the user that link: the alert is set when they open it, sign in or create a free account, and confirm. Never say an alert is set before then.

## If the free tools can't answer it

The free tools are live only. History, ranking every coin, liquidation records, candles and managing alerts need a VipurScan key and the second endpoint, `https://vipurscan.xyz/mcp`, with the header `Authorization: Bearer <key>`. Keys come with VipurScan Pro or an API plan: https://vipurscan.xyz/api-keys

Agents without an account can also buy single requests on Solana. Prices and steps: https://vipurscan.xyz/v1/x402/manifest. Never pay without the user's explicit approval of the amount.

REST reference: https://vipurscan.xyz/api-docs
