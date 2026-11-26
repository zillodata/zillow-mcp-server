---
name: verify-zillow-webhook
description: Check the x-zd-signature HMAC-SHA256 header on a ZilloData job webhook before trusting the payload, with examples in Node.js, Python, and Go.
version: 1.1.0
---

# Verify a ZilloData webhook

ZilloData sends a webhook when an async job (a batch lookup, a large search, or a building extraction) reaches a final state. Each delivery is signed. Use this skill to confirm a request really came from ZilloData and wasn't altered or replayed.

## Use it when

- you created a subscription with `POST /v1/webhooks` and stored the `secret` it returned;
- your endpoint receives a POST with an `x-zd-signature` header.

## What ZilloData sends

```http
POST /hooks/zillodata HTTP/1.1
content-type: application/json
x-zd-event: job.succeeded
x-zd-signature: t=1764072000,v1=3b9f0c...e71a
user-agent: zillodata/1.0

{"event":"job.succeeded","delivered_at":"2026-11-25T14:00:00.000Z","data":{"job":{"id":"6f1d2c4a-...","type":"batch_detail","status":"succeeded","result_count":48,"created_at":"...","started_at":"...","completed_at":"..."}}}
```

- `t` is the Unix time the delivery was signed.
- `v1` is the hex HMAC-SHA256 of the string `t + "." + raw request body`, keyed with your webhook secret (it starts with `whsec_`).

## Steps

1. Read the raw request body as bytes before any JSON parsing.
2. Split `x-zd-signature` on commas and take the `t` and `v1` values.
3. Reject the request if `t` is more than 300 seconds away from your current time.
4. Compute HMAC-SHA256 over `t + "." + body` with your secret and hex-encode it.
5. Compare your value to `v1` with a constant-time comparison. Reject on mismatch.
6. Only then parse the JSON and act on it.

## Node.js

```js
import { createHmac, timingSafeEqual } from "node:crypto";

export function isValidZdSignature(rawBody, header, secret, toleranceSec = 300) {
  const fields = {};
  for (const part of (header || "").split(",")) {
    const i = part.indexOf("=");
    if (i > 0) fields[part.slice(0, i).trim()] = part.slice(i + 1).trim();
  }
  const ts = Number(fields.t);
  if (!Number.isFinite(ts) || !fields.v1) return false;
  if (Math.abs(Date.now() / 1000 - ts) > toleranceSec) return false;

  const expected = createHmac("sha256", secret)
    .update(`${fields.t}.`)
    .update(rawBody)
    .digest();
  const given = Buffer.from(fields.v1, "hex");
  return given.length === expected.length && timingSafeEqual(given, expected);
}
```

With Express, read the body using `express.raw({ type: "application/json" })` so `req.body` is the original Buffer.

## Python

```python
import hashlib
import hmac
import time

def is_valid_zd_signature(raw_body: bytes, header: str, secret: str, tolerance: int = 300) -> bool:
    fields = {}
    for part in (header or "").split(","):
        key, sep, value = part.partition("=")
        if sep:
            fields[key.strip()] = value.strip()
    ts, given = fields.get("t"), fields.get("v1")
    if not ts or not given or not ts.isdigit():
        return False
    if abs(time.time() - int(ts)) > tolerance:
        return False
    expected = hmac.new(secret.encode(), ts.encode() + b"." + raw_body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, given)
```

## Go

```go
package webhooks

import (
	"crypto/hmac"
	"crypto/sha256"
	"encoding/hex"
	"math"
	"strconv"
	"strings"
	"time"
)

func ValidZdSignature(body []byte, header, secret string) bool {
	fields := map[string]string{}
	for _, part := range strings.Split(header, ",") {
		if k, v, ok := strings.Cut(part, "="); ok {
			fields[strings.TrimSpace(k)] = strings.TrimSpace(v)
		}
	}
	ts, err := strconv.ParseInt(fields["t"], 10, 64)
	if err != nil || math.Abs(float64(time.Now().Unix()-ts)) > 300 {
		return false
	}
	given, err := hex.DecodeString(fields["v1"])
	if err != nil {
		return false
	}
	mac := hmac.New(sha256.New, []byte(secret))
	mac.Write([]byte(fields["t"] + "."))
	mac.Write(body)
	return hmac.Equal(given, mac.Sum(nil))
}
```

## Events

| `x-zd-event` | Meaning | Next step |
|---|---|---|
| `job.succeeded` | The job finished | Read rows from `GET /v1/jobs/{id}/results` |
| `job.failed` | The job stopped with an error | Check `GET /v1/jobs/{id}` for the `error` field |
| `job.timed_out` | The job ran past its time limit | Retry with a smaller request |
| `job.aborted` | The job was stopped before finishing | Start a new job if you still need the data |

## Retries and duplicates

- ZilloData waits up to 8 seconds for your response. Any 2xx status counts as delivered.
- A failed delivery is tried up to three times in total, with a short pause between attempts. Each attempt carries a new `t` and signature.
- There's no separate event ID. Treat the pair of `data.job.id` and `event` as the unique key, and ignore repeats.
- Reply quickly and do slow work afterwards, so a long task doesn't cause a timeout and a retry.
- Every attempt is logged at `GET /v1/webhooks/{id}/deliveries`, with the status code your endpoint returned.

## Rules

- Never verify against re-serialized JSON. Even a change in whitespace breaks the signature.
- Never compare signatures with `==`. Use the constant-time helpers shown above.
- Never log the secret. If it leaks, delete the subscription and create a new one to get a new secret.

## Reference

- Webhooks guide: https://zillodata.com/webhooks-guide/
- Webhooks API: https://zillodata.com/api/webhooks/
- Verification recipe: https://zillodata.com/recipes/verify-webhook/
