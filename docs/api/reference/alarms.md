<!-- Made by tools/gen_api_reference.py from docs/api/openapi.json. Do not edit by hand. -->

# Alarms

Alarms, who is e-mailed about them, and the mail server.

Every request needs `Authorization: Bearer <token>` unless the operation says it does not (see the [developer guide](../README.md)). The host, port and token in the examples are placeholders. A refused request answers `{"error": "..."}`; see [errors](../errors.md).

| Operation | Needs | What it does |
|---|---|---|
| [`GET /alarms`](#get-alarms) | viewer | List alarms |
| [`POST /alarms/{id}/acknowledge`](#post-alarmsidacknowledge) | operator | Acknowledge an alarm |
| [`GET /alarm-recipients`](#get-alarm-recipients) | viewer | List alarm e-mail recipients |
| [`POST /alarm-recipients`](#post-alarm-recipients) | admin | Add an alarm e-mail recipient |
| [`DELETE /alarm-recipients/{id}`](#delete-alarm-recipientsid) | admin | Remove a recipient |
| [`GET /settings/mail`](#get-settingsmail) | admin | Read the mail server settings |
| [`PUT /settings/mail`](#put-settingsmail) | admin | Set the mail server |
| [`POST /settings/mail/test`](#post-settingsmailtest) | admin | Send a test e-mail |

## `GET /alarms`

**List alarms**

Open alarms; with `all=true` the latest of every state.

Role needed: **viewer**.

Application key: **yes**, with the role; a key limited to areas needs `events`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `all` | query | boolean | no | Include acknowledged and restored alarms. |

```bash
curl "https://acu.example.com:7580/api/v1/alarms" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
[
  {
    "alarm_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000005",
    "kind": "door_forced",
    "source": "door:3f2c9a6e-7b1d-4c58-9e0a-000000000001",
    "door_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000001",
    "device_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000002",
    "reader_number": 1,
    "reader_name": "string",
    "raised": "2026-11-27T14:03:22Z",
    "restored": "2026-11-27T14:03:22Z",
    "acknowledged": "2026-11-27T14:03:22Z",
    "acknowledged_by": "ada",
    "note": "Checked the door",
    "open": true,
    "detail": {}
  }
]
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `[].alarm_id` | string (uuid) | yes |  |
| `[].kind` | string | yes |  |
| `[].source` | string | yes |  |
| `[].door_id` | string (uuid) | no |  |
| `[].device_id` | string (uuid) | no |  |
| `[].reader_number` | integer (int32) | no |  |
| `[].reader_name` | string | no |  |
| `[].raised` | string (date-time) | yes |  |
| `[].restored` | string (date-time) | no |  |
| `[].acknowledged` | string (date-time) | no |  |
| `[].acknowledged_by` | string | no |  |
| `[].note` | string | no |  |
| `[].open` | boolean | yes |  |
| `[].detail` | object | yes | Facts about the alarm; the keys depend on kind and may grow. |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /alarms/{id}/acknowledge`

**Acknowledge an alarm**

Under the signed-in operator's own name. `clear: true` says the operator takes the condition to be over.

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `events`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | string (uuid) | yes | The identifier. |

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `by` | string | no | Only taken from the local token; a signed-in operator always acknowledges under their own name. |
| `note` | string | no |  |
| `clear` | boolean | no | The operator says the condition is over. |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/alarms/3f2c9a6e-7b1d-4c58-9e0a-000000000005/acknowledge" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"by": "ada", "note": "Checked the door", "clear": true}'
```

Answer `200`:

```json
{
  "alarm_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000005",
  "kind": "door_forced",
  "source": "door:3f2c9a6e-7b1d-4c58-9e0a-000000000001",
  "door_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000001",
  "device_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000002",
  "reader_number": 1,
  "reader_name": "string",
  "raised": "2026-11-27T14:03:22Z",
  "restored": "2026-11-27T14:03:22Z",
  "acknowledged": "2026-11-27T14:03:22Z",
  "acknowledged_by": "ada",
  "note": "Checked the door",
  "open": true,
  "detail": {}
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `alarm_id` | string (uuid) | yes |  |
| `kind` | string | yes |  |
| `source` | string | yes |  |
| `door_id` | string (uuid) | no |  |
| `device_id` | string (uuid) | no |  |
| `reader_number` | integer (int32) | no |  |
| `reader_name` | string | no |  |
| `raised` | string (date-time) | yes |  |
| `restored` | string (date-time) | no |  |
| `acknowledged` | string (date-time) | no |  |
| `acknowledged_by` | string | no |  |
| `note` | string | no |  |
| `open` | boolean | yes |  |
| `detail` | object | yes | Facts about the alarm; the keys depend on kind and may grow. |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `404` not found; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `GET /alarm-recipients`

**List alarm e-mail recipients**

Role needed: **viewer**.

Application key: **yes**, a key with no area limit only.

```bash
curl "https://acu.example.com:7580/api/v1/alarm-recipients" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
[
  {
    "recipient_id": 1,
    "email": "ada@example.com",
    "kinds": [
      "door_forced"
    ]
  }
]
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `[].recipient_id` | integer (int64) | yes |  |
| `[].email` | string | yes |  |
| `[].kinds` | array of string | no | Alarm kinds this recipient gets; absent or empty means all. |

Errors: `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /alarm-recipients`

**Add an alarm e-mail recipient**

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `email` | string | yes |  |
| `kinds` | array of string | no |  |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/alarm-recipients" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"email": "ada@example.com", "kinds": ["['door_forced', 'door_held']"]}'
```

Answer `201`:

```json
{
  "recipient_id": 1
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `recipient_id` | integer (int64) | yes |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `DELETE /alarm-recipients/{id}`

**Remove a recipient**

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

```bash
curl -X DELETE "https://acu.example.com:7580/api/v1/alarm-recipients/1" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `GET /settings/mail`

**Read the mail server settings**

404 when no mail server is set up.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

```bash
curl "https://acu.example.com:7580/api/v1/settings/mail" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
{
  "host": "192.0.2.20",
  "port": 7500,
  "tls": true,
  "user": "alarms",
  "has_password": true,
  "from": "Alarms <alarms@example.com>",
  "sent": 12,
  "failed": 0,
  "dropped": 0
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `host` | string | yes |  |
| `port` | integer (int32) | yes |  |
| `tls` | boolean | yes |  |
| `user` | string | no |  |
| `has_password` | boolean | yes | The password itself is never shown. |
| `from` | string | yes |  |
| `sent` | integer (int64) | yes |  |
| `failed` | integer (int64) | yes |  |
| `dropped` | integer (int64) | yes |  |

Errors: `401` not signed in; `403` role too low; `404` not found; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /settings/mail`

**Set the mail server**

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `host` | string | yes |  |
| `port` | integer (int32) | yes |  |
| `tls` | boolean | no | Default true. |
| `user` | string | no |  |
| `password` | string | no |  |
| `from` | string | yes |  |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/settings/mail" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"host": "192.0.2.20", "port": 7500, "tls": true, "user": "alarms", "password": "a-long-passphrase-1", "from": "Alarms <alarms@example.com>"}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /settings/mail/test`

**Send a test e-mail**

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `to` | string | yes |  |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/settings/mail/test" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"to": "guard@example.com"}'
```

Answer `200`:

```json
{
  "sent_to": "guard@example.com"
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `sent_to` | string | yes |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---
