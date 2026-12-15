---
outline: deep
---

# Authentication, Signing & Idempotency

Every request to `/api/checkout/v2/*` is authenticated at the Oneverse API Gateway using your tenant API key and an HMAC-SHA256 signature.

## Required Headers

| Header | Required | Format | Description |
| --- | --- | --- | --- |
| `X-API-Key` | Always | `prod_key_...` / `test_key_...` | Your tenant API key (issued once on onboarding or rotation). |
| `X-Timestamp` | Always | Unix epoch seconds (integer string) | Must be within `±300` seconds of gateway server time. |
| `X-Signature` | Always | Lowercase hex HMAC-SHA256 | Computed over the canonical string below using your `api_secret`. |
| `Idempotency-Key` | All `POST` | 1–128 printable ASCII chars | Prevents duplicate sessions or side effects on retries (UUID v4 recommended). |
| `X-Request-ID` | Optional | String | Echoed back on every response and recorded in Oneverse logs for support tracing. |

## Request Signature Formula

Join four components with Unix newlines (`\n`):

```text
METHOD\nFULL_URL\nTIMESTAMP\nRAW_BODY
```

- **`METHOD`**: Uppercase HTTP verb (`POST`, `GET`).
- **`FULL_URL`**: Exact scheme, host, optional non-default port, path, and raw query string (e.g. `https://gateway.oneone.com/api/checkout/v2/sessions?limit=20`).
- **`TIMESTAMP`**: Exact `X-Timestamp` header string.
- **`RAW_BODY`**: Exact UTF-8 bytes sent in the HTTP request body (`""` for `GET` or empty body).
- **`X-Signature`**: `hex(HMAC-SHA256(key = api_secret, message = canonical_string))`.

::: tip Common Pitfall
Always serialize your JSON body **once** into a string/byte buffer, sign that exact string, and send that exact string as the HTTP body. Re-encoding JSON after signing can change key order or spacing and cause `401 Invalid Signature`.
:::

### Reference Signing Snippets

::: code-group

```ts [TypeScript / Node]
import { createHmac } from "node:crypto";

export function signRequest(
  secret: string,
  method: string,
  fullUrl: string,
  timestamp: string,
  rawBody = "",
): string {
  const canonical = `${method.toUpperCase()}\n${fullUrl}\n${timestamp}\n${rawBody}`;
  return createHmac("sha256", secret).update(canonical, "utf8").digest("hex");
}
```

```php [PHP]
<?php
function signRequest(
    string $secret,
    string $method,
    string $fullUrl,
    string $timestamp,
    string $rawBody = '',
): string {
    $canonical = implode("\n", [strtoupper($method), $fullUrl, $timestamp, $rawBody]);
    return hash_hmac('sha256', $canonical, $secret);
}
```

```go [Go]
package oneverse

import (
	"crypto/hmac"
	"crypto/sha256"
	"encoding/hex"
	"strings"
)

func SignRequest(secret, method, fullURL, timestamp, rawBody string) string {
	canonical := strings.ToUpper(method) + "\n" + fullURL + "\n" + timestamp + "\n" + rawBody
	mac := hmac.New(sha256.New, []byte(secret))
	mac.Write([]byte(canonical))
	return hex.EncodeToString(mac.Sum(nil))
}
```

```python [Python]
import hashlib
import hmac

def sign_request(secret: str, method: str, full_url: str, timestamp: str, raw_body: str = "") -> str:
    canonical = f"{method.upper()}\n{full_url}\n{timestamp}\n{raw_body}"
    return hmac.new(secret.encode("utf-8"), canonical.encode("utf-8"), hashlib.sha256).hexdigest()
```

```java [Java]
import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;
import java.nio.charset.StandardCharsets;
import java.util.HexFormat;

public final class OneverseSigner {
    public static String signRequest(String secret, String method, String fullUrl, String timestamp, String rawBody) throws Exception {
        String canonical = method.toUpperCase() + "\n" + fullUrl + "\n" + timestamp + "\n" + rawBody;
        Mac mac = Mac.getInstance("HmacSHA256");
        mac.init(new SecretKeySpec(secret.getBytes(StandardCharsets.UTF_8), "HmacSHA256"));
        return HexFormat.of().formatHex(mac.doFinal(canonical.getBytes(StandardCharsets.UTF_8)));
    }
}
```

:::

## Response Integrity (`X-Response-Signature`)

For every authenticated response forwarded through the gateway, Oneverse attaches `X-Response-Signature`:

```text
X-Response-Signature = hex(HMAC-SHA256(key = api_secret, message = request_X_API_Key + raw_response_body))
```

Compare using a constant-time equality check (`timingSafeEqual` / `hash_equals` / `hmac.Equal`). Note that unauthenticated early gateway errors (`401`, `403` inactive tenant, `502`, `504`) do not include `X-Response-Signature`.

## Verified Cryptographic Test Vector

Use these exact inputs in a unit test to verify your request and response signing before calling staging:

| Field | Value |
| --- | --- |
| `X-API-Key` | `test_01JXYZ9ABCDEFGHJKMNPQRST` |
| `api_secret` | `sk_test_example_secret_do_not_use_in_prod` |
| `METHOD` | `POST` |
| `FULL_URL` | `https://gateway.oneone.com/api/checkout/v2/sessions` |
| `X-Timestamp` | `1797235200` |

**Exact Raw Request Body (UTF-8, no trailing newline):**

```json
{"client_reference_id":"order-20261214-0001","currency":"TWD","amount":150000,"game_code":"ggv-ra-star","item":{"id":"pack_3000","name":"3000 Diamonds","description":"Bonus 300 Diamonds"},"customer":{"id":"player_88421","email":"player@example.com"},"return_url":"https://merchant.example.com/pay/return","locale":"zh-TW"}
```

**Expected `X-Signature`:**

```text
a69fb3008c2399c64c9b84abd14280edde1b505218a9384c227b2732ba3d0eac
```

**Expected `X-Response-Signature`** for raw response body `{"id":"cs_8f3a9c2e1b4d70a6f5e2c1b0a9d8e7f6","status":"open"}`:

```text
a2b9a5b3f0e1bff671c76db8ed520b7b31ce0b3f906b743bf09f9343ad6c3ac7
```

## Zero-Downtime Key Rotation

When Oneverse rotates your API credentials, an **overlap window** (default 24 hours, configurable up to 7 days) keeps **both** the old `(api_key, api_secret)` pair and the new `(api_key, api_secret)` pair valid simultaneously:

1. Deploy the new `X-API-Key` and `api_secret` to your servers.
2. Verify requests succeed with the new credentials.
3. The old key expires automatically at `previous_key_expires_at` (or immediately if rotated with `overlap_seconds = 0` during an incident).

## Idempotency (`Idempotency-Key`)

Every `POST` endpoint (`/sessions` and `/sessions/{session_id}/expire`) **requires** an `Idempotency-Key` header.

- **Retention:** Cached per merchant for **24 hours**.
- **Safe retries:** Retrying the exact same `METHOD` + `PATH` + `RAW_BODY` with the same `Idempotency-Key` returns the original response with `Idempotency-Replayed: true`.
- **Conflict protection:** Reusing an `Idempotency-Key` with a different request body or path returns `409 Conflict` (`code: idempotency_key_conflict`).
- **Concurrent requests:** If two identical requests arrive simultaneously while the first is still executing, the second receives `409 Conflict` (`code: idempotency_key_in_use`, `Retry-After: 1`) — safe to retry after 1 second.
- **Transient failures (`401`, `403`, `429`, `5xx`)** are never cached.
