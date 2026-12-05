<!-- Made by tools/gen_api_reference.py from docs/api/openapi.json. Do not edit by hand. -->

# Readers

Readers by site-wide number, their names, reader ports and the light and sounder.

Every request needs `Authorization: Bearer <token>` unless the operation says it does not (see the [developer guide](../README.md)). The host, port and token in the examples are placeholders. A refused request answers `{"error": "..."}`; see [errors](../errors.md).

| Operation | Needs | What it does |
|---|---|---|
| [`GET /readers`](#get-readers) | viewer | List readers |
| [`PUT /readers/{number}`](#put-readersnumber) | admin | Name a reader |
| [`GET /devices/{id}/reader`](#get-devicesidreader) | viewer | Read a board's reader port |
| [`PUT /devices/{id}/reader`](#put-devicesidreader) | admin | Change a board's reader port |
| [`PUT /devices/{id}/reader/feedback`](#put-devicesidreaderfeedback) | admin | Set the reader's light and sounder |
| [`POST /devices/{id}/reader/key`](#post-devicesidreaderkey) | admin | Make and install a new OSDP key |

## `GET /readers`

**List readers**

Every reader by its site-wide number.

Role needed: **viewer**.

Application key: **yes**, with the role; a key limited to areas needs `doors`.

```bash
curl "https://acu.example.com:7580/api/v1/readers" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
[
  {
    "reader_number": 1,
    "name": "Lobby in",
    "given_name": "string",
    "device_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000002",
    "board": "Front board",
    "board_removed": true,
    "reader_cid": 0,
    "online": true,
    "used_by": "string"
  }
]
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `[].reader_number` | integer (int32) | yes | Site-wide number, given once and never reused. |
| `[].name` | string | yes | The given name, else 'Reader N'. |
| `[].given_name` | string | no | Absent until an admin names the reader. |
| `[].device_id` | string (uuid) | yes |  |
| `[].board` | string | no |  |
| `[].board_removed` | boolean | yes |  |
| `[].reader_cid` | integer (int32) | yes | The board's own component number. |
| `[].online` | boolean | yes |  |
| `[].used_by` | string | no | Human text: door "X" or elevator "X". Do not parse. |

Errors: `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /readers/{number}`

**Name a reader**

The number stays the way to refer to the reader.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `number` | path | integer (int32) | yes | The reader's site-wide number. |

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `name` | string or null | yes | null or an empty string takes the name away. |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/readers/1" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Lobby in"}'
```

Answer `200`:

```json
{
  "reader_number": 1,
  "name": "Lobby in",
  "given_name": "string"
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `reader_number` | integer (int32) | yes |  |
| `name` | string | yes |  |
| `given_name` | string | no |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `404` not found; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `GET /devices/{id}/reader`

**Read a board's reader port**

Role needed: **viewer**.

Application key: **yes**, with the role; a key limited to areas needs `doors`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | string (uuid) | yes | The identifier. |

```bash
curl "https://acu.example.com:7580/api/v1/devices/3f2c9a6e-7b1d-4c58-9e0a-000000000002/reader" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
{
  "device_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000002",
  "interface": "osdp",
  "osdp_address": 0,
  "osdp_baud": 9600,
  "osdp_secure": true,
  "has_key": true,
  "key_install_pending": true,
  "confirmed_by_device": true,
  "state": "online",
  "state_utc": "2026-11-27T14:03:22Z",
  "feedback": {
    "example": {
      "led": {
        "pattern": "none",
        "color": "green",
        "on_ms": 200,
        "off_ms": 200,
        "count": 3
      },
      "buzzer": {
        "pattern": "none",
        "color": "green",
        "on_ms": 200,
        "off_ms": 200,
        "count": 3
      }
    }
  },
  "feedback_is_default": true,
  "standing_state": "string"
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `device_id` | string (uuid) | yes |  |
| `interface` | string | yes | wiegand or osdp |
| `osdp_address` | integer (int32) | yes |  |
| `osdp_baud` | integer (int32) | yes |  |
| `osdp_secure` | boolean | yes |  |
| `has_key` | boolean | yes |  |
| `key_install_pending` | boolean | yes |  |
| `confirmed_by_device` | boolean | yes |  |
| `state` | string | no |  |
| `state_utc` | string (date-time) | no |  |
| `feedback` | object (a map) | yes | By state: idle, granted, refused, held, lockdown, offline. |
| `feedback_is_default` | boolean | yes |  |
| `standing_state` | string | no |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `404` not found; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /devices/{id}/reader`

**Change a board's reader port**

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | string (uuid) | yes | The identifier. |

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `interface` | `wiegand` \| `osdp` | no |  |
| `osdp_address` | integer (int32) | no |  |
| `osdp_baud` | integer (int32) | no |  |
| `osdp_secure` | boolean | no |  |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/devices/3f2c9a6e-7b1d-4c58-9e0a-000000000002/reader" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"interface": "wiegand", "osdp_address": 0, "osdp_baud": 9600, "osdp_secure": true}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `404` not found; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /devices/{id}/reader/feedback`

**Set the reader's light and sounder**

Per state: idle, granted, refused, held, lockdown, offline.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | string (uuid) | yes | The identifier. |

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `reset` | boolean | no | Put every state back to its default. |
| `states` | object (a map) | no | By state: idle, granted, refused, held, lockdown, offline. Give states, or reset: true. |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/devices/3f2c9a6e-7b1d-4c58-9e0a-000000000002/reader/feedback" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"reset": true, "states": {"example": {"led": {"pattern": "none", "color": "green", "on_ms": 200, "off_ms": 200, "count": 3}, "buzzer": {"pattern": "none", "color": "green", "on_ms": 200, "off_ms": 200, "count": 3}}}}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `404` not found; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /devices/{id}/reader/key`

**Make and install a new OSDP key**

The key is made on the ACU and never shown.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | string (uuid) | yes | The identifier. |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/devices/3f2c9a6e-7b1d-4c58-9e0a-000000000002/reader/key" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `202`:

```json
{
  "device_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000002",
  "result": "granted"
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `device_id` | string (uuid) | yes |  |
| `result` | string | yes |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `404` not found; `409` cannot be done now; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---
