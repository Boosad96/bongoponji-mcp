# Bongoponji Panjika — Bengali Calendar Tools (MCP)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-boosad96-bongoponji-mcp-71434ffa/badge.svg)](https://www.tensorblock.co/mcp/servers/github-boosad96-bongoponji-mcp-71434ffa)

5 read-only MCP tools for the Bengali panjika (পঞ্জিকা), pay-per-call in
USDC on Base via x402. No subscription, no API key for buyers — an agent
attaches a signed USDC payment and gets the tool result.

## Tools & prices
| Tool | Price/call | What it does |
|---|---|---|
| get_panjika_for_date | $0.02 | Verified sunrise tithi, paksha, nakshatra, yoga, karana, sunrise/sunset |
| convert_to_bengali_date | $0.01 | Gregorian → Bengali (Bangabda) date |
| get_festival_date | $0.02 | Approved West Bengal festival dates; Ekadashi/Purnima/Amavasya matches |
| get_upcoming_observances | $0.02 | Festivals + sunrise tithis, next 1–31 days |
| get_sunrise_sunset | $0.01 | Verified Kolkata sunrise/sunset for a date |

Publisher keeps 80% of each payment (MCPize fee 20%); settlement is instant
to the publisher's Base wallet. Minimum price on MCPize is $0.01/call.

## How it works
`src/server.py` is a small streamable-HTTP MCP server (only dependency:
`requests`) that proxies JSON-RPC to the production Bongoponji MCP
(https://bongoponji.com/mcp), so verified records, schemas and accuracy
rules are identical to the live server (bongoponji-panjika v1.0.0).

Accuracy rules carried from production: only verified records, with
source_url; Bangladesh civil dates labelled rule-based; unverified
festivals, muhurat and ritual timings are withheld, never invented;
fasting dates are never inferred from sunrise tithis. Coverage has gaps —
tools say so instead of guessing. Kolkata only for panjika/sun times.

## Run locally
```bash
PORT=8080 python3 src/server.py
curl -X POST localhost:8080/mcp -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Publish on MCPize
1. Push this folder to a public GitHub repo.
2. MCPize dashboard → New Server → Public URL → paste repo URL → deploy.
3. Server → Payments → enable x402, network Base mainnet, wallet
   `0x73cf2b2eb72a243602e9dcda9efec6473e5c1741`, enter per-tool prices above.
4. Confirm "Show in marketplace" and publish. No Stripe/KYC needed for x402.

> Building an MCP server or ChatGPT plugin? Free submission checklist: https://gumroad.com/l/rpbygn — full launch kit ($39, from the path that got this plugin approved + published): https://gumroad.com/l/mbfjrb — Landing: https://mcp-launch-kit.pages.dev/
