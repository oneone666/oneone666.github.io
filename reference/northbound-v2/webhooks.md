---
outline: deep
---

# Webhooks & Standard Webhooks Verification

Oneverse Checkout delivers asynchronous lifecycle events to your HTTPS webhook endpoint using the **[Standard Webhooks](https://www.standardwebhooks.com/)** specification.

::: tip Use an official SDK or the 20-line verifier below
Because Oneverse follows the Standard Webhooks spec verbatim, you can verify events with any off-the-shelf `standardwebhooks` library (Node, Go, Python, PHP, Java, Rust, C#) or with the drop-in snippets on this page.
:::

## Event Types

| Event Type | When It Fires | Action Recommended |
| --- | --- | --- |
| `checkout.session.completed` | Payment confirmed by PSP (atomic with session completion). | **Grant in-game item** (deduplicated by `webhook-id` / `session_id`). |
| `checkout.session.expired` | Session TTL elapsed or merchant called `/expire`. | Release reserved inventory / mark order expired. |
| `invoice.issued` | Taiwan ECPay B2C e-invoice issued (`tw_ecpay` merchants). | Optional: store `invoice_number` / `relate_number` for customer support. |
| `invoice.failed` | Taiwan ECPay e-invoice failed after retries. | Optional: Oneverse Ops is also alerted automatically. |

### `checkout.session.completed` Payload

```json
{
  "id": "evt_4b7e91a2c3d4e5f60718293a4b5c6d7e",
  "type": "checkout.session.completed",
  "api_version": "2026-12-14",
  "created_at": "2026-12-14T08:02:00+08:00",
  "data": {
    "session_id": "cs_8f3a9c2e1b4d70a6f5e2c1b0a9d8e7f6",
    "client_reference_id": "order-20261214-0001",
    "status": "complete",
    "currency": "TWD",
    "amounts": {
      "subtotal": 150000,
      "discount": 0,
      "total": 150000
    },
    "game_code": "ggv-ra-star",
    "item": {
      "id": "pack_3000",
      "name": "3000 Diamonds",
      "description": "Bonus 300 Diamonds"
    },
    "customer": {
      "id": "player_88421",
      "email": "player@example.com"
    },
    "payment_channel": "pxpayplus",
    "payment_provider": "PXPAYPLUS",
    "payment_id": "01JXYZ9ABCDEFGHJKMNPQRST01",
    "provider_reference_id": "PX2026121400009912",
    "metadata": {
      "server_id": "tw-1",
      "role_id": "r_9921"
    },
    "paid_at": "2026-12-14T08:01:58+08:00"
  }
}
```

### `checkout.session.expired` Payload

```json
{
  "id": "evt_91c2d3e4f5a6b7c8d9e0f1a2b3c4d5e6",
  "type": "checkout.session.expired",
  "api_version": "2026-12-14",
  "created_at": "2026-12-14T08:15:01+08:00",
  "data": {
    "session_id": "cs_8f3a9c2e1b4d70a6f5e2c1b0a9d8e7f6",
    "client_reference_id": "order-20261214-0001",
    "status": "expired",
    "expire_reason": "ttl_elapsed",
    "expired_at": "2026-12-14T08:15:00+08:00"
  }
}
```

## Headers Sent on Every Delivery

| Header | Example | Description |
| --- | --- | --- |
| `webhook-id` | `evt_4b7e91a2c3d4e5f60718293a4b5c6d7e` | Stable unique event ID across all retries. **Deduplicate on this value.** |
| `webhook-timestamp` | `1797235320` | Unix seconds when this delivery attempt was signed. Reject if `> 300s` off current time. |
| `webhook-signature` | `v1,kOzsYKFVfc8SaYeMyFn5CFxKZuCwaDf5Fo6NvaiTkug=` | Space-delimited list of `v1,<base64>` signatures. During secret rotation, both new and previous signatures are sent: `v1,<new> v1,<old>`. |
| `User-Agent` | `Oneverse-Checkout-Webhooks/2.0` | Fixed user agent. |

## Verifying Signatures

1. Check `|now - int(webhook-timestamp)| <= 300` seconds.
2. Strip the `whsec_` prefix from your signing secret and **base64-decode** it to obtain the raw 32-byte HMAC key.
3. Build the signed payload string using the **exact raw HTTP request body bytes**:
   ```text
   {webhook-id}.{webhook-timestamp}.{raw_body}
   ```
4. Compute `expected = base64(HMAC-SHA256(key = raw_32_byte_key, message = signed_payload))`.
5. Split `webhook-signature` on whitespace; accept the request if **any** `v1,<sig>` token matches `expected` using a constant-time comparison.

### Reference Verifiers

::: code-group

```ts [TypeScript / Node]
import { createHmac, timingSafeEqual } from "node:crypto";

export function verifyWebhook(
  rawBody: string,
  headers: { id: string; timestamp: string; signature: string },
  whsecSecret: string,
  toleranceSeconds = 300,
): boolean {
  const ts = Number(headers.timestamp);
  if (!Number.isInteger(ts) || Math.abs(Math.floor(Date.now() / 1000) - ts) > toleranceSeconds) {
    return false;
  }

  const key = Buffer.from(whsecSecret.replace(/^whsec_/, ""), "base64");
  const expected = createHmac("sha256", key)
    .update(`${headers.id}.${headers.timestamp}.${rawBody}`, "utf8")
    .digest("base64");
  const expectedBuf = Buffer.from(expected, "utf8");

  return headers.signature
    .trim()
    .split(/\s+/)
    .some((part) => {
      const [version, sig] = part.split(",", 2);
      if (version !== "v1" || !sig) return false;
      const sigBuf = Buffer.from(sig, "utf8");
      return sigBuf.length === expectedBuf.length && timingSafeEqual(expectedBuf, sigBuf);
    });
}
```

```php [PHP]
<?php
function verifyWebhook(
    string $rawBody,
    string $webhookId,
    string $webhookTimestamp,
    string $signatureHeader,
    string $whsecSecret,
    int $toleranceSeconds = 300,
): bool {
    if (! ctype_digit($webhookTimestamp) || abs(time() - (int) $webhookTimestamp) > $toleranceSeconds) {
        return false;
    }

    $rawKey = base64_decode((string) preg_replace('/^whsec_/', '', $whsecSecret), true);
    if ($rawKey === false || $rawKey === '') {
        return false;
    }

    $expected = base64_encode(hash_hmac('sha256', "{$webhookId}.{$webhookTimestamp}.{$rawBody}", $rawKey, true));

    foreach (preg_split('/\s+/', trim($signatureHeader)) ?: [] as $part) {
        [$version, $sig] = array_pad(explode(',', $part, 2), 2, '');
        if ($version === 'v1' && hash_equals($expected, $sig)) {
            return true;
        }
    }

    return false;
}
```

```go [Go]
package oneverse

import (
	"crypto/hmac"
	"crypto/sha256"
	"encoding/base64"
	"math"
	"strconv"
	"strings"
	"time"
)

func VerifyWebhook(rawBody, webhookID, webhookTimestamp, sigHeader, whsecSecret string) bool {
	ts, err := strconv.ParseInt(webhookTimestamp, 10, 64)
	if err != nil || math.Abs(float64(time.Now().Unix()-ts)) > 300 {
		return false
	}

	rawKey, err := base64.StdEncoding.DecodeString(strings.TrimPrefix(whsecSecret, "whsec_"))
	if err != nil || len(rawKey) == 0 {
		return false
	}

	mac := hmac.New(sha256.New, rawKey)
	mac.Write([]byte(webhookID + "." + webhookTimestamp + "." + rawBody))
	expected := base64.StdEncoding.EncodeToString(mac.Sum(nil))

	for _, part := range strings.Fields(sigHeader) {
		v, sig, ok := strings.Cut(part, ",")
		if ok && v == "v1" && hmac.Equal([]byte(expected), []byte(sig)) {
			return true
		}
	}
	return false
}
```

```python [Python]
import base64
import hashlib
import hmac
import time

def verify_webhook(raw_body: str, webhook_id: str, webhook_timestamp: str, sig_header: str, whsec_secret: str) -> bool:
    if not webhook_timestamp.isdigit() or abs(int(time.time()) - int(webhook_timestamp)) > 300:
        return False

    raw_key = base64.b64decode(whsec_secret.removeprefix("whsec_"))
    expected = base64.b64encode(
        hmac.new(raw_key, f"{webhook_id}.{webhook_timestamp}.{raw_body}".encode("utf-8"), hashlib.sha256).digest()
    ).decode("ascii")

    for part in sig_header.strip().split():
        version, _, sig = part.partition(",")
        if version == "v1" and hmac.compare_digest(expected, sig):
            return True
    return False
```

:::

## Verified Webhook Test Vector

Test your verifier against this exact payload before going live:

| Field | Value |
| --- | --- |
| Endpoint Secret | `whsec_MDEyMzQ1Njc4OWFiY2RlZjAxMjM0NTY3ODlhYmNkZWY=` |
| `webhook-id` | `evt_4b7e91a2c3d4e5f60718293a4b5c6d7e` |
| `webhook-timestamp` | `1797235320` |
| Expected `webhook-signature` | `v1,kOzsYKFVfc8SaYeMyFn5CFxKZuCwaDf5Fo6NvaiTkug=` |

**Exact Raw Body (UTF-8, no trailing newline):**

```json
{"id":"evt_4b7e91a2c3d4e5f60718293a4b5c6d7e","type":"checkout.session.completed","api_version":"2026-12-14","created_at":"2026-12-14T08:02:00Z","data":{"session_id":"cs_8f3a9c2e1b4d70a6f5e2c1b0a9d8e7f6","client_reference_id":"order-20261214-0001","status":"complete","currency":"TWD","amounts":{"subtotal":150000,"discount":0,"total":150000},"game_code":"ggv-ra-star","item":{"id":"pack_3000","name":"3000 Diamonds","description":"Bonus 300 Diamonds"},"customer":{"id":"player_88421","email":"player@example.com"},"payment_channel":"pxpayplus","payment_provider":"PXPAYPLUS","payment_id":"01JXYZ9ABCDEFGHJKMNPQRST01","provider_reference_id":"PX2026121400009912","metadata":{"server_id":"tw-1","role_id":"r_9921"},"paid_at":"2026-12-14T08:01:58Z"}}
```

## Delivery Guarantees, Retries & Best Practices

- **Fast acknowledgement:** Return any `2xx` HTTP status within **10 seconds**. Queue slow fulfillment work asynchronously after persisting `webhook-id` in your database.
- **No redirects:** Oneverse does **not** follow `3xx` redirects on webhook endpoints and requires public `https://` URLs.
- **Retry schedule (up to 72 hours):** `immediate`, `+10s`, `+30s`, `+2m`, `+5m`, `+15m`, `+30m`, `+1h`, `+2h`, `+6h`, `+12h`, `+24h`, `+24h`, measured from the previous attempt. No jitter is added; delivery stops after 72 hours.
- **Idempotency:** Store `webhook-id` in a `UNIQUE` inbox table inside the same DB transaction as your item grant. If you receive a duplicate `webhook-id`, return `200 OK` without granting twice.
- **Out-of-order safety:** Event order is not guaranteed (e.g. `invoice.issued` may arrive before a retried `checkout.session.completed`). Handle each event type independently.
