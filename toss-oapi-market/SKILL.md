---
name: toss-oapi-market
description: "Implement Toss Securities Open API market-data features. Use when a request mentions 토스증권 시세, stock quote, order book, trades, candles, price limits, stock information, warnings, exchange rate, market calendar, rankings, market indicators, or investor trading through openapi.tossinvest.com."
---

# Toss Securities Open API Market Data

Use this skill for non-account-scoped market, stock, and market-indicator data. These APIs require a bearer token but not `X-Tossinvest-Account`.

## Reference Map

- [references/market-api-map.md](references/market-api-map.md): endpoint inventory, live endpoint pages, and current access/rate-limit notes.

## Workflow

1. Identify the data domain and read its exact live endpoint page before coding: query names, symbol format, market/currency filters, pagination, time zone, units, and candle interval semantics are endpoint-specific.
2. Obtain and cache a server-side OAuth token through `toss-oapi-auth`; do not require an account header for this category.
3. Preserve the API's response types. Do not silently convert currencies, prices, timestamps, trading sessions, or missing market data.
4. Display freshness, market, currency, and session context in user-facing products when it affects interpretation.
5. Monitor rate-limit headers and use throttling/batching appropriate to the endpoint group. Recheck live limits before a production polling design.

## Output Rules

- State the live endpoint reference used when giving concrete code.
- Distinguish factual market data from investment advice. Do not present a ranking, warning, or indicator as a recommendation to trade.
- Do not fabricate real-time guarantees, supported symbol formats, or market-session behavior.
