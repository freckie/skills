---
name: toss-oapi-auth
description: "Configure and troubleshoot Toss Securities Open API authentication. Use when a request mentions 토스증권 Open API OAuth, client_id, client_secret, Client Credentials, access token, allowed IP, Authorization header, openapi.tossinvest.com, API credentials, or rate limits."
---

# Toss Securities Open API Authentication

Use this skill for the shared authentication and API-access layer. It covers client registration, IP allowlisting, OAuth 2.0 Client Credentials token issuance, safe secret handling, and rate-limit/error handling.

## Reference Map

- [references/auth-and-access.md](references/auth-and-access.md): official sources, required setup, headers, rate-limit and error-handling rules.

## Workflow

1. Confirm that the user has registered an Open API client in Toss Securities WTS and registered the server's egress IP in the allowed-IP list.
2. Keep `client_id`, `client_secret`, and access tokens on a trusted server. Use `application/x-www-form-urlencoded` for the token request and the documented Client Credentials fields.
3. Read the live `AuthApi` page before providing token response fields, expiry/caching behavior, or error-code-specific handling.
4. Attach the bearer token to every API call. Add the account header only for account-scoped categories; do not invent an account sequence.
5. Implement bounded retries: honor `Retry-After` for `429`, use exponential backoff with jitter for retryable failures, and record the API `requestId` from error responses for support.

## Security Requirements

- Never expose credentials or access tokens to frontend JavaScript, a mobile binary, screenshots, source control, or logs.
- Do not output a token or secret supplied by the user. Replace it with a placeholder in examples.
- Do not advise bypassing IP restrictions, TLS verification, authorization, or rate limits.
- Use the account list API to obtain an account sequence; do not derive it from an account number or user input.
