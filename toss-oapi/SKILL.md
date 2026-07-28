---
name: toss-oapi
description: "Entry-point router for Toss Securities Open API work. Use when a request mentions 토스증권 Open API, Toss Securities API, tossinvest, openapi.tossinvest.com, stock quotes, holdings, orders, conditional orders, or OAuth client credentials, and route to the smallest toss-oapi-* skill."
---

# Toss Securities Open API Router

Use this skill first for Toss Securities Open API work. Route to a specialized skill, then load only its matching reference. The official live API reference is authoritative for exact parameters, schemas, enums, error codes, and rate limits.

## Routing

- Use `toss-oapi-auth` for Open API client registration, allowed-IP setup, OAuth 2.0 Client Credentials tokens, credentials, base URL, common errors, or rate-limit behavior.
- Use `toss-oapi-market` for prices, order books, trades, candles, price limits, stocks, warnings, exchange rates, market calendars, rankings, market indicators, or investor trading.
- Use `toss-oapi-account` for account lists or holdings/portfolio queries.
- Use `toss-oapi-order` for order placement, modification, cancellation, order history, buying power, sellable quantity, commissions, and conditional orders (SINGLE, OCO, OTO).

For a feature spanning categories, load `toss-oapi-auth` first, then the feature-owning skill. Order flows may also need `toss-oapi-account` to select the account.

## Non-Negotiable Rules

1. Open the endpoint-specific live reference before giving code with concrete request or response fields. Do not guess enum values, pagination, price/quantity semantics, or idempotency behavior.
2. Treat client secrets and access tokens as server-side secrets. Never place them in a browser bundle, mobile app, committed file, log, or example output.
3. Send `Authorization: Bearer {access_token}` on every API call. Account, asset, order, and conditional-order APIs also require `X-Tossinvest-Account`.
4. Do not make a live trading request unless the user explicitly asks to execute it and confirms the final order details in that same task. Default to implementation, sandboxing where available, or a dry-run/preflight design.
5. Handle `429` using `Retry-After`; inspect the `X-RateLimit-*` headers. Rate limits are operationally changeable, so verify the live reference before production rollout.

## Live Documentation

Read [references/live-docs.md](references/live-docs.md) for the official URLs, API category map, and source-of-truth order.
