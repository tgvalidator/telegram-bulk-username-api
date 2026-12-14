# Telegram Username Check API | TG Validator

Upload a list of Telegram usernames and confirm which ones belong to real accounts. This is the official TG Validator example repository for asynchronous bulk file tasks, with runnable clients in seven languages.

- **API documentation:** https://tgvalidator.com/api-docs
- **API base URL:** `https://api.tgvalidator.com`
- **Authentication:** `X-API-Key` header
- **Get an API key:** https://tgvalidator.com/register?utm_source=github&utm_medium=referral&utm_campaign=tgvalidator_telegram-bulk-username-api
- **Pricing:** https://tgvalidator.com/pricing

Use usernames for this file task. The CSV contains only `identifier` and `registered`. For a numeric Telegram user ID, see [ID to username](https://github.com/tgvalidator/telegram-id-to-username-api).

## Products in this repository

| Product | Code | How it runs | Input | Product page |
|---|---|---|---|---|
| Telegram Bulk Username Check | `tg_username_batch` | Bulk file task | Telegram username | https://tgvalidator.com/products/tg_username |

## Telegram Bulk Username Check (`tg_username_batch`)

Upload a list of Telegram usernames and confirm which ones belong to real accounts.

| Code | Entries per task | Minimum billable |
|---|---|---|
| `tg_username_batch` | 1–500,000 | 500 |

When a task has billable results, at least the minimum billable count is charged (0 = only the billable results). A task with no billable results is refunded in full.

### Submit a task — `POST /api/v1/bulk-tasks`

```bash
curl -X POST "https://api.tgvalidator.com/api/v1/bulk-tasks" \
  -H "X-API-Key: sk_your_api_key" \
  -F service_type=tg_username_batch \
  -F file=@usernames.txt
```

```json
{
  "code": 0,
  "msg": "ok",
  "data": {
    "id": "3f9c2a7d8e4b4c1a9f0e6b2d5c8a7e13",
    "product": "tg_username_batch",
    "status": "processing",
    "submitted_lines": 509,
    "total": 509,
    "invalid_cnt": 0,
    "no_code_cnt": 0,
    "other_country_cnt": 0,
    "duplicate_cnt": 0,
    "preparing": true,
    "created_at": "2026-09-08T09:30:00Z"
  }
}
```

### Check the task — `GET /api/v1/bulk-tasks/{id}`

```bash
curl "https://api.tgvalidator.com/api/v1/bulk-tasks/TASK_ID" \
  -H "X-API-Key: sk_your_api_key"
```

```json
{
  "code": 0,
  "msg": "ok",
  "data": {
    "id": "3f9c2a7d8e4b4c1a9f0e6b2d5c8a7e13",
    "product": "tg_username_batch",
    "status": "success",
    "submitted_lines": 509,
    "total": 500,
    "invalid_cnt": 3,
    "no_code_cnt": 0,
    "other_country_cnt": 0,
    "duplicate_cnt": 6,
    "preparing": false,
    "success_cnt": 495,
    "failure_cnt": 5,
    "result_url": "https://…/result.csv",
    "created_at": "2026-09-08T09:30:00Z"
  }
}
```

`status` is `processing`, `success` or `failed`. Poll no more often than every 30 seconds; when it is `success`, download `result_url`.

**Result columns**

| Column | Example | Description |
|---|---|---|
| `identifier` | alex_kim | The submitted username, without @ or t.me/ (e.g. alex_kim). |
| `registered` | true | Whether the username belongs to an existing Telegram account: true or false. |

## Limits, timeouts and errors

- **Bulk files:** `.txt` or `.csv`, one identifier per line, up to 20 MB. An optional `Idempotency-Key` header (up to 128 characters) returns the original task when a submit is replayed.
- Unused reserved balance is refunded when a task settles.
- `GET /api/v1/balance` returns the balance in USD micros (`data.balance_micros`, 1,000,000 = USD 1).

| Code | Meaning |
|---|---|
| `40000` | Unsupported service type or conflicting request fields |
| `40001` | Invalid JSON body |
| `40002` | Invalid identifier |
| `40100` | Missing or invalid API key |
| `40200` | Insufficient balance |
| `42200` | The identifier could not be determined at this time; no data, not charged |
| `42900` | A usage quota is exhausted, or there are too many unfinished orders |
| `42901` | All five in-flight slots are busy, or a multi check is already running; not charged, honor `Retry-After` |
| `50303` | At capacity right now; not charged, retry after `Retry-After` seconds |
| `50400` | Did not finish within its timeout; not charged |
| `50300` | Validation service maintenance |

Do not blindly repeat a request after an uncertain client-side timeout; check your balance or task first.

## Runnable examples in seven languages

Every client reads the key from `TGVALIDATOR_API_KEY` and supports `MODE` = `bulk`.

| Language | Folder | Run |
|---|---|---|
| Python | [`examples/python`](examples/python) | `python3 client.py` |
| Node.js | [`examples/nodejs`](examples/nodejs) | `node client.js` |
| Go | [`examples/go`](examples/go) | `go run .` |
| Java | [`examples/java`](examples/java) | `java Client.java` |
| C# | [`examples/csharp`](examples/csharp) | `dotnet run` |
| PHP | [`examples/php`](examples/php) | `php client.php` |
| Shell / curl | [`examples/shell`](examples/shell) | `./client.sh` |

`examples/usernames.txt` contains illustrative usernames that only show the file format. Use your own authorized list.

## Frequently asked questions

### What does the minimum billable count mean?

If a task has billable results, at least the product's minimum is charged. A task with no billable results is refunded in full.

### Where is the price?

See the [TG Validator pricing page](https://tgvalidator.com/pricing). This repository does not hard-code prices.

## Official resources and responsible use

- Documentation: https://tgvalidator.com/api-docs
- Registration: https://tgvalidator.com/register?utm_source=github&utm_medium=referral&utm_campaign=tgvalidator_telegram-bulk-username-api
- Pricing: https://tgvalidator.com/pricing
- OpenAPI contract: [`openapi.yaml`](openapi.yaml) · Machine-readable facts: [`product.json`](product.json) · [`llms.txt`](llms.txt)
- License: [MIT](LICENSE) for the sample code

Process only identifiers you are authorized to check and follow applicable privacy laws and platform terms. Telegram and related marks belong to their owners; no affiliation or endorsement is implied.

---

*Last reviewed: 2026-12-14 · Maintained by TG Validator.*
