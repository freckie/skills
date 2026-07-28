# Official Live Documentation

Checked: 2026-07-28. These are live sources, not a pinned API contract.

## Source Of Truth

1. [Interactive Open API guide](https://developers.tossinvest.com/docs) — human-facing reference.
2. [API overview](https://openapi.tossinvest.com/openapi-docs/overview.md) — setup, category inventory, rate-limit groups, headers, and common error model.
3. [Markdown API reference](https://openapi.tossinvest.com/openapi-docs/latest/api-reference/README.md) — endpoint index and links to exact endpoint/model pages.
4. [LLM index](https://developers.tossinvest.com/llms.txt) — current documentation entry points and any published canonical OpenAPI specification.

Use the endpoint page linked from the Markdown API reference for request/response shapes. If the JSON URL named by the LLM index is temporarily unavailable, use the live endpoint Markdown page rather than inferring fields from this summary.

## Category Map

| Category | Specialized skill | API access |
| --- | --- | --- |
| OAuth 2.0 authentication | `toss-oapi-auth` | Bearer token issuance |
| Market data, stock/market info, rankings, indicators | `toss-oapi-market` | Bearer token |
| Account and holdings | `toss-oapi-account` | Bearer token + `X-Tossinvest-Account` |
| Orders and conditional orders | `toss-oapi-order` | Bearer token + `X-Tossinvest-Account` |

Base URL: `https://openapi.tossinvest.com`.
