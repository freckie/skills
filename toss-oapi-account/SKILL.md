---
name: toss-oapi-account
description: "Implement Toss Securities Open API account and holdings features. Use when a request mentions 토스증권 계좌, account list, accountSeq, X-Tossinvest-Account, holdings, portfolio, valuation, profit/loss, or asset APIs through openapi.tossinvest.com."
---

# Toss Securities Open API Account And Holdings

Use this skill for account discovery and portfolio/holdings retrieval. These are account-scoped APIs and require both a bearer token and the `X-Tossinvest-Account` header.

## Reference Map

- [references/account-api-map.md](references/account-api-map.md): endpoint links and account-header requirements.

## Workflow

1. Authenticate via `toss-oapi-auth` and call the account-list endpoint to retrieve the authorized account sequence.
2. Select the user's intended account explicitly; do not parse, construct, or guess `accountSeq`.
3. Call the account or holdings endpoint with the bearer token and `X-Tossinvest-Account`.
4. Read the endpoint-specific live reference before mapping valuations, P/L, quantities, currencies, or pagination to a domain model.
5. Minimize retention and logging of account and portfolio data. Redact account identifiers from diagnostics.

## Output Rules

- Treat holdings and valuations as sensitive financial data.
- Do not transform account data into trading advice or make unstated tax/performance claims.
- Preserve supplied currency, valuation time, and missing/partial-data states.
