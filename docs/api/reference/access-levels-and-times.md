<!-- Made by tools/gen_api_reference.py from docs/api/openapi.json. Do not edit by hand. -->

# Access levels and times

Access levels, schedules and holidays.

Every request needs `Authorization: Bearer <token>` unless the operation says it does not (see the [developer guide](../README.md)). The host, port and token in the examples are placeholders. A refused request answers `{"error": "..."}`; see [errors](../errors.md).

| Operation | Needs | What it does |
|---|---|---|
| [`GET /schedules`](#get-schedules) | viewer | List schedules |
| [`POST /schedules`](#post-schedules) | operator | Add a schedule |
| [`DELETE /schedules/{id}`](#delete-schedulesid) | operator | Remove a schedule |
| [`GET /holidays`](#get-holidays) | viewer | List holidays |
| [`POST /holidays`](#post-holidays) | operator | Add a holiday |
| [`DELETE /holidays/{id}`](#delete-holidaysid) | operator | Remove a holiday |
| [`GET /levels`](#get-levels) | viewer | List access levels |
| [`POST /levels`](#post-levels) | operator | Add an access level |
| [`PUT /levels/{id}`](#put-levelsid) | operator | Change an access level in place |
| [`DELETE /levels/{id}`](#delete-levelsid) | operator | Remove an access level |
| [`POST /levels/{id}/copy`](#post-levelsidcopy) | operator | Copy an access level |
| [`PUT /levels/{id}/offline`](#put-levelsidoffline) | operator | Let a level work on offline lists |
| [`PUT /levels/{id}/from-anywhere`](#put-levelsidfrom-anywhere) | operator | Let holders choose the level's doors from a phone list |

## `GET /schedules`

**List schedules**

Role needed: **viewer**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

```bash
curl "https://acu.example.com:7580/api/v1/schedules" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
[
  {
    "schedule_id": 1,
    "name": "Office hours",
    "intervals": [
      {
        "day": 1,
        "start": "08:00",
        "end": "17:00"
      }
    ]
  }
]
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `[].schedule_id` | integer (int64) | yes |  |
| `[].name` | string | yes |  |
| `[].intervals` | array of object | yes |  |
| `[].intervals.day` | integer (int32) | yes | 0 Sunday to 6 Saturday; 7 for holidays. |
| `[].intervals.start` | string | yes | HH:MM |
| `[].intervals.end` | string | yes | HH:MM, 24:00 allowed |

Errors: `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /schedules`

**Add a schedule**

Day 0 (Sunday) to 6, or 7 for holidays; start before end; HH:MM.

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `name` | string | yes |  |
| `intervals` | array of object | no |  |
| `intervals.day` | integer (int32) | yes | 0 Sunday to 6 Saturday; 7 for holidays. |
| `intervals.start` | string | yes | HH:MM |
| `intervals.end` | string | yes | HH:MM, 24:00 allowed |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/schedules" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Office hours", "intervals": [{"day": 1, "start": "08:00", "end": "17:00"}]}'
```

Answer `201`:

```json
{
  "schedule_id": 1
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `schedule_id` | integer (int64) | yes |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `DELETE /schedules/{id}`

**Remove a schedule**

409 while a level or door uses it.

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

```bash
curl -X DELETE "https://acu.example.com:7580/api/v1/schedules/1" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `GET /holidays`

**List holidays**

Role needed: **viewer**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

```bash
curl "https://acu.example.com:7580/api/v1/holidays" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
[
  {
    "holiday_id": 1,
    "name": "Front door",
    "starts": "2026-12-24T12:00:00",
    "ends": "2026-12-26T08:00:00"
  }
]
```

Errors: `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /holidays`

**Add a holiday**

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

Request body (`application/json`): Give month and day (and a year, or none for every year, and start and end for part of a day), or starts and ends.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `name` | string | yes |  |
| `month` | integer (int32) | no |  |
| `day` | integer (int32) | no |  |
| `year` | integer (int32) | no |  |
| `start` | string | no |  |
| `end` | string | no |  |
| `starts` | string | no | A range: local site time. |
| `ends` | string | no |  |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/holidays" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "New Year", "month": 1, "day": 1, "year": 2027, "start": "08:00", "end": "17:00", "starts": "2026-12-24T12:00:00", "ends": "2026-12-26T08:00:00"}'
```

Answer `201`:

```json
{
  "holiday_id": 1
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `holiday_id` | integer (int64) | yes |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `DELETE /holidays/{id}`

**Remove a holiday**

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

```bash
curl -X DELETE "https://acu.example.com:7580/api/v1/holidays/1" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `GET /levels`

**List access levels**

Role needed: **viewer**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

```bash
curl "https://acu.example.com:7580/api/v1/levels" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
[
  {
    "level_id": 1,
    "name": "Staff",
    "works_offline": true,
    "open_from_anywhere": true,
    "doors": [
      {
        "door_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000001",
        "schedule_id": 1
      }
    ]
  }
]
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `[].level_id` | integer (int64) | yes |  |
| `[].name` | string | yes |  |
| `[].works_offline` | boolean | yes |  |
| `[].open_from_anywhere` | boolean | yes |  |
| `[].doors` | array of object | yes |  |
| `[].doors.door_id` | string (uuid) | yes |  |
| `[].doors.schedule_id` | integer (int64) | no | Absent: always. |

Errors: `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /levels`

**Add an access level**

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `name` | string | yes |  |
| `doors` | array of object | no |  |
| `doors.door_id` | string (uuid) | yes |  |
| `doors.schedule_id` | integer (int64) | no | Absent: always. |
| `works_offline` | boolean | no |  |
| `open_from_anywhere` | boolean | no |  |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/levels" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Staff", "doors": [{"door_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000001", "schedule_id": 1}], "works_offline": true, "open_from_anywhere": true}'
```

Answer `201`:

```json
{
  "level_id": 1
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `level_id` | integer (int64) | yes |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /levels/{id}`

**Change an access level in place**

The level's holders keep it. Give `doors` (the whole new list), or `add_doors` and `remove_doors`. A cut-off board that keeps an old list is a warning, not a refusal.

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

Request body (`application/json`): Change a level in place; its holders keep it.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `name` | string | no |  |
| `doors` | array of object | no | The whole new list. |
| `doors.door_id` | string (uuid) | yes |  |
| `doors.schedule_id` | integer (int64) | no | Absent: always. |
| `add_doors` | array of object | no |  |
| `add_doors.door_id` | string (uuid) | yes |  |
| `add_doors.schedule_id` | integer (int64) | no | Absent: always. |
| `remove_doors` | array of string (uuid) | no | Door ids. |
| `works_offline` | boolean | no |  |
| `open_from_anywhere` | boolean | no |  |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/levels/1" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Staff", "doors": [{"door_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000001", "schedule_id": 1}], "add_doors": [{"door_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000001", "schedule_id": 1}], "remove_doors": ["3f2c9a6e-7b1d-4c58-9e0a-000000000009"], "works_offline": true, "open_from_anywhere": true}'
```

Answer `200`:

```json
{
  "level_id": 1,
  "name": "Front door",
  "works_offline": true,
  "open_from_anywhere": true,
  "doors": [
    {
      "door_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000001",
      "schedule_id": 1
    }
  ],
  "added": [
    {
      "door_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000001",
      "schedule_id": 1
    }
  ],
  "removed": [
    "3f2c9a6e-7b1d-4c58-9e0a-000000000009"
  ],
  "rescheduled": [
    {
      "door_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000001",
      "from_schedule_id": 1,
      "to_schedule_id": 1
    }
  ],
  "holders": 5,
  "warnings": [
    "[]"
  ]
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `level_id` | integer (int64) | yes |  |
| `name` | string | yes |  |
| `works_offline` | boolean | yes |  |
| `open_from_anywhere` | boolean | yes |  |
| `doors` | array of object | yes |  |
| `doors.door_id` | string (uuid) | yes |  |
| `doors.schedule_id` | integer (int64) | no | Absent: always. |
| `added` | array of object | yes |  |
| `added.door_id` | string (uuid) | yes |  |
| `added.schedule_id` | integer (int64) | no | Absent: always. |
| `removed` | array of string (uuid) | yes | Door ids. |
| `rescheduled` | array of object | yes |  |
| `rescheduled[].door_id` | string (uuid) | yes |  |
| `rescheduled[].from_schedule_id` | integer (int64) | no |  |
| `rescheduled[].to_schedule_id` | integer (int64) | no |  |
| `holders` | integer (int32) | yes | People holding the level. |
| `warnings` | array of string | yes | For example a board that is cut off keeps its old list for a while. |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `404` not found; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `DELETE /levels/{id}`

**Remove an access level**

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

```bash
curl -X DELETE "https://acu.example.com:7580/api/v1/levels/1" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /levels/{id}/copy`

**Copy an access level**

Same doors, schedules and flags; holders are not copied.

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `name` | string | yes |  |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/levels/1/copy" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Staff (copy)"}'
```

Answer `201`:

```json
{
  "level_id": 1
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `level_id` | integer (int64) | yes |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /levels/{id}/offline`

**Let a level work on offline lists**

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `works_offline` | boolean | yes |  |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/levels/1/offline" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"works_offline": true}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /levels/{id}/from-anywhere`

**Let holders choose the level's doors from a phone list**

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `open_from_anywhere` | boolean | yes |  |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/levels/1/from-anywhere" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"open_from_anywhere": true}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---
