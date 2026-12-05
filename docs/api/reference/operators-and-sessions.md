<!-- Made by tools/gen_api_reference.py from docs/api/openapi.json. Do not edit by hand. -->

# Operators and sessions

Signing in, the operator accounts and the record of changes.

Every request needs `Authorization: Bearer <token>` unless the operation says it does not (see the [developer guide](../README.md)). The host, port and token in the examples are placeholders. A refused request answers `{"error": "..."}`; see [errors](../errors.md).

| Operation | Needs | What it does |
|---|---|---|
| [`POST /login`](#post-login) | none | Sign in |
| [`POST /logout`](#post-logout) | viewer | Sign out |
| [`GET /me`](#get-me) | viewer | Who am I |
| [`PUT /me/password`](#put-mepassword) | viewer | Change my own password |
| [`GET /operators`](#get-operators) | admin | List operators |
| [`POST /operators`](#post-operators) | admin | Add an operator |
| [`PUT /operators/{id}`](#put-operatorsid) | admin | Change an operator's role or enabled state |
| [`DELETE /operators/{id}`](#delete-operatorsid) | admin | Remove an operator |
| [`PUT /operators/{id}/password`](#put-operatorsidpassword) | admin | Reset an operator's password |
| [`GET /audit`](#get-audit) | admin | Read the record of changes |
| [`GET /app-keys`](#get-app-keys) | admin | List application keys |
| [`POST /app-keys`](#post-app-keys) | admin | Make an application key |
| [`PUT /app-keys/{id}`](#put-app-keysid) | admin | Disable or enable an application key |
| [`DELETE /app-keys/{id}`](#delete-app-keysid) | admin | Revoke an application key |

## `POST /login`

**Sign in**

Exchange a user name and password for a bearer token. No token needed.

Wrong passwords: five in a row lock the account for new addresses for five minutes; the answer then looks the same as for a wrong password (the administrator sees the lock as an alarm). 10 wrong sign-ins from one address in 15 minutes are refused with 429 and `Retry-After`.

Role needed: **none (no sign-in)**.

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `username` | string | yes |  |
| `password` | string | yes |  |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/login" \
  -H "Content-Type: application/json" \
  -d '{"username": "ada", "password": "a-long-passphrase-1"}'
```

Answer `200`:

```json
{
  "token": "9f1c0e5d2b7a4c3e8d6f1a0b9c8d7e6f5a4b3c2d1e0f9a8b7c6d5e4f3a2b1c0d",
  "username": "ada",
  "role": "viewer",
  "must_change_password": true
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `token` | string | yes | The bearer token for later requests. Valid until logout or until the ACU restarts. |
| `username` | string | yes |  |
| `role` | `viewer` \| `operator` \| `admin` | yes | viewer reads; operator also runs the site; admin also sets it up. |
| `must_change_password` | boolean | yes | If true, only me, me/password and logout work until the password is changed. |

Errors: `400` bad request (a field is missing or wrong); `401` Wrong user name or password, or the account is locked or disabled (the answer is the same); `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /logout`

**Sign out**

Ends the token.

Role needed: **viewer**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

```bash
curl -X POST "https://acu.example.com:7580/api/v1/logout" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `204`:

(no body)

Errors: `401` not signed in; `403` role too low; `409` cannot be done now; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `GET /me`

**Who am I**

Role needed: **viewer**.

Application key: **yes**, any key with the role.

```bash
curl "https://acu.example.com:7580/api/v1/me" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
{
  "username": "ada",
  "role": "viewer",
  "must_change_password": true,
  "local_token": true,
  "application_key": true
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `username` | string | yes |  |
| `role` | `viewer` \| `operator` \| `admin` | yes | viewer reads; operator also runs the site; admin also sets it up. |
| `must_change_password` | boolean | yes |  |
| `local_token` | boolean | yes | True when the request used the ACU's own local token (data/api.token), not an operator's token or an application key. |
| `application_key` | boolean | yes | True when the request used an application key; username is then `app:` and the key's name. |

Errors: `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /me/password`

**Change my own password**

Allowed while `must_change_password` is true.

Role needed: **viewer**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `current` | string | yes |  |
| `new_password` | string | yes | At least 12 characters. |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/me/password" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"current": "a-long-passphrase-1", "new_password": "a-new-long-passphrase-2"}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `GET /operators`

**List operators**

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

```bash
curl "https://acu.example.com:7580/api/v1/operators" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
[
  {
    "operator_id": 3,
    "username": "ada",
    "role": "viewer",
    "enabled": true,
    "must_change_password": true,
    "locked_until": "2026-11-27T14:03:22Z",
    "last_login": "2026-11-27T14:03:22Z"
  }
]
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `[].operator_id` | integer (int64) | yes |  |
| `[].username` | string | yes |  |
| `[].role` | `viewer` \| `operator` \| `admin` | yes | viewer reads; operator also runs the site; admin also sets it up. |
| `[].enabled` | boolean | yes |  |
| `[].must_change_password` | boolean | yes |  |
| `[].locked_until` | string (date-time) | no | Set while the account is locked by wrong passwords. |
| `[].last_login` | string (date-time) | no |  |

Errors: `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /operators`

**Add an operator**

There is no built-in account: the first admin is made on the ACU's own computer with the local token.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `username` | string | yes |  |
| `role` | `viewer` \| `operator` \| `admin` | yes | viewer reads; operator also runs the site; admin also sets it up. |
| `password` | string | yes | At least 12 characters. The operator must change it at first sign-in. |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/operators" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"username": "ada", "role": "viewer", "password": "a-long-passphrase-1"}'
```

Answer `201`:

```json
{
  "operator_id": 3
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `operator_id` | integer (int64) | yes |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /operators/{id}`

**Change an operator's role or enabled state**

Takes effect at once: the operator's sessions end and any live event stream they have open is closed.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `role` | `viewer` \| `operator` \| `admin` | no | viewer reads; operator also runs the site; admin also sets it up. |
| `enabled` | boolean | no |  |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/operators/1" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"role": "viewer", "enabled": true}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `404` not found; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `DELETE /operators/{id}`

**Remove an operator**

The operator's sessions end and any live event stream they have open is closed.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

```bash
curl -X DELETE "https://acu.example.com:7580/api/v1/operators/1" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `404` not found; `409` cannot be done now; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /operators/{id}/password`

**Reset an operator's password**

The operator's sessions end and any live event stream they have open is closed.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `password` | string | yes | At least 12 characters. The operator must change it at next sign-in. |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/operators/1/password" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"password": "a-long-passphrase-1"}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `404` not found; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `GET /audit`

**Read the record of changes**

Every request that is not a GET, newest first. Passwords, PINs and codes are never in it.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `limit` | query | integer (int32) | no | How many, 1 to 10000. Default 100. |

```bash
curl "https://acu.example.com:7580/api/v1/audit" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
[
  {
    "audit_id": 100,
    "utc": "2026-11-27T14:03:22Z",
    "operator": "ada",
    "role": "viewer",
    "method": "POST",
    "path": "people/12/cards",
    "status": 201,
    "detail": {}
  }
]
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `[].audit_id` | integer (int64) | yes |  |
| `[].utc` | string (date-time) | yes |  |
| `[].operator` | string | yes | The operator's user name, 'local' for the local token, or 'unknown' for a refused sign-in or request. |
| `[].role` | `viewer` \| `operator` \| `admin` | no | viewer reads; operator also runs the site; admin also sets it up. |
| `[].method` | string | yes |  |
| `[].path` | string | yes | Relative to /api/v1/. |
| `[].status` | integer (int32) | yes | The HTTP status the request got. |
| `[].detail` | object | yes | What the request sent, with passwords, PINs and codes replaced by "(hidden)". |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `GET /app-keys`

**List application keys**

Every key, revoked ones too, with its state and last use. Never the key itself.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

```bash
curl "https://acu.example.com:7580/api/v1/app-keys" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
[
  {
    "key_id": "AbCdEfGh",
    "name": "Front door",
    "role": "viewer",
    "areas": [
      "people"
    ],
    "expires": "2026-11-27T14:03:22Z",
    "allowed_addresses": [
      "string"
    ],
    "enabled": true,
    "state": "active",
    "created": "2026-11-27T14:03:22Z",
    "created_by": "string",
    "last_used": "2026-11-27T14:03:22Z",
    "last_used_from": "string",
    "revoked": "2026-11-27T14:03:22Z",
    "revoked_by": "string"
  }
]
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `[].key_id` | string | yes | The public part of the key: hpsp_ak_<key_id>_... |
| `[].name` | string | yes | The program it is for. Shown as app:<name> in the record of changes and the event log. |
| `[].role` | `viewer` \| `operator` | yes |  |
| `[].areas` | array of `people` \| `doors` \| `events` | no | The areas the key is limited to; absent: every area its role allows. |
| `[].expires` | string (date-time) | no |  |
| `[].allowed_addresses` | array of string | no | Addresses or networks the key may be used from; absent: anywhere. |
| `[].enabled` | boolean | yes |  |
| `[].state` | `active` \| `disabled` \| `expired` \| `revoked` | yes |  |
| `[].created` | string (date-time) | yes |  |
| `[].created_by` | string | yes | The operator who made it (or local). |
| `[].last_used` | string (date-time) | no |  |
| `[].last_used_from` | string | no | The address it was last used from (written at most once a minute). |
| `[].revoked` | string (date-time) | no |  |
| `[].revoked_by` | string | no |  |

Errors: `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /app-keys`

**Make an application key**

A key for one outside program. The answer holds the key: copy it now, it is not shown again (sent with Cache-Control: no-store). Recorded as an app_key event.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `name` | string | yes | 2 to 64 letters, digits, spaces, dots, dashes, underscores or brackets; unique, also among revoked keys. |
| `role` | `viewer` \| `operator` | no | Default viewer. admin is refused (400). |
| `areas` | array of `people` \| `doors` \| `events` | no |  |
| `expires` | string (date-time) | no | After this the key stops working. Must be in the future. |
| `allowed_addresses` | array of string | no | Addresses or networks (192.0.2.10, 10.20.0.0/16); no host names. |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/app-keys" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Front door", "role": "viewer", "areas": ["people"], "expires": "2026-11-27T14:03:22Z", "allowed_addresses": ["string"]}'
```

Answer `201`:

```json
{
  "key": "string",
  "note": "Checked the door",
  "key_id": "AbCdEfGh",
  "name": "Front door",
  "role": "viewer",
  "areas": [
    "people"
  ],
  "expires": "2026-11-27T14:03:22Z",
  "allowed_addresses": [
    "string"
  ]
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `key` | string | yes | The key. Shown once; the ACU keeps only a hash. |
| `note` | string | yes |  |
| `key_id` | string | yes | The public part of the key: hpsp_ak_<key_id>_... |
| `name` | string | yes |  |
| `role` | `viewer` \| `operator` | yes |  |
| `areas` | array of `people` \| `doors` \| `events` | no |  |
| `expires` | string (date-time) | no |  |
| `allowed_addresses` | array of string | no |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /app-keys/{id}`

**Disable or enable an application key**

Disabling takes effect at once and closes the key's open event streams. A revoked key cannot be enabled (409).

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | string | yes | The key's key_id (16 hex digits). |

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `enabled` | boolean | yes |  |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/app-keys/1" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"enabled": true}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `404` not found; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `DELETE /app-keys/{id}`

**Revoke an application key**

For good: the key stops working at once, its open event streams close, its hash is wiped. Its name stays in the list and the records.

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | string | yes | The key's key_id (16 hex digits). |

```bash
curl -X DELETE "https://acu.example.com:7580/api/v1/app-keys/1" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `204`:

(no body)

Errors: `401` not signed in; `403` role too low; `404` not found; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---
