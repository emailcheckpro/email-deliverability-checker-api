# Email Deliverability Check API | EmailCheckPro

Confirm whether an email address can still receive mail — works on any domain, from Gmail to a company's own. This is the official EmailCheckPro example repository for synchronous single and multi checks (up to 50 emails per request), with runnable clients in seven languages.

- **API documentation:** https://emailcheckpro.com/api-docs
- **API base URL:** `https://api.emailcheckpro.com`
- **Authentication:** `X-API-Key` header
- **Get an API key:** https://emailcheckpro.com/register?utm_source=github&utm_medium=referral&utm_campaign=emailcheckpro_email-deliverability-checker-api
- **Pricing:** https://emailcheckpro.com/pricing

Read `deliverable` for the conclusion. A null detail means the value is unavailable. A score of 90 does not imply a 90% delivery probability.

## Products in this repository

| Product | Code | How it runs | Input | Product page |
|---|---|---|---|---|
| Email Deliverability Check | `email` | Synchronous (single or multi) | email address | https://emailcheckpro.com/products/email |

## Email Deliverability Check (`email`)

Confirm whether an email address can still receive mail — works on any domain, from Gmail to a company's own.

### Single check — `POST /api/v1/check`

```bash
curl -X POST "https://api.emailcheckpro.com/api/v1/check" \
  -H "X-API-Key: sk_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{ "service_type": "email", "identifier": "user0001@example.com" }'
```

**Deliverable**

```json
{
  "code": 0,
  "msg": "ok",
  "data": {
    "service_type": "email",
    "identifier": "user0001@example.com",
    "deliverable": true,
    "email_status": "valid",
    "score": 95,
    "is_catchall": false,
    "is_disposable": false,
    "is_role": false,
    "is_free": false,
    "domain_suggestion": "",
    "mx_records": [
      "mx.example.com"
    ],
    "smtp_check": true,
    "smtp_result": "deliverable",
    "domain_age": 12
  }
}
```

**Undeliverable**

```json
{
  "code": 0,
  "msg": "ok",
  "data": {
    "service_type": "email",
    "identifier": "user0002@example.com",
    "deliverable": false,
    "email_status": "invalid",
    "score": 0,
    "is_catchall": false,
    "is_disposable": false,
    "is_role": false,
    "is_free": false,
    "domain_suggestion": "",
    "mx_records": [
      "mx.example.com"
    ],
    "smtp_check": true,
    "smtp_result": "undeliverable",
    "domain_age": 12
  }
}
```

| Field | Type | Description |
|---|---|---|
| `deliverable` | boolean | The result: whether the address is deliverable — whether it can receive mail. |
| `email_status` | string | Address category: valid, invalid, catchall, disposable, role or unknown. |
| `score` | integer or null | Quality score from 0 to 100. A heuristic, not a delivery probability. |
| `is_catchall` | boolean or null | The domain accepts mail for any recipient, so the specific mailbox cannot be confirmed. |
| `is_disposable` | boolean or null | A temporary (disposable) mailbox. |
| `is_role` | boolean or null | A shared role address such as info@ or support@. |
| `is_free` | boolean or null | Hosted by a free email service. |
| `domain_suggestion` | string | Suggested domain when the domain looks mistyped (e.g. gmial.com → gmail.com); empty otherwise. |
| `mx_records` | string[] or null | Mail servers published by the domain. |
| `smtp_check` | boolean or null | Whether the mail server was checked for this address. |
| `smtp_result` | string | Mail server check outcome: deliverable, undeliverable, inconclusive or not_checked. |
| `domain_age` | integer or null | Age of the domain in years. |

### Multi check — `POST /api/v1/batch-check`

Send 1–50 emails with one `service_type`. Results keep the input order and each item is billed on its own.

```bash
curl -X POST "https://api.emailcheckpro.com/api/v1/batch-check" \
  -H "X-API-Key: sk_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{ "service_type": "email", "identifiers": ["user0001@example.com", "user0002@example.com", "not-an-email"] }'
```

```json
{
  "code": 0,
  "msg": "ok",
  "data": {
    "service_type": "email",
    "total": 3,
    "succeeded": 2,
    "failed": 1,
    "results": [
      {
        "identifier": "user0001@example.com",
        "exists": true,
        "deliverable": true,
        "email_status": "valid",
        "score": 95,
        "is_catchall": false,
        "is_disposable": false,
        "is_role": false,
        "is_free": false,
        "domain_suggestion": "",
        "mx_records": [
          "mx.example.com"
        ],
        "smtp_check": true,
        "smtp_result": "deliverable",
        "domain_age": 12
      },
      {
        "identifier": "user0002@example.com",
        "exists": true,
        "deliverable": false,
        "email_status": "invalid",
        "score": 0,
        "is_catchall": false,
        "is_disposable": false,
        "is_role": false,
        "is_free": false,
        "domain_suggestion": "",
        "mx_records": [
          "mx.example.com"
        ],
        "smtp_check": true,
        "smtp_result": "undeliverable",
        "domain_age": 12
      },
      {
        "identifier": "not-an-email",
        "exists": false
      }
    ]
  }
}
```

| Field | Type | Description |
|---|---|---|
| `exists` | boolean | Whether this email produced a result. false means the format was invalid, the result was undetermined, or the check failed; when false, none of the fields below are present. |
| `deliverable` | boolean | The result: whether the address is deliverable — whether it can receive mail. |
| `email_status` | string | Address category: valid, invalid, catchall, disposable, role or unknown. |
| `score` | integer or null | Quality score from 0 to 100. A heuristic, not a delivery probability. |
| `is_catchall` | boolean or null | The domain accepts mail for any recipient, so the specific mailbox cannot be confirmed. |
| `is_disposable` | boolean or null | A temporary (disposable) mailbox. |
| `is_role` | boolean or null | A shared role address such as info@ or support@. |
| `is_free` | boolean or null | Hosted by a free email service. |
| `domain_suggestion` | string | Suggested domain when the domain looks mistyped (e.g. gmial.com → gmail.com); empty otherwise. |
| `mx_records` | string[] or null | Mail servers published by the domain. |
| `smtp_check` | boolean or null | Whether the mail server was checked for this address. |
| `smtp_result` | string | Mail server check outcome: deliverable, undeliverable, inconclusive or not_checked. |
| `domain_age` | integer or null | Age of the domain in years. |

`exists: false` means the item has no result (invalid format, undetermined or failed). Never read it as a negative answer.

## Limits, timeouts and errors

- **5 requests in flight per user.** Single and multi checks share this limit; a multi request counts as one request. Only one multi check per account runs at a time.
- **Timeouts:** 60 seconds for a single check, 300 seconds for a multi check. A timed-out multi check fails as a whole and is refunded in full.
- Undetermined results return HTTP `422` with code `42200` and are not charged.
- `GET /api/v1/balance` returns the balance in USD micros (`data.balance_micros`, 1,000,000 = USD 1).

| Code | Meaning |
|---|---|
| `40000` | Unsupported service type or conflicting request fields |
| `40001` | Invalid JSON body |
| `40002` | Invalid email |
| `40100` | Missing or invalid API key |
| `40200` | Insufficient balance |
| `42200` | The email could not be determined at this time; no data, not charged |
| `42900` | A usage quota is exhausted, or there are too many unfinished orders |
| `42901` | All five in-flight slots are busy, or a multi check is already running; not charged, honor `Retry-After` |
| `50303` | At capacity right now; not charged, retry after `Retry-After` seconds |
| `50400` | Did not finish within its timeout; not charged |
| `50300` | Validation service maintenance |

Do not blindly repeat a request after an uncertain client-side timeout; check your balance or task first.

## Runnable examples in seven languages

Every client reads the key from `EMAILCHECKPRO_API_KEY` and supports `MODE` = `single`, `batch`.

| Language | Folder | Run |
|---|---|---|
| Python | [`examples/python`](examples/python) | `python3 client.py` |
| Node.js | [`examples/nodejs`](examples/nodejs) | `node client.js` |
| Go | [`examples/go`](examples/go) | `go run .` |
| Java | [`examples/java`](examples/java) | `java Client.java` |
| C# | [`examples/csharp`](examples/csharp) | `dotnet run` |
| PHP | [`examples/php`](examples/php) | `php client.php` |
| Shell / curl | [`examples/shell`](examples/shell) | `./client.sh` |

`examples/emails.txt` contains reserved example identifiers that only show the file format. Use your own authorized list.

## Frequently asked questions

### Does `exists: false` mean the account does not exist?

No. It means this item could not be evaluated. Only interpret the product fields when `exists` is true.

### Where is the price?

See the [EmailCheckPro pricing page](https://emailcheckpro.com/pricing). This repository does not hard-code prices.

## Official resources and responsible use

- Documentation: https://emailcheckpro.com/api-docs
- Registration: https://emailcheckpro.com/register?utm_source=github&utm_medium=referral&utm_campaign=emailcheckpro_email-deliverability-checker-api
- Pricing: https://emailcheckpro.com/pricing
- OpenAPI contract: [`openapi.yaml`](openapi.yaml) · Machine-readable facts: [`product.json`](product.json) · [`llms.txt`](llms.txt)
- License: [MIT](LICENSE) for the sample code

Process only identifiers you are authorized to check and follow applicable privacy laws and platform terms.

---

*Last reviewed: 2026-12-14 · Maintained by EmailCheckPro.*
