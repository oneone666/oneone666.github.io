---
outline: deep
---

# Northbound API V2 (Checkout)

Oneverse Checkout is the unified hosted-payment API for game publishers and partners. You create a **Checkout Session** from your backend, redirect the player to the hosted payment page, and fulfill the order when Oneverse delivers a signed **`checkout.session.completed`** webhook.

::: tip Zero PCI scope & unified channels
Oneverse renders the localized payment page (`zh-TW` and `en`), handles provider redirects, retries failed attempts inside the session TTL, and issues Taiwan ECPay B2C e-invoices automatically when configured for your merchant profile.
:::

## Environments & Base URLs

| Environment | API Base URL | Hosted Pay Page |
| --- | --- | --- |
| **Production** | `https://gateway.oneone.com/api/checkout/v2` | Returned in `session.url` |
| **Staging** | `https://gateway.oneverseglobal.com/api/checkout/v2` | Returned in `session.url` |

- **API Version:** `2026-12-14`
- **Content Type:** `application/json; charset=utf-8`
- **Errors:** RFC 9457 `application/problem+json`
- **Webhooks:** [Standard Webhooks](https://www.standardwebhooks.com/) (`whsec_*`, HMAC-SHA256)

## How It Works

```
  Player               Your Backend                Oneverse Gateway + Checkout             PSP
    │                       │                                   │                           │
    │  1. Clicks Buy        │                                   │                           │
    ├──────────────────────>│  2. POST /sessions (HMAC + Idem)  │                           │
    │                       ├──────────────────────────────────>│                           │
    │                       │  3. 201 { id: "cs_...", url }     │                           │
    │  4. Redirect to url   │<──────────────────────────────────┤                           │
    │<──────────────────────┤                                   │                           │
    │                       │                                   │                           │
    │  5. Pays on Oneverse Hosted Page                          │  6. Charge / 3DS / Wallet │
    ├──────────────────────────────────────────────────────────>├──────────────────────────>│
    │                       │                                   │  7. Provider Confirmed    │
    │                       │                                   │<──────────────────────────┤
    │  8. Redirect to return_url?session_id=cs_...              │                           │
    │<──────────────────────────────────────────────────────────┤                           │
    │                       │  9. POST webhook (Standard Webhooks: checkout.session.completed)
    │                       │<──────────────────────────────────┤                           │
    │  10. Grant item       │  10. Return 200 OK                │                           │
    │<──────────────────────┤──────────────────────────────────>│                           │
```

::: warning Never fulfill from `return_url` alone
Players can close their browser before returning to `return_url`, or tamper with query parameters. Always grant in-game items **only** after verifying the `checkout.session.completed` webhook (or confirming `status === "complete"` via `GET /sessions/{session_id}`).
:::

## 5-Minute Quickstart

### Step 1 — Create a Checkout Session

Send a signed `POST /sessions` request with a unique `Idempotency-Key` (UUID v4 recommended):

::: code-group

```bash [cURL]
TIMESTAMP=$(date +%s)
URL="https://gateway.oneverseglobal.com/api/checkout/v2/sessions"
BODY='{"client_reference_id":"order-20261215-0001","currency":"TWD","amount":150000,"game_code":"your-game-code","item":{"id":"pack_3000","name":"3000 Diamonds"},"customer":{"id":"player_88421","email":"player@example.com"},"return_url":"https://merchant.example.com/pay/return","locale":"zh-TW"}'
SIG=$(printf "POST\n%s\n%s\n%s" "$URL" "$TIMESTAMP" "$BODY" | openssl dgst -sha256 -hmac "$ONEVERSE_API_SECRET" | awk '{print $2}')

curl -X POST "$URL" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $ONEVERSE_API_KEY" \
  -H "X-Timestamp: $TIMESTAMP" \
  -H "X-Signature: $SIG" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d "$BODY"
```

```ts [TypeScript / Node]
import { createHmac, randomUUID } from "node:crypto";

const url = "https://gateway.oneverseglobal.com/api/checkout/v2/sessions";
const payload = {
  client_reference_id: "order-20261215-0001",
  currency: "TWD",
  amount: 150000, // NT$1,500.00 (ISO 4217 minor units)
  game_code: "your-game-code",
  item: { id: "pack_3000", name: "3000 Diamonds" },
  customer: { id: "player_88421", email: "player@example.com" },
  return_url: "https://merchant.example.com/pay/return",
  locale: "zh-TW",
};

const rawBody = JSON.stringify(payload);
const timestamp = Math.floor(Date.now() / 1000).toString();
const signature = createHmac("sha256", process.env.ONEVERSE_API_SECRET!)
  .update(`POST\n${url}\n${timestamp}\n${rawBody}`)
  .digest("hex");

const res = await fetch(url, {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "X-API-Key": process.env.ONEVERSE_API_KEY!,
    "X-Timestamp": timestamp,
    "X-Signature": signature,
    "Idempotency-Key": randomUUID(),
  },
  body: rawBody,
});

const session = await res.json();
// Redirect player to session.url
```

```php [PHP]
<?php
$url = 'https://gateway.oneverseglobal.com/api/checkout/v2/sessions';
$rawBody = json_encode([
    'client_reference_id' => 'order-20261215-0001',
    'currency' => 'TWD',
    'amount' => 150000,
    'game_code' => 'your-game-code',
    'item' => ['id' => 'pack_3000', 'name' => '3000 Diamonds'],
    'customer' => ['id' => 'player_88421', 'email' => 'player@example.com'],
    'return_url' => 'https://merchant.example.com/pay/return',
    'locale' => 'zh-TW',
], JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES | JSON_THROW_ON_ERROR);

$timestamp = (string) time();
$signature = hash_hmac('sha256', "POST\n{$url}\n{$timestamp}\n{$rawBody}", getenv('ONEVERSE_API_SECRET'));

$ch = curl_init($url);
curl_setopt_array($ch, [
    CURLOPT_POST => true,
    CURLOPT_POSTFIELDS => $rawBody,
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_HTTPHEADER => [
        'Content-Type: application/json',
        'X-API-Key: ' . getenv('ONEVERSE_API_KEY'),
        'X-Timestamp: ' . $timestamp,
        'X-Signature: ' . $signature,
        'Idempotency-Key: ' . bin2hex(random_bytes(16)),
    ],
]);
$session = json_decode(curl_exec($ch), true);
// Redirect player to $session['url']
```

:::

### Step 2 — Redirect the Player

Redirect the player's browser (top-level navigation — do **not** embed in an `<iframe>`, as the hosted page sends `Content-Security-Policy: frame-ancestors 'none'` and `X-Frame-Options: DENY`) to the `url` returned in the `201 Created` response.

### Step 3 — Verify the Webhook & Grant the Item

When payment succeeds, Oneverse POSTs a signed `checkout.session.completed` event to your webhook endpoint. Verify `webhook-signature`, deduplicate on `webhook-id`, grant the player's item, and return `200 OK`. See [Webhooks & Verification](/reference/northbound-v2/webhooks).

## Money & ISO 4217 Minor Units

All monetary amounts in requests, responses, and webhooks are **positive integers in ISO 4217 minor units**. Never send floats or decimal strings.

| Currency | Exponent | Example Display | API `amount` |
| --- | --- | --- | --- |
| `TWD` | `2` | NT$1,500.00 | `150000` |
| `HKD` | `2` | HK$78.00 | `7800` |
| `MYR` | `2` | RM 49.90 | `4990` |
| `SGD` | `2` | S$12.50 | `1250` |
| `USD` | `2` | $9.99 | `999` |
| `JPY` | `0` | ¥1,500 | `1500` |
| `KRW` | `0` | ₩15,000 | `15000` |

## Session Lifecycle

A Checkout Session moves through four states:

| Status | Meaning | Terminal? |
| --- | --- | --- |
| `open` | Ready for payment on the hosted page. Players can retry failed attempts while `now < expires_at`. | No |
| `processing` | A payment attempt is currently in flight at the payment provider. | No |
| `complete` | Payment succeeded. `checkout.session.completed` is emitted atomically (and TW ECPay e-invoice is queued if enabled). | **Yes** |
| `expired` | Session TTL elapsed or merchant called `POST /sessions/{id}/expire`. `checkout.session.expired` is emitted. | **Yes** |

```
             POST /pay
  ┌──────┐ ────────────> ┌────────────┐   PSP succeeded   ┌──────────┐
  │ open │               │ processing │ ────────────────> │ complete │
  └──┬───┘ <──────────── └─────┬──────┘                   └──────────┘
     │    failed / retry       │
     │     before TTL          │ TTL + in-flight timeout
     │                         v
     │  TTL / cancel     ┌───────────┐
     └──────────────────>│  expired  │
                         └───────────┘
```

::: info Late or Duplicate Provider Confirmations
If a provider confirms a charge **after** a session already expired (or a second attempt succeeds on an already-completed session), Oneverse never silently drops it or double-emits `checkout.session.completed` — it creates an internal `refund_review` record and alerts Oneverse Operations.
:::

## Next Steps

- [Authentication, Signing & Idempotency](/reference/northbound-v2/authentication) — verified test vectors & drop-in signers
- [Sessions API Reference](/reference/northbound-v2/sessions) — every endpoint, parameter, and response schema
- [Webhooks & Verification](/reference/northbound-v2/webhooks) — Standard Webhooks payloads, test vector, and retry policy
- [Errors, Go-Live Checklist & V1 Migration](/reference/northbound-v2/errors-and-testing) — RFC 9457 codes and launch checklist
