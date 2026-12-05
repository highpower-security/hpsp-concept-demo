<!-- Made by tools/gen_api_reference.py from docs/api/openapi.json. Do not edit by hand. -->

# Reports

Reports as rows or as CSV, Excel, Word and PDF files.

Every request needs `Authorization: Bearer <token>` unless the operation says it does not (see the [developer guide](../README.md)). The host, port and token in the examples are placeholders. A refused request answers `{"error": "..."}`; see [errors](../errors.md).

| Operation | Needs | What it does |
|---|---|---|
| [`GET /reports/activity`](#get-reportsactivity) | viewer | Activity report |
| [`GET /reports/people`](#get-reportspeople) | viewer | People report |
| [`GET /reports/door-access`](#get-reportsdoor-access) | viewer | Door access report |
| [`GET /reports/expiring`](#get-reportsexpiring) | viewer | Expiring report |

## `GET /reports/activity`

**Activity report**

One line an event, oldest first, in the site's time.

With `format` the answer is a file instead (Content-Type text/csv; or the Office / PDF type).

Role needed: **viewer**.

Application key: **yes**, with the role; a key limited to areas needs `events`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `from` | query | string (date-time) | no | From this moment (inclusive). |
| `to` | query | string (date-time) | no | Until this moment (exclusive). |
| `person_id` | query | integer (int64) | no | Only this person. |
| `door_id` | query | string (uuid) | no | Only this door. |
| `kind` | query | string | no | Only this kind of event. |
| `result` | query | string | no | Only this result. |
| `limit` | query | integer (int32) | no | At most this many lines, 1 to 100000. Default 5000. |
| `format` | query | `csv` \| `xlsx` \| `docx` \| `pdf` | no | Leave out for rows as JSON; or csv, xlsx, docx or pdf for a file. |

```bash
curl "https://acu.example.com:7580/api/v1/reports/activity" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
{
  "name": "Activity",
  "columns": [
    "Time",
    "Kind",
    "Result",
    "Reason",
    "Who",
    "Where",
    "Card"
  ],
  "rows": [
    [
      "2026-11-27 14:03:22",
      "access",
      "granted",
      "",
      "Ada Example",
      "Front door",
      "142-4242"
    ]
  ]
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `name` | string | yes |  |
| `columns` | array of string | yes |  |
| `rows` | array of array of string | yes |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `GET /reports/people`

**People report**

Every person with their cards and levels.

With `format` the answer is a file instead (Content-Type text/csv; or the Office / PDF type).

Role needed: **viewer**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `format` | query | `csv` \| `xlsx` \| `docx` \| `pdf` | no | Leave out for rows as JSON; or csv, xlsx, docx or pdf for a file. |

```bash
curl "https://acu.example.com:7580/api/v1/reports/people" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
{
  "name": "Activity",
  "columns": [
    "Time",
    "Kind",
    "Result",
    "Reason",
    "Who",
    "Where",
    "Card"
  ],
  "rows": [
    [
      "2026-11-27 14:03:22",
      "access",
      "granted",
      "",
      "Ada Example",
      "Front door",
      "142-4242"
    ]
  ]
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `name` | string | yes |  |
| `columns` | array of string | yes |  |
| `rows` | array of array of string | yes |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `GET /reports/door-access`

**Door access report**

Who may open one door.

With `format` the answer is a file instead (Content-Type text/csv; or the Office / PDF type).

Role needed: **viewer**.

Application key: **yes**, with the role; a key limited to areas needs `events`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `door_id` | query | string (uuid) | yes | The door. |
| `format` | query | `csv` \| `xlsx` \| `docx` \| `pdf` | no | Leave out for rows as JSON; or csv, xlsx, docx or pdf for a file. |

```bash
curl "https://acu.example.com:7580/api/v1/reports/door-access?door_id=3f2c9a6e-7b1d-4c58-9e0a-000000000001" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
{
  "name": "Activity",
  "columns": [
    "Time",
    "Kind",
    "Result",
    "Reason",
    "Who",
    "Where",
    "Card"
  ],
  "rows": [
    [
      "2026-11-27 14:03:22",
      "access",
      "granted",
      "",
      "Ada Example",
      "Front door",
      "142-4242"
    ]
  ]
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `name` | string | yes |  |
| `columns` | array of string | yes |  |
| `rows` | array of array of string | yes |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `GET /reports/expiring`

**Expiring report**

People and cards that expire soon.

With `format` the answer is a file instead (Content-Type text/csv; or the Office / PDF type).

Role needed: **viewer**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `days` | query | integer (int32) | no | Within this many days, 0 to 3650. Default 30. |
| `format` | query | `csv` \| `xlsx` \| `docx` \| `pdf` | no | Leave out for rows as JSON; or csv, xlsx, docx or pdf for a file. |

```bash
curl "https://acu.example.com:7580/api/v1/reports/expiring" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
{
  "name": "Activity",
  "columns": [
    "Time",
    "Kind",
    "Result",
    "Reason",
    "Who",
    "Where",
    "Card"
  ],
  "rows": [
    [
      "2026-11-27 14:03:22",
      "access",
      "granted",
      "",
      "Ada Example",
      "Front door",
      "142-4242"
    ]
  ]
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `name` | string | yes |  |
| `columns` | array of string | yes |  |
| `rows` | array of array of string | yes |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---
