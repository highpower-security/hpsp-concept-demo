<!-- Made by tools/gen_api_reference.py from docs/api/openapi.json. Do not edit by hand. -->

# Backup, maintenance and standby

Retention, archive, backups and the standby machine.

Every request needs `Authorization: Bearer <token>` unless the operation says it does not (see the [developer guide](../README.md)). The host, port and token in the examples are placeholders. A refused request answers `{"error": "..."}`; see [errors](../errors.md).

| Operation | Needs | What it does |
|---|---|---|
| [`GET /settings/retention`](#get-settingsretention) | admin | Read the retention settings |
| [`PUT /settings/retention`](#put-settingsretention) | admin | Change the retention settings |
| [`POST /maintenance/archive`](#post-maintenancearchive) | admin | Archive old events now |
| [`POST /maintenance/backup`](#post-maintenancebackup) | admin | Make a backup in the backups folder now |
| [`POST /backup`](#post-backup) | admin | Download a backup (not public) |
| [`GET /assistant`](#get-assistant) | viewer | Whether the assistant can be asked (not public) |
| [`POST /assistant/ask`](#post-assistantask) | viewer | Ask the assistant (not public) |
| [`GET /settings/assistant`](#get-settingsassistant) | admin | The assistant's settings (not public) |
| [`PUT /settings/assistant`](#put-settingsassistant) | admin | Set up the assistant (not public) |
| [`POST /restore/users`](#post-restoreusers) | admin | Restore users and access data from a backup file (not public) |
| [`POST /restore/site`](#post-restoresite) | admin | Restore a whole site into a new installation (not public) |
| [`GET /cluster`](#get-cluster) | viewer | Which machine is active |
| [`POST /cluster/release`](#post-clusterrelease) | admin | Hand over to the standby (not public) |
| [`POST /cluster/nodes/{id}/trust`](#post-clusternodesidtrust) | admin | Trust another machine's grant signer (not public) |
| [`POST /cluster/endpoints`](#post-clusterendpoints) | admin | Add another address at which boards may reach an ACU (not public) |

## `GET /settings/retention`

**Read the retention settings**

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

```bash
curl "https://acu.example.com:7580/api/v1/settings/retention" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
{
  "event_days": 365,
  "audit_days": 1095,
  "backup_every_days": 1,
  "backup_keep": 14,
  "archive_folder": "string",
  "backup_folder": "string",
  "last_error": "string"
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `event_days` | integer (int32) | yes |  |
| `audit_days` | integer (int32) | yes |  |
| `backup_every_days` | integer (int32) | yes |  |
| `backup_keep` | integer (int32) | yes |  |
| `archive_folder` | string | no |  |
| `backup_folder` | string | no |  |
| `last_error` | string | no |  |

Errors: `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /settings/retention`

**Change the retention settings**

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

Request body (`application/json`): Only the fields given are changed.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `event_days` | integer (int32) | no |  |
| `audit_days` | integer (int32) | no |  |
| `backup_every_days` | integer (int32) | no |  |
| `backup_keep` | integer (int32) | no |  |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/settings/retention" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"event_days": 365, "audit_days": 1095, "backup_every_days": 1, "backup_keep": 14}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /maintenance/archive`

**Archive old events now**

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

```bash
curl -X POST "https://acu.example.com:7580/api/v1/maintenance/archive" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
{
  "events_archived": 120,
  "audit_rows_archived": 40,
  "folder": "archive"
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `events_archived` | integer (int32) | yes |  |
| `audit_rows_archived` | integer (int32) | yes |  |
| `folder` | string | yes |  |

Errors: `401` not signed in; `403` role too low; `409` cannot be done now; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /maintenance/backup`

**Make a backup in the backups folder now**

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

```bash
curl -X POST "https://acu.example.com:7580/api/v1/maintenance/backup" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
{
  "file": "backups/hpsp-backup-20261127.zip"
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `file` | string | yes | Path of the backup file on the ACU's computer. |

Errors: `401` not signed in; `403` role too low; `409` cannot be done now; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /backup`

**Download a backup**

Returns the backup file. Works on a standby ACU too.

**Not part of the public API.** Backups are made by the site's administrators, on the ACU's own computer, with the command line.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `passphrase` | string | no | Encrypts the file. |
| `include_sealing_key` | boolean | no | Also put the key that seals the site's secrets in the file. Needs a passphrase in practice; see the manual. |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/backup" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"passphrase": "string", "include_sealing_key": true}'
```

Answer `200`:

```json
(a file: application/octet-stream)
```

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `GET /assistant`

**Whether the assistant can be asked**

Whether the assistant is turned on and has its API key, and the model it uses.

**Not part of the public API.** The assistant is a part of the web tool; application keys may not use it.

Role needed: **viewer**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

```bash
curl "https://acu.example.com:7580/api/v1/assistant" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
{
  "ready": true,
  "model": "string"
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `ready` | boolean | yes | On, and with an API key. |
| `model` | string | yes |  |

Errors: `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /assistant/ask`

**Ask the assistant**

Pass a conversation to the assistant's model and get its next turn. The ACU adds its own instructions and a fixed list of read-only look-ups; it carries out none itself. When the answer asks for a look-up (a `tool_use` block), the caller carries it out with its own rights (GET requests) and sends the result in the next request as a `tool_result` block. The messages are turns as the model's service defines them. 409 while the assistant is not turned on; 502 when the service refuses the key or cannot be reached.

**Not part of the public API.** The assistant is a part of the web tool; application keys may not use it.

Role needed: **viewer**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `messages` | array of object | yes | The conversation so far: 1 to 80 turns. |
| `messages[].role` | `user` \| `assistant` | yes |  |
| `messages[].content` | any | yes | Text, or the content blocks of the model's service. |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/assistant/ask" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"messages": [{"role": "user", "content": "string"}]}'
```

Answer `200`:

```json
{
  "content": [
    {}
  ],
  "stop_reason": "string"
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `content` | array of object | yes | The model's content blocks: text, and requests for look-ups (tool_use). |
| `stop_reason` | string | yes | tool_use when a look-up is asked for; otherwise the turn is the answer. |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable; `502` The model's service refused the request (the API key, the model's name) or could not be reached. See [errors](../errors.md).

---

## `GET /settings/assistant`

**The assistant's settings**

The assistant's settings. The API key itself is never returned.

**Not part of the public API.** The assistant is a part of the web tool; application keys may not use it.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

```bash
curl "https://acu.example.com:7580/api/v1/settings/assistant" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
{
  "enabled": true,
  "model": "string",
  "has_key": true,
  "asked": 1,
  "failed": 0
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `enabled` | boolean | yes |  |
| `model` | string | yes |  |
| `has_key` | boolean | yes | Whether an API key is stored. The key is never returned. |
| `asked` | integer | yes | Requests sent to the model's service since the ACU started. |
| `failed` | integer | yes | Of those, how many failed. |

Errors: `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /settings/assistant`

**Set up the assistant**

Turn the assistant on or off, name the model, give the service's API key. A key that is not given is kept; an empty one removes it. Turning it on needs a key. The key is sealed by the ACU.

**Not part of the public API.** The assistant is a part of the web tool; application keys may not use it.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `enabled` | boolean | yes |  |
| `model` | string | no | The model's name at the service. Not given: unchanged. |
| `api_key` | string | no | The service's API key. Not given: the stored one is kept. Empty: removed. |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/settings/assistant" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"enabled": true, "model": "string", "api_key": "string"}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /restore/users`

**Restore users and access data from a backup file**

The body is a backup file. Puts back the users' side of it over the running site: users and their photos, cards, PINs and phones, the access levels with their doors, who holds which level, and the schedules and holidays. Devices, doors, readers, the site's keys and settings, the administrators and the records are not changed. A backup of the site as it is now is made first, in the backups folder. The backup must be of this site. All or nothing: on an error nothing has changed.

The body may be as large as a CSV import (`--api-max-import-kb`).

**Not part of the public API.** Restoring is done by the site's administrators, in the web tool.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `X-Backup-Passphrase` | header | string | no | The passphrase of an encrypted backup, as base64 of its UTF-8 text. |

Request body (`application/octet-stream`): 

```bash
curl -X POST "https://acu.example.com:7580/api/v1/restore/users" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/octet-stream" \
  --data-binary @picture.png
```

Answer `200`:

```json
{
  "safety_backup": "string",
  "users": 1,
  "cards": 24,
  "access_levels": 1,
  "schedules": 1,
  "holidays": 1,
  "level_doors_skipped": 1
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `safety_backup` | string | yes | The backup of the site as it was, made first: its path on the ACU's computer. |
| `users` | integer | yes | Users the site now has. |
| `cards` | integer | yes | Cards, PINs and phones the site now has. |
| `access_levels` | integer | yes | Access levels the site now has. |
| `schedules` | integer | yes | Schedules taken from the backup. |
| `holidays` | integer | yes | Holidays the site now has. |
| `level_doors_skipped` | integer | yes | Door entries of access levels that were left out, because the door or its schedule no longer exists. |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /restore/site`

**Restore a whole site into a new installation**

The body is a backup file. Only while this ACU has no site (409 otherwise): loads everything in the backup. The ACU then ends, so that its service starts it again with the restored site; sign in again with an administrator of the restored site. If the backup has no administrators, those of the new installation are kept.

The body may be as large as a CSV import (`--api-max-import-kb`).

**Not part of the public API.** Restoring is done by the site's administrators, in the web tool or with the command line.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `X-Backup-Passphrase` | header | string | no | The passphrase of an encrypted backup, as base64 of its UTF-8 text. |

Request body (`application/octet-stream`): 

```bash
curl -X POST "https://acu.example.com:7580/api/v1/restore/site" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/octet-stream" \
  --data-binary @picture.png
```

Answer `200`:

```json
{
  "restored": true,
  "restarting": true
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `restored` | boolean | yes |  |
| `restarting` | boolean | yes | The ACU ends a moment after this answer, for its service to start it again. |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `GET /cluster`

**Which machine is active**

The active machine, the standby machines known and the addresses boards may use.

Role needed: **viewer**.

Application key: **yes**, a key with no area limit only.

```bash
curl "https://acu.example.com:7580/api/v1/cluster" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
{
  "this_node": {
    "node_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000003",
    "name": "acu-1",
    "role": "active",
    "term": 7,
    "signer_trusted": true,
    "last_error": "string"
  },
  "lease": {
    "node_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000003",
    "name": "acu-1",
    "term": 7,
    "seconds_left": 9.5
  },
  "lease_seconds": 15,
  "nodes": [
    {
      "node_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000003",
      "name": "acu-1",
      "address": "1 Example Street",
      "last_seen": "2026-11-27T14:03:22Z",
      "signer_known": true,
      "signer_trusted": true
    }
  ],
  "device_addresses": [
    "string"
  ]
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `this_node` | object | yes |  |
| `this_node.node_id` | string (uuid) | yes |  |
| `this_node.name` | string | yes |  |
| `this_node.role` | `active` \| `standby` | yes |  |
| `this_node.term` | integer (int64) | yes |  |
| `this_node.signer_trusted` | boolean | yes |  |
| `this_node.last_error` | string | no |  |
| `lease` | object | no |  |
| `lease.node_id` | string (uuid) | yes |  |
| `lease.name` | string | no |  |
| `lease.term` | integer (int64) | yes |  |
| `lease.seconds_left` | number | yes |  |
| `lease_seconds` | number | yes |  |
| `nodes` | array of object | yes |  |
| `nodes[].node_id` | string (uuid) | yes |  |
| `nodes[].name` | string | yes |  |
| `nodes[].address` | string | no |  |
| `nodes[].last_seen` | string (date-time) | yes |  |
| `nodes[].signer_known` | boolean | yes |  |
| `nodes[].signer_trusted` | boolean | yes |  |
| `device_addresses` | array of string | no | host:port pairs at which boards may reach an ACU. |

Errors: `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /cluster/release`

**Hand over to the standby**

The active machine gives up the lease.

**Not part of the public API.** Operating the standby machine is for the site's own administrators.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

```bash
curl -X POST "https://acu.example.com:7580/api/v1/cluster/release" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
{
  "role": "standby",
  "note": "Checked the door"
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `role` | `standby` | yes |  |
| `note` | string | yes |  |

Errors: `401` not signed in; `403` role too low; `409` cannot be done now; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /cluster/nodes/{id}/trust`

**Trust another machine's grant signer**

**Not part of the public API.** Operating the standby machine is for the site's own administrators.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | string (uuid) | yes | The identifier. |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/cluster/nodes/3f2c9a6e-7b1d-4c58-9e0a-000000000003/trust" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
{
  "node_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000003",
  "trusted": true,
  "changed": true,
  "trust_epoch": 1
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `node_id` | string (uuid) | yes |  |
| `trusted` | boolean | yes |  |
| `changed` | boolean | yes |  |
| `trust_epoch` | integer (int64) | yes |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `404` not found; `409` cannot be done now; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /cluster/endpoints`

**Add another address at which boards may reach an ACU**

**Not part of the public API.** Operating the standby machine is for the site's own administrators.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `host` | string | yes |  |
| `port` | integer (int32) | yes |  |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/cluster/endpoints" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"host": "192.0.2.20", "port": 7500}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---
