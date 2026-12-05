<!-- Made by tools/gen_api_reference.py from docs/api/openapi.json. Do not edit by hand. -->

# Boards and doors

Boards (door controllers), doors, lock-down, inputs, outputs and offline lists.

Every request needs `Authorization: Bearer <token>` unless the operation says it does not (see the [developer guide](../README.md)). The host, port and token in the examples are placeholders. A refused request answers `{"error": "..."}`; see [errors](../errors.md).

| Operation | Needs | What it does |
|---|---|---|
| [`GET /devices`](#get-devices) | viewer | List boards |
| [`POST /devices`](#post-devices) | admin | Pair a board |
| [`DELETE /devices/{id}`](#delete-devicesid) | admin | Remove a board |
| [`GET /doors`](#get-doors) | viewer | List doors |
| [`POST /doors`](#post-doors) | admin | Add a door |
| [`DELETE /doors/{id}`](#delete-doorsid) | admin | Remove a door |
| [`POST /doors/{id}/unlock`](#post-doorsidunlock) | operator | Unlock a door for a short time |
| [`PUT /doors/{id}/mode`](#put-doorsidmode) | operator | Set a door's mode |
| [`PUT /doors/{id}/settings`](#put-doorsidsettings) | admin | Change a door's settings |
| [`PUT /doors/{id}/passback`](#put-doorsidpassback) | admin | Set a door's anti-passback rule |
| [`PUT /lockdown`](#put-lockdown) | operator | Site-wide lock-down on or off |
| [`GET /inputs`](#get-inputs) | viewer | List named inputs |
| [`PUT /devices/{id}/inputs/{cid}`](#put-devicesidinputscid) | admin | Name an input |
| [`DELETE /devices/{id}/inputs/{cid}`](#delete-devicesidinputscid) | admin | Forget an input's name |
| [`POST /devices/{id}/outputs/{cid}`](#post-devicesidoutputscid) | operator | Switch an output |
| [`GET /offline`](#get-offline) | viewer | Offline lists, by door |
| [`POST /offline/rebuild`](#post-offlinerebuild) | operator | Look at every door's offline list again now |

## `GET /devices`

**List boards**

Every paired board, with its readers and (while online) what it reported.

Role needed: **viewer**.

Application key: **yes**, with the role; a key limited to areas needs `doors`.

```bash
curl "https://acu.example.com:7580/api/v1/devices" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
[
  {
    "device_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000002",
    "name": "Front board",
    "serial": "HP-0001",
    "paired_utc": "2026-11-20T09:00:00Z",
    "removed": true,
    "online": true,
    "address": "192.0.2.20:49152",
    "grant_counter": 12,
    "readers": [
      {
        "reader_number": 1,
        "reader_cid": 0,
        "name": "Lobby in",
        "given_name": "string"
      }
    ],
    "components": [
      {
        "cid": 3,
        "kind": "access",
        "role": "operator",
        "reader_number": 1
      }
    ]
  }
]
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `[].device_id` | string (uuid) | yes |  |
| `[].name` | string | yes |  |
| `[].serial` | string | no |  |
| `[].paired_utc` | string (date-time) | yes |  |
| `[].removed` | boolean | yes |  |
| `[].online` | boolean | yes |  |
| `[].address` | string | no |  |
| `[].grant_counter` | integer (int64) | yes |  |
| `[].readers` | array of object | yes |  |
| `[].readers.reader_number` | integer (int32) | yes |  |
| `[].readers.reader_cid` | integer (int32) | yes |  |
| `[].readers.name` | string | yes |  |
| `[].readers.given_name` | string | no |  |
| `[].components` | array of object | no | What the board itself listed; only while it is online. |
| `[].components.cid` | integer (int32) | yes |  |
| `[].components.kind` | string | yes |  |
| `[].components.role` | string | no |  |
| `[].components.reader_number` | integer (int32) | no |  |

Errors: `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /devices`

**Pair a board**

The ACU connects to the board at host and port and pairs with its setup code (never stored or logged).

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `host` | string | yes |  |
| `port` | integer (int32) | yes |  |
| `setup_code` | string | yes | The board's setup code. Never stored or logged. |
| `name` | string | no |  |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/devices" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"host": "192.0.2.20", "port": 7500, "setup_code": "ABCD-EFGH-JKLM", "name": "Front board"}'
```

Answer `201`:

```json
{
  "device_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000002",
  "name": "Front board",
  "serial": "HP-0001"
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `device_id` | string (uuid) | yes |  |
| `name` | string | yes |  |
| `serial` | string | no |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `DELETE /devices/{id}`

**Remove a board**

Revokes the board. Refused with 409 while a door uses it (`code` door_uses_device), or while the board is cut off holding an offline list (`board_offline_with_list`); `with_doors=true` removes its doors too.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | string (uuid) | yes | The identifier. |
| `with_doors` | query | boolean | no | Also remove the doors that use this board. |

```bash
curl -X DELETE "https://acu.example.com:7580/api/v1/devices/3f2c9a6e-7b1d-4c58-9e0a-000000000002" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `404` not found; `409` cannot be done now; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `GET /doors`

**List doors**

A board with its own reader and lock that no door uses also appears, as a door by itself (`own_door_of_device`), with the board's device id as `door_id`.

Role needed: **viewer**.

Application key: **yes**, with the role; a key limited to areas needs `doors`.

```bash
curl "https://acu.example.com:7580/api/v1/doors" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
[
  {
    "door_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000001",
    "name": "Front door",
    "reader_device_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000002",
    "reader_cid": 0,
    "reader_number": 1,
    "reader_name": "string",
    "lock_device_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000002",
    "own_door_of_device": true,
    "mode": "normal",
    "effective_mode": "normal",
    "lockdown_by_offline_card": true,
    "unlock_ms": 3000,
    "uses_site_unlock": true,
    "held_open_s": 30,
    "auto_unlock_schedule_id": 1,
    "first_person_in": true,
    "require_pin": true,
    "status": {
      "unlocked": true,
      "release_cause": "string",
      "open": true,
      "last_release_utc": "2026-11-27T14:03:22Z",
      "forced_count": 0,
      "held_count": 0,
      "held_unlocked": true,
      "scheduled_unlock": true,
      "alarms": [
        "forced"
      ]
    }
  }
]
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `[].door_id` | string (uuid) | yes | For a board that is a door by itself (own_door_of_device), the board's device id. |
| `[].name` | string | yes |  |
| `[].reader_device_id` | string (uuid) | yes |  |
| `[].reader_cid` | integer (int32) | yes |  |
| `[].reader_number` | integer (int32) | no |  |
| `[].reader_name` | string | no |  |
| `[].lock_device_id` | string (uuid) | yes |  |
| `[].own_door_of_device` | boolean | yes |  |
| `[].mode` | `normal` \| `passage` \| `lockdown` | yes |  |
| `[].effective_mode` | string | yes | The mode in force now (site lock-down, schedules and offline cards count). |
| `[].lockdown_by_offline_card` | boolean | yes |  |
| `[].unlock_ms` | integer (int32) | no |  |
| `[].uses_site_unlock` | boolean | no |  |
| `[].held_open_s` | integer (int32) | no |  |
| `[].auto_unlock_schedule_id` | integer (int64) | no |  |
| `[].first_person_in` | boolean | no |  |
| `[].require_pin` | boolean | no |  |
| `[].status` | object | yes |  |
| `[].status.unlocked` | boolean | yes |  |
| `[].status.release_cause` | string | no | While unlocked, why, as the board said it (for example local for the exit button). |
| `[].status.open` | boolean | no | The door contact says open; absent until the board has reported. |
| `[].status.last_release_utc` | string (date-time) | no |  |
| `[].status.forced_count` | integer (int32) | yes |  |
| `[].status.held_count` | integer (int32) | yes |  |
| `[].status.held_unlocked` | boolean | yes |  |
| `[].status.scheduled_unlock` | boolean | yes |  |
| `[].status.alarms` | array of `forced` \| `held_open` | yes | Active door alarms. |

Errors: `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /doors`

**Add a door**

A door is a reader and a lock, on one board or on two.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `name` | string | yes |  |
| `reader_device_id` | string (uuid) | no | Give this or reader_number. |
| `reader_number` | integer (int32) | no | A door uses a board's first reader. |
| `lock_device_id` | string (uuid) | yes |  |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/doors" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Front door", "reader_device_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000002", "reader_number": 1, "lock_device_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000002"}'
```

Answer `201`:

```json
{
  "door_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000001",
  "name": "Front door",
  "reader_number": 1,
  "reader_name": "string"
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `door_id` | string (uuid) | yes |  |
| `name` | string | yes |  |
| `reader_number` | integer (int32) | no |  |
| `reader_name` | string | no |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `DELETE /doors/{id}`

**Remove a door**

409 while a board of the door is cut off holding an offline list (`code` board_offline_with_list); `force=true` removes it anyway and raises an alarm.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | string (uuid) | yes | The identifier. |
| `force` | query | boolean | no | Remove even then. |

```bash
curl -X DELETE "https://acu.example.com:7580/api/v1/doors/3f2c9a6e-7b1d-4c58-9e0a-000000000001" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `404` not found; `409` cannot be done now; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /doors/{id}/unlock`

**Unlock a door for a short time**

Needs the lock's board online and the grant signer working. Written to the event log as operator_unlock. 409 in lock-down, when the door is already held unlocked, or when the board is offline.

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `doors`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | string (uuid) | yes | The identifier. |

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `duration_ms` | integer (int32) | no | 200 to 60000; default the door's own or the site's. |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/doors/3f2c9a6e-7b1d-4c58-9e0a-000000000001/unlock" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"duration_ms": 3000}'
```

Answer `200`:

```json
{
  "door_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000001",
  "duration_ms": 3000
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `door_id` | string (uuid) | yes |  |
| `duration_ms` | integer (int32) | yes |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `404` not found; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /doors/{id}/mode`

**Set a door's mode**

normal, passage (held unlocked) or lockdown.

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `doors`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | string (uuid) | yes | The identifier. |

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `mode` | `normal` \| `passage` \| `lockdown` | yes |  |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/doors/3f2c9a6e-7b1d-4c58-9e0a-000000000001/mode" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"mode": "normal"}'
```

Answer `200`:

```json
{
  "door_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000001",
  "mode": "normal"
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `door_id` | string (uuid) | yes |  |
| `mode` | string | yes |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `404` not found; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /doors/{id}/settings`

**Change a door's settings**

Only the fields given are changed.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | string (uuid) | yes | The identifier. |

Request body (`application/json`): Only the fields given are changed.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `unlock_ms` | integer (int32) | no |  |
| `held_open_s` | integer (int32) | no |  |
| `lockdown_blocks_rex` | boolean | no | Removed. A lock-down never turns off the exit button's release. false is accepted and ignored for one release; true is refused with 400. |
| `auto_unlock_schedule_id` | integer (int64) | no |  |
| `first_person_in` | boolean | no |  |
| `require_pin` | boolean | no |  |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/doors/3f2c9a6e-7b1d-4c58-9e0a-000000000001/settings" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"unlock_ms": 3000, "held_open_s": 30, "lockdown_blocks_rex": true, "auto_unlock_schedule_id": 1, "first_person_in": true, "require_pin": true}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `404` not found; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /doors/{id}/passback`

**Set a door's anti-passback rule**

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | string (uuid) | yes | The identifier. |

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `mode` | `off` \| `soft` \| `hard` | yes |  |
| `enters_area` | integer (int64) | no |  |
| `leaves_area` | integer (int64) | no |  |
| `timed_seconds` | integer (int32) | no |  |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/doors/3f2c9a6e-7b1d-4c58-9e0a-000000000001/passback" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"mode": "soft", "enters_area": 1, "leaves_area": 2, "timed_seconds": 0}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `404` not found; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /lockdown`

**Site-wide lock-down on or off**

All doors.

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `doors`.

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `active` | boolean | yes |  |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/lockdown" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"active": true}'
```

Answer `200`:

```json
{
  "lockdown": true,
  "changed": true
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `lockdown` | boolean | yes |  |
| `changed` | boolean | yes |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `GET /inputs`

**List named inputs**

Role needed: **viewer**.

Application key: **yes**, with the role; a key limited to areas needs `doors`.

```bash
curl "https://acu.example.com:7580/api/v1/inputs" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
[
  {
    "device_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000002",
    "cid": 3,
    "name": "Fire panel",
    "alarm": true
  }
]
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `[].device_id` | string (uuid) | yes |  |
| `[].cid` | integer (int32) | yes |  |
| `[].name` | string | yes |  |
| `[].alarm` | boolean | yes |  |

Errors: `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /devices/{id}/inputs/{cid}`

**Name an input**

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | string (uuid) | yes | The identifier. |
| `cid` | path | integer (int32) | yes | The board's own component number. |

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `name` | string | yes |  |
| `alarm` | boolean | no | Raise an alarm when the input goes active. |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/devices/3f2c9a6e-7b1d-4c58-9e0a-000000000002/inputs/3" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Fire panel", "alarm": true}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `404` not found; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `DELETE /devices/{id}/inputs/{cid}`

**Forget an input's name**

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | string (uuid) | yes | The identifier. |
| `cid` | path | integer (int32) | yes | The board's own component number. |

```bash
curl -X DELETE "https://acu.example.com:7580/api/v1/devices/3f2c9a6e-7b1d-4c58-9e0a-000000000002/inputs/3" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /devices/{id}/outputs/{cid}`

**Switch an output**

Not for locks. 409 when the board is offline.

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `doors`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | string (uuid) | yes | The identifier. |
| `cid` | path | integer (int32) | yes | The board's own component number. |

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `state` | `on` \| `off` \| `toggle` \| `timed` | yes |  |
| `duration_ms` | integer (int32) | no |  |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/devices/3f2c9a6e-7b1d-4c58-9e0a-000000000002/outputs/3" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"state": "on", "duration_ms": 3000}'
```

Answer `200`:

```json
{
  "device_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000002",
  "cid": 3,
  "state": "on"
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `device_id` | string (uuid) | yes |  |
| `cid` | integer (int32) | yes |  |
| `state` | string | yes |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `404` not found; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `GET /offline`

**Offline lists, by door**

The signed list each door's board holds.

Role needed: **viewer**.

Application key: **yes**, with the role; a key limited to areas needs `doors`.

```bash
curl "https://acu.example.com:7580/api/v1/offline" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
{
  "hours": 48,
  "offline_after_s": 30,
  "doors": [
    {
      "door_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000001",
      "door": "Front door",
      "device_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000002",
      "device": "Front board",
      "online": true,
      "state": "current",
      "list_number": 3,
      "cards": 24,
      "left_off": 0,
      "issued_utc": "2026-11-27T14:03:22Z",
      "expires_utc": "2026-11-27T14:03:22Z",
      "confirmed_utc": "2026-11-27T14:03:22Z",
      "problem": "string"
    }
  ]
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `hours` | integer (int32) | yes |  |
| `offline_after_s` | integer (int32) | yes |  |
| `doors` | array of object | yes |  |
| `doors.door_id` | string (uuid) | yes |  |
| `doors.door` | string | yes |  |
| `doors.device_id` | string (uuid) | yes |  |
| `doors.device` | string | yes |  |
| `doors.online` | boolean | yes |  |
| `doors.state` | string | yes |  |
| `doors.list_number` | integer (int64) | yes |  |
| `doors.cards` | integer (int32) | yes |  |
| `doors.left_off` | integer (int32) | yes |  |
| `doors.issued_utc` | string (date-time) | no |  |
| `doors.expires_utc` | string (date-time) | no |  |
| `doors.confirmed_utc` | string (date-time) | no |  |
| `doors.problem` | string | no |  |

Errors: `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /offline/rebuild`

**Look at every door's offline list again now**

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `doors`.

```bash
curl -X POST "https://acu.example.com:7580/api/v1/offline/rebuild" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `204`:

(no body)

Errors: `401` not signed in; `403` role too low; `409` cannot be done now; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---
