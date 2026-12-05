<!-- Made by tools/gen_api_reference.py from docs/api/openapi.json. Do not edit by hand. -->

# Events

The event log and the live event stream.

Every request needs `Authorization: Bearer <token>` unless the operation says it does not (see the [developer guide](../README.md)). The host, port and token in the examples are placeholders. A refused request answers `{"error": "..."}`; see [errors](../errors.md).

| Operation | Needs | What it does |
|---|---|---|
| [`GET /events`](#get-events) | viewer | Recent events |
| [`GET /events/stream`](#get-eventsstream) | viewer | Live event stream (WebSocket) |

## `GET /events`

**Recent events**

Newest first. There is no paging: ask for `limit` events (up to 10000), and compare `event_id`s with what you hold.

Role needed: **viewer**.

Application key: **yes**, with the role; a key limited to areas needs `events`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `limit` | query | integer (int32) | no | How many, 1 to 10000. Default 100. |
| `kind` | query | string | no | Only this kind of event. |

```bash
curl "https://acu.example.com:7580/api/v1/events" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
[
  {
    "event_id": 4711,
    "utc": "2026-11-27T14:03:22Z",
    "kind": "access",
    "door_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000001",
    "device_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000002",
    "result": "granted",
    "reason": "",
    "person_id": 12,
    "credential_id": 31,
    "detail": {},
    "reader_number": 1,
    "reader_name": "string"
  }
]
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `[].event_id` | integer (int64) | yes |  |
| `[].utc` | string (date-time) | yes |  |
| `[].kind` | string | yes |  |
| `[].door_id` | string (uuid) | no |  |
| `[].device_id` | string (uuid) | no |  |
| `[].result` | string | no |  |
| `[].reason` | string | no |  |
| `[].person_id` | integer (int64) | no |  |
| `[].credential_id` | integer (int64) | no |  |
| `[].detail` | object | yes | The keys depend on kind and may grow. |
| `[].reader_number` | integer (int32) | no |  |
| `[].reader_name` | string | no |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `GET /events/stream`

**Live event stream (WebSocket)**

Open it as a WebSocket. Each message is one JSON event (see StreamEvent). Nothing the client sends is used. Give the token as an `Authorization: Bearer` header, or, from a browser, as the WebSocket sub-protocol `hpsp-token.<token>`. 400 if the request is not a WebSocket; 429 or 503 (with `Retry-After`) when too many streams are open. See the developer guide for events and reconnecting. The stream is closed by the ACU when its credential stops being valid: an application key disabled, revoked or expired; an operator disabled, removed, given another role or a new password.

Role needed: **viewer**.

Application key: **yes**, with the role; a key limited to areas needs `events`.

```bash
# A WebSocket: use a WebSocket client, for example (websocat is one):
websocat -H "Authorization: Bearer $TOKEN" wss://acu.example.com:7580/api/v1/events/stream
```

Answer `101`:

(no body)

Errors: `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

Each message is one JSON event:

```json
{
  "utc": "2026-11-27T14:03:22Z",
  "kind": "access",
  "door_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000001",
  "device_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000002",
  "reader_number": 1,
  "reader_name": "string",
  "result": "granted",
  "reason": "",
  "detail": {}
}
```

---
