# provenfeed MCP server

Sourced facts on UK businesses from official registers, for AI agents.
Free for 100 calls a day, no key. Ownership chains, groups and history are included on paid calls. Pay as you go above that: https://provenfeed.com/pricing/
AI agents can also pay per REST call with [x402](https://www.x402.org/): 0.01 USDC on Base, no key or sign-up.

Look up any of the 5.7 million companies on the Companies House register by number, website or name, and see what
each register records: company status and filings, CQC care registration and ratings, goods vehicle operator
licences, and the chain of company owners up to the ultimate parent. Search care providers in England and goods
vehicle operators in Great Britain by area, size, rating or owner. Dentists and private clinics in England (CQC
register) are on https://provenfeed.com/dental/ with static JSON. Every answer carries the register's date and source.

This is a remote server: there is nothing to install or run.

## Connect

Endpoint (streamable HTTP, no auth): `https://provenfeed.com/mcp`

Claude Code:

```
claude mcp add --transport http provenfeed https://provenfeed.com/mcp
```

Claude Desktop, Cursor and other clients with remote MCP support:

```json
{ "mcpServers": { "provenfeed": { "url": "https://provenfeed.com/mcp" } } }
```

Clients that only run local (stdio) servers:

```json
{ "mcpServers": { "provenfeed": { "command": "npx", "args": ["-y", "mcp-remote", "https://provenfeed.com/mcp"] } } }
```

## Try asking

- Look up the company behind hc-one.co.uk and who ultimately owns it.
- How many care homes are there in Kent, and which groups run the most of them?
- List haulage operators with a depot in the B6 postcode district and more than 20 vehicles.
- What does Companies House record for company 02972724, and does it hold operator licences?
- How many UK companies were incorporated last month?

## Tools

| Tool | What it does |
|---|---|
| verify_business | Any UK company by number, website or name: what Companies House, CQC and the operator licence register record, plus corporate owners |
| register_stats | Totals over the Companies House register: by status, company type and incorporation month or year |
| search_providers | Filter care providers in England: region, council area, type, CQC rating, beds, owner |
| search_operators | Filter goods vehicle operators in Great Britain: traffic area, depot postcode district, vehicles, licence type |
| get_ownership | Company owners up to the ultimate parent, sister providers, former owners with dates |
| list_groups | Care groups by ultimate owner, largest first |
| get_group | One care group and every provider under it |
| resolve_provider | Messy name, website or postcode to the right care provider, with a match score |
| check_provider | CQC registration and ratings with dates |
| get_provider | Full care provider record |
| similar_providers | Providers of the same type, region and size |

All 11 tools are read-only. Dentists and private clinics are not in the tools yet (static JSON at
https://provenfeed.com/api/v0/dental/summary.json and /api/v0/dental/providers/<CQC provider id>.json).

## REST API

The same data over plain HTTP: docs at https://provenfeed.com/api/, OpenAPI at
https://provenfeed.com/api/v1/openapi.json. Rate limit 60 requests a minute per IP. Free for 100 calls a day, no key;
above that send a key from https://provenfeed.com/pricing/ as `Authorization: Bearer <key>`.
Or pay per call with x402, no key: past the free limit a data call answers 402 with the terms (`PAYMENT-REQUIRED`
header for x402 v2, `accepts` in the body for v1); retry with `PAYMENT-SIGNATURE` or `X-PAYMENT`. 0.01 USDC on Base
(eip155:8453). Payment is verified and settled before data is sent; the receipt is in `PAYMENT-RESPONSE`.

## Data

Company-level data only: no personal names, phone numbers, emails or street addresses. Rebuilt from the official
files each time a publisher releases a new one, and every answer gives the date of the file it came from.

Contains Companies House data, CQC data and public sector information from the Traffic Commissioners, licensed under
the Open Government Licence v3.0. Information, not advice.

Contact: hello@provenfeed.com
