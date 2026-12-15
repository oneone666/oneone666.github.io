---
outline: deep
---

# Errors, Go-Live Checklist & V1 Migration

## Error Format (RFC 9457)

All Checkout v2 errors return `Content-Type: application/problem+json` with a machine-readable `code` and a `request_id` you can share with Oneverse Support:

```json
{
  "type": "https://docs.oneone.com/errors/validation-failed",
  "title": "Validation Failed",
  "status": 422,
  "detail": "One or more fields failed validation.",
  "instance": "/v2/checkout/sessions",
  "code": "validation_failed",
  "request_id": "20261215150000-a1b2-c3d4e5f6",
  "errors": [
    {
      "field": "return_url",
      "code": "validation_error",
      "message": "The return_url host is not in your merchant allow-list."
    }
  ]
}
```

### Error Code Reference

| HTTP | `code` | Retryable? | Remedy |
| --- | --- | --- | --- |
| `401` | — (Gateway) | No | Check `X-API-Key`, `X-Timestamp` (within ±300s), and `X-Signature` canonical string. |
| `403` | — (Gateway) | No | Tenant is inactive or disabled. Contact Oneverse Operations. |
| `404` | `not_found` | No | Session ID does not exist or belongs to a different merchant. |
| `409` | `duplicate_client_reference_id` | No | `client_reference_id` was already used. Use a new reference or fetch the existing session via `GET /sessions?client_reference_id=...`. |
| `409` | `idempotency_key_conflict` | No | Same `Idempotency-Key` was sent with a different body/path. Generate a fresh key. |
| `409` | `idempotency_key_in_use` | **Yes** | Identical request is still in flight. Retry after `Retry-After` seconds. |
| `409` | `session_in_progress` | **Yes** | Cannot expire a session while a payment attempt is active at the PSP. |
| `409` | `session_already_complete` | No | Session is already paid and cannot be expired. |
| `422` | `invalid_idempotency_key` | No | Send an `Idempotency-Key` header on every `POST`: 1–128 printable ASCII characters, no spaces. |
| `422` | `validation_failed` | No | Inspect `errors[]` (check currency minor units, allowed game code, allowed channels, and `return_url` allow-list). |
| `502` / `503` | — | **Yes** | Retry with the **same** `Idempotency-Key`. |

::: info Rate limits
Checkout does not enforce a rate limit today. If you ever receive `429`, wait for `Retry-After` and retry with the same `Idempotency-Key`.
:::

## Taiwan E-Invoices (`tw_ecpay`)

For Taiwan merchants configured with `invoice_entity = tw_ecpay`:
- The hosted payment page automatically collects the player's e-invoice choice (Oneverse member carrier, mobile barcode `/XXXXXXX`, natural person certificate, company Tax ID, or donation code).
- When payment succeeds, Oneverse atomically records a `checkout_invoices` row and issues the e-invoice through ECPay in the background, with retries.
- Company (Tax ID) invoices are printed, so the hosted page also asks for the company address.
- No extra API parameters are required from your backend.

## Pre-Launch Go-Live Checklist

Before switching to production (`https://gateway.oneone.com/api/checkout/v2`), verify every item on staging (`https://gateway.oneverseglobal.com/api/checkout/v2`):

- [ ] **Request signing verified** against the [cryptographic test vector](/reference/northbound-v2/authentication#verified-cryptographic-test-vector).
- [ ] **Webhook verification tested** against the [Standard Webhooks test vector](/reference/northbound-v2/webhooks#verified-webhook-test-vector) (including dual-signature space-delimited headers during rotation).
- [ ] **Idempotency wired** on every `POST /sessions` and `POST /sessions/{id}/expire` call (UUID v4 per logical order).
- [ ] **Webhook deduplication** persisted in a `UNIQUE` inbox table keyed on `webhook-id` inside your fulfillment transaction.
- [ ] **Fulfillment driven by webhook** (`checkout.session.completed`), **never** by `return_url` query params alone.
- [ ] **Top-level redirect** used for `session.url` (never embedded in an `<iframe>`).
- [ ] **All `return_url` / `cancel_url` hostnames** registered with Oneverse Operations in `allowed_return_hosts`.
- [ ] **Key rotation tested** with an overlap window so your team can rotate API keys and `whsec_*` webhook secrets with zero downtime.

## Migrating from Northbound V1

| Concept | Northbound V1 (Legacy) | Northbound V2 (Checkout) |
| --- | --- | --- |
| **Base URL** | Per-region store (`games.oneone.com`, `tw.oneone.com`, `hk.oneone.com`) | Unified Gateway (`gateway.oneone.com/api/checkout/v2`) |
| **Auth** | `POST /api/northbound/login` (UUID + password) for a Bearer token, plus an `X-Signature` HMAC-SHA256 of method, URL and body | Stateless `X-API-Key` + `X-Timestamp` + `X-Signature` |
| **Create Order** | `POST /api/northbound/transactions` | `POST /sessions` (with `Idempotency-Key`) |
| **Amounts** | Mixed major/minor units per region | Strict ISO 4217 integer minor units everywhere |
| **Hosted Page** | Per-store paylink | Unified Blade hosted page (`zh-TW` / `en`, strict CSP) |
| **Webhooks** | Custom unsigned or sorted-key HMAC | Standard Webhooks (`whsec_*`, 72h retries, dual-key rotation) |
| **Errors** | Store-specific JSON codes | RFC 9457 `application/problem+json` + `request_id` |

::: info Existing Taiwan V1 Publishers
Existing Taiwan publishers on `tw.oneone.com/northbound/api/*` are migrated transparently via Oneverse's server-side adapter with **zero publisher code changes required**. New integrations and direct HK/regional publishers should integrate directly with Northbound V2.
:::
