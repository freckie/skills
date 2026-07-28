---
name: toss-oapi-order
description: "Implement and safely review Toss Securities Open API order workflows. Use when a request mentions 토스증권 주문, buy, sell, order modify, cancel, order history, buying power, sellable quantity, commissions, conditional order, SINGLE, OCO, OTO, or openapi.tossinvest.com trading APIs."
---

# Toss Securities Open API Orders

Use this skill for order, order-information, and conditional-order implementation. Trading actions can affect real assets: default to code, testable request construction, and preflight validation rather than transmitting an order.

## Reference Map

- [references/order-api-map.md](references/order-api-map.md): order endpoint inventory, live references, header requirements, and current rate-limit notes.

## Safe Workflow

1. Authenticate through `toss-oapi-auth`, then obtain and explicitly select `accountSeq` through `toss-oapi-account`.
2. Read the exact live endpoint and model references before constructing requests. Do not infer order-side, market, currency, order-type, amount/quantity, or conditional-order fields.
3. Before an order flow, query the documented preflight information as relevant: buying power, sellable quantity, and commissions. Handle stale or failed preflight data as a stop condition.
4. For a live submission, show the symbol, side, order type, price/amount/quantity, currency/market, selected account, and resulting risk to the user. Require explicit confirmation in the same task; never reuse an earlier broad authorization.
5. Reconcile the response with order-history/detail APIs. Treat network timeouts and unknown states as reconciliation problems, not permission to blindly retry a create/modify/cancel request.
6. Honor rate limits and the more restrictive documented peak limits. On errors, retain the API request ID without logging credentials or unnecessary account data.

## Conditional Orders

The API supports `SINGLE`, `OCO`, and `OTO` conditional orders. Read the current conditional-order request/model pages before suggesting validation or UX because trigger, linked-order, and lifecycle fields are not interchangeable with regular orders.

## Guardrails

- Never execute a live trade solely because the user asked to “implement” or “test” code.
- Do not bypass confirmation, access controls, account selection, market restrictions, price checks, or rate limits.
- Do not claim that a create, modify, or cancel request succeeded until its documented response and, where necessary, follow-up status are confirmed.
