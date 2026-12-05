<!-- Made by tools/gen_api_reference.py from docs/api/openapi.json. Do not edit by hand. -->

# Areas, links and elevators

Anti-passback areas, input/output links and elevators.

Every request needs `Authorization: Bearer <token>` unless the operation says it does not (see the [developer guide](../README.md)). The host, port and token in the examples are placeholders. A refused request answers `{"error": "..."}`; see [errors](../errors.md).

| Operation | Needs | What it does |
|---|---|---|
| [`GET /areas`](#get-areas) | viewer | List areas |
| [`POST /areas`](#post-areas) | admin | Add an area |
| [`PUT /areas/{id}/limit`](#put-areasidlimit) | admin | Set an area's occupancy limit |
| [`DELETE /areas/{id}`](#delete-areasid) | admin | Remove an area |
| [`GET /passback`](#get-passback) | viewer | Anti-passback rules and where people are |
| [`POST /passback/reset`](#post-passbackreset) | operator | Forget where people are |
| [`GET /links`](#get-links) | viewer | List links |
| [`POST /links`](#post-links) | admin | Add a link |
| [`DELETE /links/{id}`](#delete-linksid) | admin | Remove a link |
| [`GET /elevators`](#get-elevators) | viewer | List elevators |
| [`POST /elevators`](#post-elevators) | admin | Add an elevator |
| [`DELETE /elevators/{id}`](#delete-elevatorsid) | admin | Remove an elevator |
| [`POST /elevators/{id}/floors`](#post-elevatorsidfloors) | admin | Add a floor to an elevator |
| [`DELETE /elevators/{id}/floors/{floorId}`](#delete-elevatorsidfloorsfloorid) | admin | Remove a floor |

## `GET /areas`

**List areas**

With how many people are in each.

Role needed: **viewer**.

Application key: **yes**, with the role; a key limited to areas needs `doors`.

```bash
curl "https://acu.example.com:7580/api/v1/areas" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
[
  {
    "area_id": 1,
    "name": "Warehouse",
    "occupancy": 4,
    "max_occupancy": 20
  }
]
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `[].area_id` | integer (int64) | yes |  |
| `[].name` | string | yes |  |
| `[].occupancy` | integer (int32) | yes |  |
| `[].max_occupancy` | integer (int32) | no |  |

Errors: `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /areas`

**Add an area**

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `name` | string | yes |  |
| `max_occupancy` | integer (int32) | no |  |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/areas" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Warehouse", "max_occupancy": 20}'
```

Answer `201`:

```json
{
  "area_id": 1
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `area_id` | integer (int64) | yes |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /areas/{id}/limit`

**Set an area's occupancy limit**

null removes the limit.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `max_occupancy` | integer or null (int32) | yes |  |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/areas/1/limit" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"max_occupancy": 20}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `DELETE /areas/{id}`

**Remove an area**

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

```bash
curl -X DELETE "https://acu.example.com:7580/api/v1/areas/1" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `GET /passback`

**Anti-passback rules and where people are**

Role needed: **viewer**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

```bash
curl "https://acu.example.com:7580/api/v1/passback" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
{
  "doors": [
    {
      "door_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000001",
      "mode": "soft",
      "enters_area": 1,
      "leaves_area": 2,
      "timed_seconds": 0
    }
  ],
  "people": [
    {
      "person_id": 12,
      "area_id": 1,
      "door_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000001",
      "at": "2026-11-27T14:03:22Z"
    }
  ]
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `doors` | array of object | yes |  |
| `doors[].door_id` | string (uuid) | yes |  |
| `doors[].mode` | string | yes |  |
| `doors[].enters_area` | integer (int64) | no |  |
| `doors[].leaves_area` | integer (int64) | no |  |
| `doors[].timed_seconds` | integer (int32) | yes |  |
| `people` | array of object | yes |  |
| `people[].person_id` | integer (int64) | yes |  |
| `people[].area_id` | integer (int64) | no |  |
| `people[].door_id` | string (uuid) | no |  |
| `people[].at` | string (date-time) | yes |  |

Errors: `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /passback/reset`

**Forget where people are**

One person, or everybody.

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `person_id` | integer (int64) | no | Absent: everybody. |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/passback/reset" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"person_id": 12}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `GET /links`

**List links**

Role needed: **viewer**.

Application key: **yes**, a key with no area limit only.

```bash
curl "https://acu.example.com:7580/api/v1/links" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
[
  {
    "link_id": 1,
    "name": "Fire input unlocks door",
    "enabled": true,
    "trigger": "input",
    "trigger_device": "3f2c9a6e-7b1d-4c58-9e0a-000000000002",
    "trigger_cid": 3,
    "trigger_door": "3f2c9a6e-7b1d-4c58-9e0a-000000000001",
    "trigger_kind": "door_forced",
    "trigger_state": "string",
    "action": "output",
    "action_device": "3f2c9a6e-7b1d-4c58-9e0a-000000000002",
    "action_cid": 2,
    "action_door": "3f2c9a6e-7b1d-4c58-9e0a-000000000001",
    "action_state": "string",
    "action_ms": 5000,
    "schedule_id": 1,
    "never_fires": true,
    "note": "Checked the door"
  }
]
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `[].link_id` | integer (int64) | yes |  |
| `[].name` | string | yes |  |
| `[].enabled` | boolean | yes |  |
| `[].trigger` | `input` \| `alarm` \| `access` \| `lockdown` | yes |  |
| `[].trigger_device` | string (uuid) | no |  |
| `[].trigger_cid` | integer (int32) | no |  |
| `[].trigger_door` | string (uuid) | no |  |
| `[].trigger_kind` | string | no |  |
| `[].trigger_state` | string | no |  |
| `[].action` | `output` \| `unlock` \| `door_mode` \| `lockdown` | yes |  |
| `[].action_device` | string (uuid) | no |  |
| `[].action_cid` | integer (int32) | no |  |
| `[].action_door` | string (uuid) | no |  |
| `[].action_state` | string | no |  |
| `[].action_ms` | integer (int32) | yes |  |
| `[].schedule_id` | integer (int64) | no |  |
| `[].never_fires` | boolean | yes | True for an old link from a fire alarm to a lock-down: it never fires and should be removed. |
| `[].note` | string | no | A remark on the link, for example that it never fires, or that a link from a fire alarm that opens doors is supplementary only. |

Errors: `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /links`

**Add a link**

When something happens (a trigger), do something (an action).

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

Request body (`application/json`): A link from a fire alarm (or from any alarm) may not turn a lock-down on or put a door in lock-down: refused with 400. An input trigger needs trigger_device and trigger_cid; an output action needs action_device and action_cid; unlock and door_mode need action_door; door_mode, lockdown and output need action_state.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `name` | string | yes |  |
| `enabled` | boolean | no |  |
| `trigger` | `input` \| `alarm` \| `access` \| `lockdown` | yes |  |
| `trigger_device` | string (uuid) | no |  |
| `trigger_cid` | integer (int32) | no |  |
| `trigger_door` | string (uuid) | no |  |
| `trigger_kind` | string | no |  |
| `trigger_state` | string | no |  |
| `action` | `output` \| `unlock` \| `door_mode` \| `lockdown` | yes |  |
| `action_device` | string (uuid) | no |  |
| `action_cid` | integer (int32) | no |  |
| `action_door` | string (uuid) | no |  |
| `action_state` | string | no |  |
| `action_ms` | integer (int32) | no |  |
| `schedule_id` | integer (int64) | no |  |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/links" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Fire input unlocks door", "enabled": true, "trigger": "input", "trigger_device": "3f2c9a6e-7b1d-4c58-9e0a-000000000002", "trigger_cid": 3, "trigger_door": "3f2c9a6e-7b1d-4c58-9e0a-000000000001", "trigger_kind": "door_forced", "trigger_state": "string", "action": "output", "action_device": "3f2c9a6e-7b1d-4c58-9e0a-000000000002", "action_cid": 2, "action_door": "3f2c9a6e-7b1d-4c58-9e0a-000000000001", "action_state": "string", "action_ms": 5000, "schedule_id": 1}'
```

Answer `201`:

```json
{
  "link_id": 1
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `link_id` | integer (int64) | yes |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `DELETE /links/{id}`

**Remove a link**

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

```bash
curl -X DELETE "https://acu.example.com:7580/api/v1/links/1" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `GET /elevators`

**List elevators**

Role needed: **viewer**.

Application key: **yes**, with the role; a key limited to areas needs `doors`.

```bash
curl "https://acu.example.com:7580/api/v1/elevators" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
[
  {
    "elevator_id": 1,
    "name": "Main lift",
    "reader_device_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000002",
    "reader_cid": 0,
    "reader_number": 1,
    "reader_name": "string",
    "floor_ms": 5000,
    "floors": [
      {
        "floor_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000006",
        "name": "Floor 1",
        "output_device_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000002",
        "output_cid": 2
      }
    ]
  }
]
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `[].elevator_id` | integer (int64) | yes |  |
| `[].name` | string | yes |  |
| `[].reader_device_id` | string (uuid) | yes |  |
| `[].reader_cid` | integer (int32) | yes |  |
| `[].reader_number` | integer (int32) | no |  |
| `[].reader_name` | string | no |  |
| `[].floor_ms` | integer (int32) | yes |  |
| `[].floors` | array of object | yes |  |
| `[].floors.floor_id` | string (uuid) | yes |  |
| `[].floors.name` | string | yes |  |
| `[].floors.output_device_id` | string (uuid) | yes |  |
| `[].floors.output_cid` | integer (int32) | yes |  |

Errors: `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /elevators`

**Add an elevator**

409 when the reader opens a door or serves another elevator.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

Request body (`application/json`): Give reader_number, or reader_device_id (and reader_cid).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `name` | string | yes |  |
| `reader_device_id` | string (uuid) | no |  |
| `reader_cid` | integer (int32) | no |  |
| `reader_number` | integer (int32) | no |  |
| `floor_ms` | integer (int32) | no | Default 5000. |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/elevators" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Main lift", "reader_device_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000002", "reader_cid": 0, "reader_number": 1, "floor_ms": 5000}'
```

Answer `201`:

```json
{
  "elevator_id": 1,
  "reader_number": 1,
  "reader_name": "string"
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `elevator_id` | integer (int64) | yes |  |
| `reader_number` | integer (int32) | no |  |
| `reader_name` | string | no |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `DELETE /elevators/{id}`

**Remove an elevator**

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

```bash
curl -X DELETE "https://acu.example.com:7580/api/v1/elevators/1" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /elevators/{id}/floors`

**Add a floor to an elevator**

The floor id is used like a door in access levels.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `name` | string | yes |  |
| `output_device_id` | string (uuid) | yes |  |
| `output_cid` | integer (int32) | yes |  |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/elevators/1/floors" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Floor 1", "output_device_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000002", "output_cid": 2}'
```

Answer `201`:

```json
{
  "floor_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000006"
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `floor_id` | string (uuid) | yes |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `DELETE /elevators/{id}/floors/{floorId}`

**Remove a floor**

Access levels that listed the floor lose it.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |
| `floorId` | path | string (uuid) | yes | The floor's id. |

```bash
curl -X DELETE "https://acu.example.com:7580/api/v1/elevators/1/floors/3f2c9a6e-7b1d-4c58-9e0a-000000000006" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---
