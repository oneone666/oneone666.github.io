---
outline: deep
---

# Checkout Sessions API

All paths below are relative to the Checkout v2 base URL:
- **Production:** `https://gateway.oneone.com/api/checkout/v2`
- **Staging:** `https://gateway.oneverseglobal.com/api/checkout/v2`

Timestamps are ISO 8601 with a UTC offset, today `+08:00` (for example `2026-12-15T16:00:00+08:00`). Parse the offset; do not assume UTC.

## Create Session <Badge text="POST /sessions" type="tip" />

Creates a new Checkout Session and returns the hosted payment page `url`.

### Request Body

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `client_reference_id` | `string` (max 128) | **Yes** | Your unique order/transaction ID. Unique per merchant. |
| `currency` | `string` (ISO 4217) | **Yes** | 3-letter uppercase currency code (e.g. `TWD`, `HKD`, `MYR`, `JPY`, `USD`). |
| `amount` | `integer` | **Yes** | Positive amount in ISO 4217 minor units (e.g. `150000` = NT$1,500.00). |
| `game_code` | `string` (max 64) | **Yes** | Game identifier configured on your merchant allow-list. |
| `item` | `object` | **Yes** | Item being purchased (`id`, `name`, optional `description`). |
| `item.id` | `string` (max 128) | **Yes** | SKU / product item ID. |
| `item.name` | `string` (max 200) | **Yes** | Display name shown on the hosted pay page and TW e-invoice. |
| `item.description` | `string` (max 500) | No | Optional subtitle shown on the hosted pay page. |
| `customer` | `object` | **Yes** | Player/buyer identity (`id`, optional `email`, optional `phone`). |
| `customer.id` | `string` (max 128) | **Yes** | Your player/user ID. |
| `customer.email` | `string` (email) | No | Pre-fills e-invoice / receipt email if provided. |
| `customer.phone` | `string` (max 32) | No | Optional phone number. |
| `return_url` | `string` (HTTPS URL) | **Yes** | Where the player is redirected after paying. Host must match your merchant's `allowed_return_hosts`. |
| `cancel_url` | `string` (HTTPS URL) | No | Optional cancel URL (host must also match `allowed_return_hosts`). |
| `payment_channels` | `string[]` | No | Optional subset of your allowed channels (e.g. `["cards", "pxpayplus"]`). Omit to show all allowed channels for that currency. |
| `locale` | `"zh-TW" \| "en"` | No | Hosted page language. Defaults to your merchant's `default_locale`. |
| `expires_in_seconds` | `integer` (300–3600) | No | Session TTL in seconds. Defaults to merchant config (typically `900`). |
| `metadata` | `Record<string, string>` | No | Up to 20 key-value string pairs (e.g. `server_id`, `role_id`), echoed verbatim in webhooks. |

### Response (`201 Created`)

```json
{
  "id": "cs_8f3a9c2e1b4d70a6f5e2c1b0a9d8e7f6",
  "object": "checkout.session",
  "status": "open",
  "url": "https://checkout.oneone.com/cs_8f3a9c2e1b4d70a6f5e2c1b0a9d8e7f6",
  "client_reference_id": "order-20261215-0001",
  "currency": "TWD",
  "amounts": {
    "subtotal": 150000,
    "discount": 0,
    "total": 150000
  },
  "game_code": "ragnarok-twilight",
  "item": {
    "id": "pack_3000",
    "name": "3000 Diamonds",
    "description": "Bonus 300 Diamonds"
  },
  "customer": {
    "id": "player_88421",
    "email": "player@example.com"
  },
  "return_url": "https://merchant.example.com/pay/return",
  "cancel_url": null,
  "locale": "zh-TW",
  "payment_channel": null,
  "payment_provider": null,
  "payment_id": null,
  "provider_reference_id": null,
  "metadata": {
    "server_id": "tw-01",
    "role_id": "role_1001"
  },
  "expires_at": "2026-12-15T08:15:00+08:00",
  "paid_at": null,
  "expired_at": null,
  "expire_reason": null,
  "created_at": "2026-12-15T08:00:00+08:00"
}
```

---

## Retrieve Session <Badge text="GET /sessions/{session_id}" type="info" />

Fetches the latest state of a single Checkout Session. Safe to poll as a fallback if your webhook endpoint experienced downtime.

```json
{
  "id": "cs_8f3a9c2e1b4d70a6f5e2c1b0a9d8e7f6",
  "object": "checkout.session",
  "status": "complete",
  "url": "https://checkout.oneone.com/cs_8f3a9c2e1b4d70a6f5e2c1b0a9d8e7f6",
  "client_reference_id": "order-20261215-0001",
  "currency": "TWD",
  "amounts": {
    "subtotal": 150000,
    "discount": 0,
    "total": 150000
  },
  "payment_channel": "cards",
  "payment_provider": "SONET",
  "payment_id": "01JXYZ9ABCDEFGHJKMNPQRST01",
  "provider_reference_id": "SN202612150001",
  "paid_at": "2026-12-15T08:02:14+08:00",
  "expires_at": "2026-12-15T08:15:00+08:00",
  "created_at": "2026-12-15T08:00:00+08:00"
}
```

---

## List Sessions <Badge text="GET /sessions" type="info" />

Lists sessions for your merchant in reverse chronological order using opaque cursor pagination.

### Query Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `limit` | `integer` (1–100) | `25` | Number of sessions per page. |
| `cursor` | `string` | — | Opaque `next_cursor` returned by the previous page. |
| `status` | `string` | — | Filter by `open`, `processing`, `complete`, or `expired`. |
| `client_reference_id` | `string` | — | Exact match lookup by your order reference. |
| `created_from` | ISO 8601 timestamp | — | Filter sessions with `created_at >= created_from`. |
| `created_to` | ISO 8601 timestamp | — | Filter sessions with `created_at < created_to` (exclusive). |

### Response (`200 OK`)

```json
{
  "object": "list",
  "data": [
    {
      "id": "cs_8f3a9c2e1b4d70a6f5e2c1b0a9d8e7f6",
      "object": "checkout.session",
      "status": "complete"
    }
  ],
  "has_more": true,
  "next_cursor": "eyJjcmVhdGVkX2F0IjoiMjAyNi0xMi0xNVQwODowMDowMFoiLCJpZCI6ImNzXzh...In0"
}
```

---

## Expire Session <Badge text="POST /sessions/{session_id}/expire" type="warning" />

Cancels an `open` Checkout Session immediately and emits `checkout.session.expired` with `expire_reason: "merchant_requested"`. Requires `Idempotency-Key`.

- Returns **`200 OK`** with the updated session (`status: "expired"`).
- Returns **`409 Conflict`** if the session is currently `processing` (`code: session_in_progress`) or already `complete` (`code: session_already_complete`).

---

## Connectivity Check <Badge text="GET /health" type="info" />

Verifies your API key, HMAC signing, and gateway routing end-to-end:

```json
{
  "status": "ok",
  "module": "checkout",
  "request_id": "20261215150000-a1b2-c3d4e5f6"
}
```
