# Order And Conditional-Order API Map

Checked: 2026-07-28. Read the linked live API page and its models for exact request/response schemas.

## Live Sources

- [Overview](https://openapi.tossinvest.com/openapi-docs/overview.md)
- [OrderApi](https://openapi.tossinvest.com/openapi-docs/latest/api-reference/Apis/OrderApi.md): create, modify, and cancel orders.
- [OrderHistoryApi](https://openapi.tossinvest.com/openapi-docs/latest/api-reference/Apis/OrderHistoryApi.md): order list and detail.
- [OrderInfoApi](https://openapi.tossinvest.com/openapi-docs/latest/api-reference/Apis/OrderInfoApi.md): buying power, sellable quantity, and commissions.
- [ConditionalOrderApi](https://openapi.tossinvest.com/openapi-docs/latest/api-reference/Apis/ConditionalOrderApi.md): create, modify, and cancel conditional orders.
- [ConditionalOrderHistoryApi](https://openapi.tossinvest.com/openapi-docs/latest/api-reference/Apis/ConditionalOrderHistoryApi.md): conditional-order list and detail.

## Endpoint Inventory

| Group | Endpoints |
| --- | --- |
| Orders | `POST /api/v1/orders`, `POST /api/v1/orders/{orderId}/modify`, `POST /api/v1/orders/{orderId}/cancel` |
| Order history | `GET /api/v1/orders`, `GET /api/v1/orders/{orderId}` |
| Order information | `GET /api/v1/buying-power`, `/sellable-quantity`, `/commissions` |
| Conditional orders | `POST /api/v1/conditional-orders`, `POST /api/v1/conditional-orders/{conditionalOrderId}/modify`, `DELETE /api/v1/conditional-orders/{conditionalOrderId}` |
| Conditional-order history | `GET /api/v1/conditional-orders`, `GET /api/v1/conditional-orders/{conditionalOrderId}` |

All endpoints require both headers:

```text
Authorization: Bearer {access_token}
X-Tossinvest-Account: {accountSeq}
```

The overview currently documents order and order-information limits of up to 6 TPS, reduced to 3 TPS from 09:00–09:10 KST, with separate groups for order history and conditional orders. These values can change; inspect live response headers and source documentation before production release.
