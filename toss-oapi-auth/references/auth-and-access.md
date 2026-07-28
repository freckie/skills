# Authentication And API Access

Checked: 2026-07-28 against the official overview and API reference.

## Live Sources

- [Overview](https://openapi.tossinvest.com/openapi-docs/overview.md)
- [Auth API](https://openapi.tossinvest.com/openapi-docs/latest/api-reference/Apis/AuthApi.md)
- [API reference index](https://openapi.tossinvest.com/openapi-docs/latest/api-reference/README.md)

## Verified Access Model

- Base URL: `https://openapi.tossinvest.com`
- Authentication: OAuth 2.0 Client Credentials Grant via `POST /oauth2/token`.
- Token request: form URL-encoded request using `grant_type=client_credentials`, `client_id`, and `client_secret`.
- General API calls: `Authorization: Bearer {access_token}`.
- Account, asset, order, and conditional-order calls: also send `X-Tossinvest-Account: {accountSeq}`.
- API calls are permitted only from an IP registered in the Toss Securities WTS Open API allowed-IP settings; unregistered IPs are blocked with `403`.

## Rate Limits And Errors

The official overview lists `AUTH` at up to 5 TPS, but limits can change without notice. Read the live response headers:

- `X-RateLimit-Limit`
- `X-RateLimit-Remaining`
- `X-RateLimit-Reset`
- `Retry-After` on `429`

Errors use an `error` envelope that includes a `requestId`, code, message, and optional data. Load the live endpoint page before mapping a code to application behavior.
