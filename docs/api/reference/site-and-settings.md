<!-- Made by tools/gen_api_reference.py from docs/api/openapi.json. Do not edit by hand. -->

# Site and settings

The site itself, status, and the site-wide settings.

Every request needs `Authorization: Bearer <token>` unless the operation says it does not (see the [developer guide](../README.md)). The host, port and token in the examples are placeholders. A refused request answers `{"error": "..."}`; see [errors](../errors.md).

| Operation | Needs | What it does |
|---|---|---|
| [`GET /status`](#get-status) | viewer | Site status |
| [`POST /site`](#post-site) | admin | Create the site |
| [`GET /settings/site`](#get-settingssite) | admin | Read the site settings |
| [`PUT /settings/time-zone`](#put-settingstime-zone) | admin | Set the site's time zone |
| [`PUT /settings/unlock-ms`](#put-settingsunlock-ms) | admin | Set the default unlock time |
| [`PUT /settings/exit-input-alarm`](#put-settingsexit-input-alarm) | admin | Set when a stuck exit button or sensor raises an alarm |
| [`PUT /settings/report-paper`](#put-settingsreport-paper) | admin | Set the paper size for Word and PDF reports |
| [`PUT /settings/offline-list`](#put-settingsoffline-list) | admin | Set the offline list lifetime |
| [`GET /custom-fields`](#get-custom-fields) | viewer | Names of the custom person fields |
| [`PUT /settings/custom-fields`](#put-settingscustom-fields) | admin | Set the names of the custom person fields |
| [`GET /settings/api-limits`](#get-settingsapi-limits) | admin | The request limits in force |

## `GET /status`

**Site status**

Counts, the signer, the database queue and the certificate in one answer. Safe to poll.

Role needed: **viewer**.

Application key: **yes**, any key with the role.

```bash
curl "https://acu.example.com:7580/api/v1/status" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
{
  "api_version": "string",
  "site": {
    "site_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000004",
    "name": "Front door",
    "profile": "hybrid",
    "trust_epoch": 1,
    "endpoint_host": "acu.example.com",
    "port": 7500,
    "listening": true
  },
  "devices_paired": 4,
  "devices_online": 4,
  "role": "active",
  "node": "acu-1",
  "doors": 1,
  "lockdown": true,
  "open_alarms": 0,
  "people": 2,
  "credentials": 120,
  "signer": {
    "reachable": true,
    "ecdsa_key": "pkcs11",
    "hybrid_only": true,
    "signed": 220,
    "refused": 0,
    "error": "no such door"
  },
  "database": {
    "access_error": "string",
    "state_error": "string",
    "events_queued": 0,
    "events_written": 5200,
    "state_revision": 120,
    "state_revision_in_database": 120,
    "state_loaded_from": "database"
  },
  "event_listeners": 1,
  "api_certificate": {
    "source": "site",
    "files": {
      "certificate": "string",
      "key": "string",
      "pfx": "string"
    },
    "names": [
      "['acu.example.com']"
    ],
    "subject": "CN=acu.example.com",
    "issuer": "CN=Example CA",
    "not_before": "2026-11-27T14:03:22Z",
    "not_after": "2026-11-27T14:03:22Z",
    "days_left": 62,
    "sha256": "ab12cd34ef56",
    "chain_sent": 1,
    "loaded_utc": "2026-11-27T14:03:22Z",
    "reload_problem": "string",
    "reload_problem_utc": "2026-11-27T14:03:22Z",
    "checked_names": [
      "string"
    ],
    "warnings": [
      {
        "code": "door_uses_device",
        "text": "string"
      }
    ]
  },
  "api_tls": {
    "library": "openssl",
    "version": "string",
    "required_version": "string",
    "post_quantum_key_exchange": "offered",
    "old_version_allowed": true
  },
  "started_utc": "2026-11-27T14:03:22Z"
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `api_version` | string | yes | The version of this API the ACU serves (info.version of the description it matches), for example 1.0.0. |
| `site` | object | no | Absent until the site is created (POST site). |
| `site.site_id` | string (uuid) | yes |  |
| `site.name` | string | yes |  |
| `site.profile` | string | yes |  |
| `site.trust_epoch` | integer (int64) | yes |  |
| `site.endpoint_host` | string | yes |  |
| `site.port` | integer (int32) | yes |  |
| `site.listening` | boolean | yes |  |
| `devices_paired` | integer (int32) | yes |  |
| `devices_online` | integer (int32) | yes |  |
| `role` | `active` \| `standby` | yes |  |
| `node` | string | yes |  |
| `doors` | integer (int32) | yes |  |
| `lockdown` | boolean | yes | Site-wide lock-down on. |
| `open_alarms` | integer (int32) | yes |  |
| `people` | integer (int32) | yes |  |
| `credentials` | integer (int32) | yes |  |
| `signer` | object | yes | The grant signer. |
| `signer.reachable` | boolean | yes |  |
| `signer.ecdsa_key` | string | no |  |
| `signer.hybrid_only` | boolean | no |  |
| `signer.signed` | integer (int64) | no |  |
| `signer.refused` | integer (int64) | no |  |
| `signer.error` | string | no |  |
| `database` | object | yes |  |
| `database.access_error` | string | no |  |
| `database.state_error` | string | no |  |
| `database.events_queued` | integer (int64) | yes |  |
| `database.events_written` | integer (int64) | yes |  |
| `database.state_revision` | integer (int64) | yes |  |
| `database.state_revision_in_database` | integer (int64) | yes |  |
| `database.state_loaded_from` | string | no |  |
| `event_listeners` | integer (int32) | yes | Open event streams. |
| `api_certificate` | object | no | Absent on plain http. |
| `api_certificate.source` | `site` \| `own` | yes |  |
| `api_certificate.files` | object | no |  |
| `api_certificate.files.certificate` | string | no |  |
| `api_certificate.files.key` | string | no |  |
| `api_certificate.files.pfx` | string | no |  |
| `api_certificate.names` | array of string | yes |  |
| `api_certificate.subject` | string | yes |  |
| `api_certificate.issuer` | string | yes |  |
| `api_certificate.not_before` | string (date-time) | yes |  |
| `api_certificate.not_after` | string (date-time) | yes |  |
| `api_certificate.days_left` | integer (int32) | yes |  |
| `api_certificate.sha256` | string | yes |  |
| `api_certificate.chain_sent` | integer (int32) | yes |  |
| `api_certificate.loaded_utc` | string (date-time) | yes |  |
| `api_certificate.reload_problem` | string | no |  |
| `api_certificate.reload_problem_utc` | string (date-time) | no |  |
| `api_certificate.checked_names` | array of string | yes |  |
| `api_certificate.warnings` | array of object | yes |  |
| `api_certificate.warnings[].code` | string | yes |  |
| `api_certificate.warnings[].text` | string | yes |  |
| `api_tls` | object | no | The TLS library that serves this API and whether it offers post-quantum key exchange. |
| `api_tls.library` | `openssl` \| `schannel` \| `system` | yes | openssl on Linux, schannel on Windows, system elsewhere. |
| `api_tls.version` | string or null | no | The OpenSSL version the .NET runtime loaded; null when the library is not OpenSSL or the version could not be read. |
| `api_tls.required_version` | string or null | no | The OpenSSL version needed for post-quantum key exchange (3.5); null when not OpenSSL. |
| `api_tls.post_quantum_key_exchange` | `offered` \| `not_offered` \| `unknown` | yes | offered: OpenSSL 3.5 or later is loaded. not_offered: an older OpenSSL. unknown: not OpenSSL (Windows) or the version could not be read. |
| `api_tls.old_version_allowed` | boolean | yes | True when the ACU was started with --allow-old-openssl on an OpenSSL older than required (test machines only). |
| `started_utc` | string (date-time) | yes |  |

Errors: `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /site`

**Create the site**

Done once, when the ACU is new. Creates the site's keys.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `name` | string | yes |  |
| `endpoint_host` | string | yes | The name or address boards use to reach this ACU. |
| `names` | array of string | no | More names for the ACU's certificate. |
| `port` | integer (int32) | no | Board port, default 7500. |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/site" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Example site", "endpoint_host": "acu.example.com", "names": ["['acu.example.com']"], "port": 7500}'
```

Answer `201`:

```json
{
  "site_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000004",
  "name": "Example site",
  "profile": "hybrid",
  "port": 7500
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `site_id` | string (uuid) | yes |  |
| `name` | string | yes |  |
| `profile` | `hybrid` | yes |  |
| `port` | integer (int32) | yes |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `GET /settings/site`

**Read the site settings**

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

```bash
curl "https://acu.example.com:7580/api/v1/settings/site" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
{
  "time_zone": "Europe/London",
  "unlock_ms": 3000,
  "offline_list_hours": 48,
  "offline_after_s": 30,
  "report_paper": "letter",
  "time_zones": [
    "string"
  ],
  "exit_input_stuck_s": 1
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `time_zone` | string | yes | A time zone id from time_zones. |
| `unlock_ms` | integer (int32) | yes | Default unlock time of a door. |
| `offline_list_hours` | integer (int32) | yes |  |
| `offline_after_s` | integer (int32) | yes |  |
| `report_paper` | `letter` \| `a4` | yes |  |
| `time_zones` | array of string | yes |  |
| `exit_input_stuck_s` | integer (int32) | yes | Seconds a door's request-to-exit input may stay active before the alarm exit_input_stuck (60 unless set). |

Errors: `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /settings/time-zone`

**Set the site's time zone**

Schedules, holidays and reports use it.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `id` | string | yes |  |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/settings/time-zone" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"id": "UTC"}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /settings/unlock-ms`

**Set the default unlock time**

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `unlock_ms` | integer (int32) | yes | 200 to 60000. |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/settings/unlock-ms" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"unlock_ms": 3000}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /settings/exit-input-alarm`

**Set when a stuck exit button or sensor raises an alarm**

Sets how long a door's request-to-exit input may stay active before the alarm `exit_input_stuck` is raised (60 seconds unless set). The alarm never stops the door's release. 10 to 3600 seconds; anything else, or no figure, is 400.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `seconds` | integer (int32) | yes | 10 to 3600. |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/settings/exit-input-alarm" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"seconds": 1}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /settings/report-paper`

**Set the paper size for Word and PDF reports**

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `paper` | `letter` \| `a4` | yes |  |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/settings/report-paper" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"paper": "letter"}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /settings/offline-list`

**Set the offline list lifetime**

Hours 0 turns offline lists off.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `hours` | integer (int32) | no | Lifetime of an offline list; 0 turns offline lists off; at most 168. |
| `offline_after_s` | integer (int32) | no | Seconds without the ACU before a board uses its list. |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/settings/offline-list" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"hours": 48, "offline_after_s": 30}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `GET /custom-fields`

**Names of the custom person fields**

Role needed: **viewer**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

```bash
curl "https://acu.example.com:7580/api/v1/custom-fields" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
{
  "labels": [
    "['Badge colour', '', '', '', '', '', '', '', '', '', '', '', '', '']"
  ]
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `labels` | array of string | yes | The names of the 14 custom person fields, in order; an empty string means unused. |

Errors: `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /settings/custom-fields`

**Set the names of the custom person fields**

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `labels` | array of string | yes | Exactly 14 names. |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/settings/custom-fields" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"labels": ["['Badge colour', '', '', '', '', '', '', '', '', '', '', '', '', '']"]}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `GET /settings/api-limits`

**The request limits in force**

The limits, the proxies believed and what is being counted. The limits are set when the ACU starts (`--api-...` options); they cannot be changed here.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

```bash
curl "https://acu.example.com:7580/api/v1/settings/api-limits" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
{
  "limits": {
    "requests_per_minute": 1200,
    "unsigned_requests_per_minute": 60,
    "sign_in_failures_per_address": 10,
    "max_body_kb": 1024,
    "max_import_kb": 16384,
    "max_web_sockets": 100,
    "web_sockets_per_address": 10
  },
  "trusted_proxies": [
    "['127.0.0.1']"
  ],
  "counting": {
    "clients": 3,
    "sign_in_addresses": 0,
    "accounts_with_known_addresses": 1,
    "websockets": 1
  }
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `limits` | object | yes |  |
| `limits.requests_per_minute` | integer (int32) | yes |  |
| `limits.unsigned_requests_per_minute` | integer (int32) | yes |  |
| `limits.sign_in_failures_per_address` | integer (int32) | yes |  |
| `limits.max_body_kb` | integer (int32) | yes |  |
| `limits.max_import_kb` | integer (int32) | yes |  |
| `limits.max_web_sockets` | integer (int32) | yes |  |
| `limits.web_sockets_per_address` | integer (int32) | yes |  |
| `trusted_proxies` | array of string | yes |  |
| `counting` | object | yes |  |
| `counting.clients` | integer (int32) | yes |  |
| `counting.sign_in_addresses` | integer (int32) | yes |  |
| `counting.accounts_with_known_addresses` | integer (int32) | yes |  |
| `counting.websockets` | integer (int32) | yes |  |

Errors: `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---
