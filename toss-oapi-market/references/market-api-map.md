# Market API Map

Checked: 2026-07-28. Exact fields and enum values live on the linked endpoint pages.

## Live Sources

- [Overview](https://openapi.tossinvest.com/openapi-docs/overview.md)
- [API reference index](https://openapi.tossinvest.com/openapi-docs/latest/api-reference/README.md)

## Endpoint Groups

| Group | Endpoints | Endpoint reference |
| --- | --- | --- |
| Market data | `/api/v1/orderbook`, `/prices`, `/trades`, `/price-limits`, `/candles` | [MarketDataApi](https://openapi.tossinvest.com/openapi-docs/latest/api-reference/Apis/MarketDataApi.md) |
| Stock info | `/api/v1/stocks`, `/api/v1/stocks/{symbol}/warnings` | [StockInfoApi](https://openapi.tossinvest.com/openapi-docs/latest/api-reference/Apis/StockInfoApi.md) |
| Market info | `/api/v1/exchange-rate`, `/api/v1/market-calendar/KR`, `/api/v1/market-calendar/US` | [MarketInfoApi](https://openapi.tossinvest.com/openapi-docs/latest/api-reference/Apis/MarketInfoApi.md) |
| Ranking | `/api/v1/rankings` | [RankingApi](https://openapi.tossinvest.com/openapi-docs/latest/api-reference/Apis/RankingApi.md) |
| Market indicators | `/api/v1/market-indicators/prices`, `/{symbol}/candles`, `/{symbol}/investor-trading` | [MarketIndicatorsApi](https://openapi.tossinvest.com/openapi-docs/latest/api-reference/Apis/MarketIndicatorsApi.md) |

All groups use `Authorization: Bearer {access_token}` only. The overview currently lists separate rate-limit groups for market data, charts, stock, market info, rankings, and indicators; limits are mutable and should be read from the live response headers.
