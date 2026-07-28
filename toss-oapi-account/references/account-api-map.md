# Account And Holdings API Map

Checked: 2026-07-28.

## Live Sources

- [Overview](https://openapi.tossinvest.com/openapi-docs/overview.md)
- [AccountApi — `GET /api/v1/accounts`](https://openapi.tossinvest.com/openapi-docs/latest/api-reference/Apis/AccountApi.md)
- [AssetApi — `GET /api/v1/holdings`](https://openapi.tossinvest.com/openapi-docs/latest/api-reference/Apis/AssetApi.md)

## Access Requirements

Both endpoints require:

```text
Authorization: Bearer {access_token}
X-Tossinvest-Account: {accountSeq}
```

Obtain `accountSeq` from the account-list response. Do not rely on a number typed by the user. The overview currently lists separate `ACCOUNT` and `ASSET` rate-limit groups; check `X-RateLimit-*` headers at runtime and the live docs before production polling.
