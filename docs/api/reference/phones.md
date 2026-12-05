<!-- Made by tools/gen_api_reference.py from docs/api/openapi.json. Do not edit by hand. -->

# Phones

Phones as credentials: the operator's side and the phone page's own calls.

Every request needs `Authorization: Bearer <token>` unless the operation says it does not (see the [developer guide](../README.md)). The host, port and token in the examples are placeholders. A refused request answers `{"error": "..."}`; see [errors](../errors.md).

| Operation | Needs | What it does |
|---|---|---|
| [`GET /phones`](#get-phones) | viewer | Can phones be used here |
| [`PUT /settings/phones`](#put-settingsphones) | admin | Does a phone count as card plus PIN |
| [`POST /people/{id}/phones`](#post-peopleidphones) | operator | Start enrolling a phone for a person |
| [`GET /doors/stickers`](#get-doorsstickers) | operator | Door sticker texts and links |
| [`POST /phone/enrol/start`](#post-phoneenrolstart) | none | Phone page: begin enrolling (not public) |
| [`POST /phone/enrol/finish`](#post-phoneenrolfinish) | none | Phone page: finish enrolling (not public) |
| [`POST /phone/challenge`](#post-phonechallenge) | none | Phone page: ask for a challenge (not public) |
| [`POST /phone/open`](#post-phoneopen) | none | Phone page: open a door (not public) |
| [`POST /phone/doors`](#post-phonedoors) | none | Phone page: the doors this person may choose (not public) |

## `GET /phones`

**Can phones be used here**

Role needed: **viewer**.

Application key: **yes**, a key with no area limit only.

```bash
curl "https://acu.example.com:7580/api/v1/phones" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
{
  "ready": true,
  "problem": "string",
  "rp_id": "acu.example.com",
  "origin": "https://acu.example.com:7580",
  "counts_as_card_and_pin": true
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `ready` | boolean | yes |  |
| `problem` | string | no | Why phones cannot be used here, when ready is false. |
| `rp_id` | string | no |  |
| `origin` | string | no |  |
| `counts_as_card_and_pin` | boolean | yes |  |

Errors: `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /settings/phones`

**Does a phone count as card plus PIN**

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `counts_as_card_and_pin` | boolean | yes |  |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/settings/phones" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"counts_as_card_and_pin": true}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /people/{id}/phones`

**Start enrolling a phone for a person**

A one-time link (15 minutes, one use). Shown once, never stored.

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/people/12/phones" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
{
  "link": "https://acu.example.com:7580/phone.html#code=482913",
  "code": "door_uses_device",
  "expires": "2026-11-27T14:03:22Z",
  "minutes": 15
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `link` | string | yes | The one-time link for the person's phone. Shown once, never stored. |
| `code` | string | yes |  |
| `expires` | string (date-time) | yes |  |
| `minutes` | integer (int32) | yes |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `GET /doors/stickers`

**Door sticker texts and links**

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `doors`.

```bash
curl "https://acu.example.com:7580/api/v1/doors/stickers" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
{
  "ready": true,
  "problem": "",
  "doors": [
    {
      "door_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000001",
      "name": "Front door",
      "sticker": "HP-DOOR-1",
      "link": "https://acu.example.com:7580/phone.html#code=482913"
    }
  ]
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `ready` | boolean | yes |  |
| `problem` | string | no |  |
| `doors` | array of object | yes |  |
| `doors[].door_id` | string (uuid) | yes |  |
| `doors[].name` | string | yes |  |
| `doors[].sticker` | string | yes |  |
| `doors[].link` | string | yes |  |

Errors: `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /phone/enrol/start`

**Phone page: begin enrolling**

**Not part of the public API.** The phone page's own call; there is no sign-in, the phone proves itself with its passkey inside the request. It is for the ACU's own phone page and not for other applications. Refusals carry a short code and nothing else; the answers are 400, 403, 405, 409 or 503 with {result: refused, reason}.

Role needed: **none (no sign-in)**.

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `code` | string | yes |  |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/phone/enrol/start" \
  -H "Content-Type: application/json" \
  -d '{"code": "door_uses_device"}'
```

Answer `200`:

```json
{
  "challenge_id": "c1d2e3f4",
  "challenge": "bXktY2hhbGxlbmdl",
  "rp_id": "acu.example.com",
  "rp_name": "Example site",
  "user_id": "dXNlcg",
  "user_name": "Ada Example",
  "timeout_ms": 60000
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `challenge_id` | string | yes |  |
| `challenge` | string | yes |  |
| `rp_id` | string | yes |  |
| `rp_name` | string | yes |  |
| `user_id` | string | yes |  |
| `user_name` | string | yes |  |
| `timeout_ms` | integer (int32) | yes |  |

Errors: `400` A refusal: bad_request; `403` A refusal: refused (for phone/open); `409` A refusal: refused; `429` A refusal: too_many: too many tries from this address; `503` A refusal: try_again; `413` body too large. See [errors](../errors.md).

---

## `POST /phone/enrol/finish`

**Phone page: finish enrolling**

**Not part of the public API.** The phone page's own call; there is no sign-in, the phone proves itself with its passkey inside the request. It is for the ACU's own phone page and not for other applications. Refusals carry a short code and nothing else; the answers are 400, 403, 405, 409 or 503 with {result: refused, reason}.

Role needed: **none (no sign-in)**.

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `code` | string | yes |  |
| `challenge_id` | string | yes |  |
| `client_data` | string | yes |  |
| `attestation` | string | yes |  |
| `phone_name` | string | no |  |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/phone/enrol/finish" \
  -H "Content-Type: application/json" \
  -d '{"code": "door_uses_device", "challenge_id": "c1d2e3f4", "client_data": "eyJ0eXBlIjoi...", "attestation": "o2NmbXRkbm9uZQ...", "phone_name": "Ada's phone"}'
```

Answer `200`:

```json
{
  "result": "enrolled",
  "key_id": "AbCdEfGh",
  "phone_name": "Ada's phone"
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `result` | `enrolled` | yes |  |
| `key_id` | string | yes |  |
| `phone_name` | string | yes |  |

Errors: `400` A refusal: bad_request; `403` A refusal: refused (for phone/open); `409` A refusal: refused; `429` A refusal: too_many: too many tries from this address; `503` A refusal: try_again; `413` body too large. See [errors](../errors.md).

---

## `POST /phone/challenge`

**Phone page: ask for a challenge**

**Not part of the public API.** The phone page's own call; there is no sign-in, the phone proves itself with its passkey inside the request. It is for the ACU's own phone page and not for other applications. Refusals carry a short code and nothing else; the answers are 400, 403, 405, 409 or 503 with {result: refused, reason}.

Role needed: **none (no sign-in)**.

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `key_id` | string | yes |  |
| `purpose` | `open` \| `doors` | yes |  |
| `sticker` | string | no |  |
| `door_id` | string (uuid) | no |  |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/phone/challenge" \
  -H "Content-Type: application/json" \
  -d '{"key_id": "AbCdEfGh", "purpose": "open", "sticker": "HP-DOOR-1", "door_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000001"}'
```

Answer `200`:

```json
{
  "challenge_id": "c1d2e3f4",
  "challenge": "bXktY2hhbGxlbmdl",
  "timeout_ms": 60000,
  "door": "string"
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `challenge_id` | string | yes |  |
| `challenge` | string | yes |  |
| `timeout_ms` | integer (int32) | yes |  |
| `door` | string | no |  |

Errors: `400` A refusal: bad_request; `403` A refusal: refused (for phone/open); `409` A refusal: refused; `429` A refusal: too_many: too many tries from this address; `503` A refusal: try_again; `413` body too large. See [errors](../errors.md).

---

## `POST /phone/open`

**Phone page: open a door**

**Not part of the public API.** The phone page's own call; there is no sign-in, the phone proves itself with its passkey inside the request. It is for the ACU's own phone page and not for other applications. Refusals carry a short code and nothing else; the answers are 400, 403, 405, 409 or 503 with {result: refused, reason}.

Role needed: **none (no sign-in)**.

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `key_id` | string | yes |  |
| `challenge_id` | string | yes |  |
| `client_data` | string | yes |  |
| `authenticator_data` | string | yes |  |
| `signature` | string | yes |  |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/phone/open" \
  -H "Content-Type: application/json" \
  -d '{"key_id": "AbCdEfGh", "challenge_id": "c1d2e3f4", "client_data": "eyJ0eXBlIjoi...", "authenticator_data": "SZYN5YgOjGh0...", "signature": "MEUCIQ..."}'
```

Answer `200`:

```json
{
  "result": "open",
  "door": "string"
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `result` | `open` | yes |  |
| `door` | string | yes |  |

Errors: `400` A refusal: bad_request; `403` A refusal: refused (for phone/open); `409` A refusal: refused; `429` A refusal: too_many: too many tries from this address; `503` A refusal: try_again; `413` body too large. See [errors](../errors.md).

---

## `POST /phone/doors`

**Phone page: the doors this person may choose**

**Not part of the public API.** The phone page's own call; there is no sign-in, the phone proves itself with its passkey inside the request. It is for the ACU's own phone page and not for other applications. Refusals carry a short code and nothing else; the answers are 400, 403, 405, 409 or 503 with {result: refused, reason}.

Role needed: **none (no sign-in)**.

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `key_id` | string | yes |  |
| `challenge_id` | string | yes |  |
| `client_data` | string | yes |  |
| `authenticator_data` | string | yes |  |
| `signature` | string | yes |  |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/phone/doors" \
  -H "Content-Type: application/json" \
  -d '{"key_id": "AbCdEfGh", "challenge_id": "c1d2e3f4", "client_data": "eyJ0eXBlIjoi...", "authenticator_data": "SZYN5YgOjGh0...", "signature": "MEUCIQ..."}'
```

Answer `200`:

```json
{
  "doors": [
    {
      "door_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000001",
      "name": "Front door"
    }
  ]
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `doors` | array of object | yes |  |
| `doors[].door_id` | string (uuid) | yes |  |
| `doors[].name` | string | yes |  |

Errors: `400` A refusal: bad_request; `403` A refusal: refused (for phone/open); `409` A refusal: refused; `429` A refusal: too_many: too many tries from this address; `503` A refusal: try_again; `413` body too large. See [errors](../errors.md).

---
