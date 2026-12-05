<!-- Made by tools/gen_api_reference.py from docs/api/openapi.json. Do not edit by hand. -->

# People and cards

People, their details, photos, cards, PINs, card formats and CSV import.

Every request needs `Authorization: Bearer <token>` unless the operation says it does not (see the [developer guide](../README.md)). The host, port and token in the examples are placeholders. A refused request answers `{"error": "..."}`; see [errors](../errors.md).

| Operation | Needs | What it does |
|---|---|---|
| [`GET /people`](#get-people) | viewer | List people with their cards |
| [`POST /people`](#post-people) | operator | Add a person |
| [`GET /people/details`](#get-peopledetails) | viewer | List every person's details |
| [`GET /people/{id}`](#get-peopleid) | viewer | One person's details |
| [`PUT /people/{id}`](#put-peopleid) | operator | Change a person's details |
| [`DELETE /people/{id}`](#delete-peopleid) | operator | Remove a person |
| [`PUT /people/{id}/enabled`](#put-peopleidenabled) | operator | Enable or disable a person |
| [`PUT /people/{id}/pin`](#put-peopleidpin) | operator | Set or remove a person's PIN |
| [`PUT /people/{id}/passback-exempt`](#put-peopleidpassback-exempt) | operator | Exempt a person from anti-passback |
| [`GET /people/{id}/photo`](#get-peopleidphoto) | viewer | Read a person's photo |
| [`PUT /people/{id}/photo`](#put-peopleidphoto) | operator | Set a person's photo |
| [`DELETE /people/{id}/photo`](#delete-peopleidphoto) | operator | Remove a person's photo |
| [`POST /people/{id}/cards`](#post-peopleidcards) | operator | Add a card or PIN to a person |
| [`POST /people/{id}/cards/range`](#post-peopleidcardsrange) | operator | Add a run of card ids |
| [`PUT /people/{id}/levels/{level}`](#put-peopleidlevelslevel) | operator | Give a person an access level |
| [`DELETE /people/{id}/levels/{level}`](#delete-peopleidlevelslevel) | operator | Take an access level from a person |
| [`PUT /cards/{id}/status`](#put-cardsidstatus) | operator | Set a card's status |
| [`PUT /cards/{id}/validity`](#put-cardsidvalidity) | operator | Set a card's valid-from and valid-until |
| [`PUT /cards/{id}/enabled`](#put-cardsidenabled) | operator | Enable or disable a card |
| [`PUT /cards/{id}/role`](#put-cardsidrole) | operator | Set a card's role |
| [`PUT /cards/{id}/label`](#put-cardsidlabel) | operator | Name a card or phone |
| [`DELETE /cards/{id}`](#delete-cardsid) | operator | Remove a card |
| [`GET /formats`](#get-formats) | viewer | List card formats |
| [`POST /formats`](#post-formats) | admin | Add a card format |
| [`DELETE /formats/{id}`](#delete-formatsid) | admin | Remove a card format |
| [`POST /import/people`](#post-importpeople) | operator | Import people and cards from CSV |
| [`POST /import/people/check`](#post-importpeoplecheck) | operator | Try a CSV import and undo it |

## `GET /people`

**List people with their cards**

No paging: all people. Use /people/{id} for one person's details.

Role needed: **viewer**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

```bash
curl "https://acu.example.com:7580/api/v1/people" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
[
  {
    "person_id": 12,
    "name": "Ada Example",
    "enabled": true,
    "valid_from": "2026-11-27T14:03:22Z",
    "valid_until": "2026-11-27T14:03:22Z",
    "level_ids": [
      1
    ],
    "has_pin": true,
    "passback_exempt": true,
    "cards": [
      {
        "card_id": 1,
        "kind": "bits",
        "bits": 26,
        "raw_hex": "0a1b2c3d",
        "id": "A1B2C3",
        "facility": 142,
        "card": 4242,
        "enabled": true,
        "label": "Main badge",
        "role": "normal",
        "status": "active",
        "valid_from": "2026-11-27T14:03:22Z",
        "valid_until": "2026-11-27T14:03:22Z",
        "bits_known": true,
        "seen_bits": 1,
        "phone": true,
        "synced": true,
        "last_used": "2026-11-27T14:03:22Z"
      }
    ]
  }
]
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `[].person_id` | integer (int64) | yes |  |
| `[].name` | string | yes |  |
| `[].enabled` | boolean | yes |  |
| `[].valid_from` | string (date-time) | no |  |
| `[].valid_until` | string (date-time) | no |  |
| `[].level_ids` | array of integer (int64) | yes | Access levels the person holds. |
| `[].has_pin` | boolean | yes |  |
| `[].passback_exempt` | boolean | yes |  |
| `[].cards` | array of object | yes |  |
| `[].cards.card_id` | integer (int64) | yes | The record's number (used in /cards/{id}). |
| `[].cards.kind` | string | yes | bits, id, pin or phone. |
| `[].cards.bits` | integer (int32) | no |  |
| `[].cards.raw_hex` | string | no |  |
| `[].cards.id` | string | no | The card's own id text. |
| `[].cards.facility` | integer (int32) | no |  |
| `[].cards.card` | integer (int32) | no |  |
| `[].cards.enabled` | boolean | yes |  |
| `[].cards.label` | string | no |  |
| `[].cards.role` | `normal` \| `lockdown_set` \| `lockdown_clear` \| `enrol_add` \| `enrol_remove` | yes | lockdown_set is a panic card; lockdown_clear a reset card; enrol_add and enrol_remove are programming cards. |
| `[].cards.status` | `active` \| `inactive` \| `lost` \| `stolen` \| `destroyed` \| `expired` \| `suspended` | yes |  |
| `[].cards.valid_from` | string (date-time) | no |  |
| `[].cards.valid_until` | string (date-time) | no |  |
| `[].cards.bits_known` | boolean | yes | Can it go on a signed offline list. |
| `[].cards.seen_bits` | integer (int32) | no |  |
| `[].cards.phone` | boolean | no | True for a phone; its name is the label. |
| `[].cards.synced` | boolean | no | A phone whose passkey may be synced to other devices. |
| `[].cards.last_used` | string (date-time) | no |  |

Errors: `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /people`

**Add a person**

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `name` | string | yes |  |
| `valid_from` | string (date-time) | no |  |
| `valid_until` | string (date-time) | no |  |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/people" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Ada Example", "valid_from": "2026-11-27T14:03:22Z", "valid_until": "2026-11-27T14:03:22Z"}'
```

Answer `201`:

```json
{
  "person_id": 12
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `person_id` | integer (int64) | yes |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `GET /people/details`

**List every person's details**

Role needed: **viewer**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

```bash
curl "https://acu.example.com:7580/api/v1/people/details" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
[
  {
    "person_id": 12,
    "name": "Ada Example",
    "enabled": true,
    "first_name": "Ada",
    "last_name": "Example",
    "email": "ada@example.com",
    "phone": "+1 555 0100",
    "mobile": "+1 555 0101",
    "company": "Example Ltd",
    "department": "Facilities",
    "title": "Technician",
    "address": "1 Example Street",
    "notes": "Works weekdays",
    "custom": {
      "example": "value"
    },
    "notify_on_use": true,
    "has_photo": true
  }
]
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `[].person_id` | integer (int64) | yes |  |
| `[].name` | string | yes |  |
| `[].enabled` | boolean | yes |  |
| `[].first_name` | string | yes |  |
| `[].last_name` | string | yes |  |
| `[].email` | string | yes |  |
| `[].phone` | string | yes |  |
| `[].mobile` | string | yes |  |
| `[].company` | string | yes |  |
| `[].department` | string | yes |  |
| `[].title` | string | yes |  |
| `[].address` | string | yes |  |
| `[].notes` | string | yes | These text fields are empty strings when not set. |
| `[].custom` | object (a map) | yes | Custom fields by their label (see custom-fields). |
| `[].notify_on_use` | boolean | yes |  |
| `[].has_photo` | boolean | yes |  |

Errors: `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `GET /people/{id}`

**One person's details**

Role needed: **viewer**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

```bash
curl "https://acu.example.com:7580/api/v1/people/12" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
{
  "person_id": 12,
  "name": "Ada Example",
  "enabled": true,
  "first_name": "Ada",
  "last_name": "Example",
  "email": "ada@example.com",
  "phone": "+1 555 0100",
  "mobile": "+1 555 0101",
  "company": "Example Ltd",
  "department": "Facilities",
  "title": "Technician",
  "address": "1 Example Street",
  "notes": "Works weekdays",
  "custom": {
    "example": "value"
  },
  "notify_on_use": true,
  "has_photo": true
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `person_id` | integer (int64) | yes |  |
| `name` | string | yes |  |
| `enabled` | boolean | yes |  |
| `first_name` | string | yes |  |
| `last_name` | string | yes |  |
| `email` | string | yes |  |
| `phone` | string | yes |  |
| `mobile` | string | yes |  |
| `company` | string | yes |  |
| `department` | string | yes |  |
| `title` | string | yes |  |
| `address` | string | yes |  |
| `notes` | string | yes | These text fields are empty strings when not set. |
| `custom` | object (a map) | yes | Custom fields by their label (see custom-fields). |
| `notify_on_use` | boolean | yes |  |
| `has_photo` | boolean | yes |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `404` not found; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /people/{id}`

**Change a person's details**

Only the fields given are changed.

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

Request body (`application/json`): Only the fields given are changed.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `name` | string | no |  |
| `first_name` | string | no |  |
| `last_name` | string | no |  |
| `email` | string | no |  |
| `phone` | string | no |  |
| `mobile` | string | no |  |
| `company` | string | no |  |
| `department` | string | no |  |
| `title` | string | no |  |
| `address` | string | no |  |
| `notes` | string | no |  |
| `custom` | object (a map) | no |  |
| `notify_on_use` | boolean | no |  |
| `valid_from` | string (date-time) | no |  |
| `valid_until` | string (date-time) | no |  |
| `clear_validity` | boolean | no | Remove both dates. |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/people/12" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Ada Example", "first_name": "Ada", "last_name": "Example", "email": "ada@example.com", "phone": "+1 555 0100", "mobile": "+1 555 0101", "company": "Example Ltd", "department": "Facilities", "title": "Technician", "address": "1 Example Street", "notes": "Works weekdays", "custom": {"example": "value"}, "notify_on_use": true, "valid_from": "2026-11-27T14:03:22Z", "valid_until": "2026-11-27T14:03:22Z", "clear_validity": true}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `404` not found; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `DELETE /people/{id}`

**Remove a person**

Their cards go too.

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

```bash
curl -X DELETE "https://acu.example.com:7580/api/v1/people/12" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /people/{id}/enabled`

**Enable or disable a person**

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `enabled` | boolean | yes |  |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/people/12/enabled" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"enabled": true}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /people/{id}/pin`

**Set or remove a person's PIN**

The PIN for card-plus-PIN doors. It is never shown again.

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `pin` | string or null | yes | null or an empty string removes the PIN. |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/people/12/pin" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"pin": "4821"}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /people/{id}/passback-exempt`

**Exempt a person from anti-passback**

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `exempt` | boolean | yes |  |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/people/12/passback-exempt" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"exempt": true}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `GET /people/{id}/photo`

**Read a person's photo**

Role needed: **viewer**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

```bash
curl "https://acu.example.com:7580/api/v1/people/12/photo" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
(a file: image/jpeg)
```

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `404` not found; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /people/{id}/photo`

**Set a person's photo**

The picture is the request body: JPEG or PNG, up to 512 KB.

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

Request body (`image/jpeg`): A JPEG or PNG picture.

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/people/12/photo" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: image/jpeg" \
  --data-binary @picture.png
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `DELETE /people/{id}/photo`

**Remove a person's photo**

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

```bash
curl -X DELETE "https://acu.example.com:7580/api/v1/people/12/photo" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /people/{id}/cards`

**Add a card or PIN to a person**

Name the card one way: `facility` and `card` (26-bit), or `bits` and `raw_hex`, or `card_id`, or `pin` (a PIN-only credential).

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

Request body (`application/json`): Give exactly one way to name the card: facility and card (26-bit), or bits and raw_hex, or card_id, or pin.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `facility` | integer (int32) | no |  |
| `card` | integer (int32) | no |  |
| `bits` | integer (int32) | no |  |
| `raw_hex` | string | no |  |
| `card_id` | string | no | The card's own id text (ID cards). |
| `pin` | string | no | Make a PIN-only credential. |
| `label` | string | no |  |
| `role` | `normal` \| `lockdown_set` \| `lockdown_clear` \| `enrol_add` \| `enrol_remove` | no | lockdown_set is a panic card; lockdown_clear a reset card; enrol_add and enrol_remove are programming cards. |
| `status` | `active` \| `inactive` \| `lost` \| `stolen` \| `destroyed` \| `expired` \| `suspended` | no |  |
| `valid_from` | string (date-time) | no |  |
| `valid_until` | string (date-time) | no |  |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/people/12/cards" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"facility": 142, "card": 4242, "bits": 26, "raw_hex": "0a1b2c3d", "card_id": "1", "pin": "4821", "label": "Main badge", "role": "normal", "status": "active", "valid_from": "2026-11-27T14:03:22Z", "valid_until": "2026-11-27T14:03:22Z"}'
```

Answer `201`:

```json
{
  "card_id": 1
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `card_id` | integer (int64) | yes |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /people/{id}/cards/range`

**Add a run of card ids**

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

Request body (`application/json`): Card ids first to last.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `first` | integer (int64) | yes |  |
| `last` | integer (int64) | yes |  |
| `pad_digits` | integer (int32) | no |  |
| `status` | `active` \| `inactive` \| `lost` \| `stolen` \| `destroyed` \| `expired` \| `suspended` | no |  |
| `valid_until` | string (date-time) | no |  |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/people/12/cards/range" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"first": 5000, "last": 5099, "pad_digits": 1, "status": "active", "valid_until": "2026-11-27T14:03:22Z"}'
```

Answer `200`:

```json
{
  "added": 1,
  "skipped": 0
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `added` | integer (int32) | yes |  |
| `skipped` | integer (int32) | yes |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /people/{id}/levels/{level}`

**Give a person an access level**

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |
| `level` | path | integer (int64) | yes | The access level's id. |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/people/12/levels/1" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `404` not found; `409` cannot be done now; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `DELETE /people/{id}/levels/{level}`

**Take an access level from a person**

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |
| `level` | path | integer (int64) | yes | The access level's id. |

```bash
curl -X DELETE "https://acu.example.com:7580/api/v1/people/12/levels/1" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /cards/{id}/status`

**Set a card's status**

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `status` | `active` \| `inactive` \| `lost` \| `stolen` \| `destroyed` \| `expired` \| `suspended` | yes |  |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/cards/12/status" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"status": "active"}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /cards/{id}/validity`

**Set a card's valid-from and valid-until**

null clears a date.

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `valid_from` | string (date-time) or null | no |  |
| `valid_until` | string (date-time) or null | no |  |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/cards/12/validity" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"valid_from": "2026-11-27T14:03:22Z", "valid_until": "2026-11-27T14:03:22Z"}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /cards/{id}/enabled`

**Enable or disable a card**

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `enabled` | boolean | yes |  |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/cards/12/enabled" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"enabled": true}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /cards/{id}/role`

**Set a card's role**

normal, lockdown_set (panic card), lockdown_clear, enrol_add, enrol_remove.

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `role` | `normal` \| `lockdown_set` \| `lockdown_clear` \| `enrol_add` \| `enrol_remove` | yes | lockdown_set is a panic card; lockdown_clear a reset card; enrol_add and enrol_remove are programming cards. |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/cards/12/role" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"role": "normal"}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `PUT /cards/{id}/label`

**Name a card or phone**

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `label` | string or null | yes |  |

```bash
curl -X PUT "https://acu.example.com:7580/api/v1/cards/12/label" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"label": "Main badge"}'
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `DELETE /cards/{id}`

**Remove a card**

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

```bash
curl -X DELETE "https://acu.example.com:7580/api/v1/cards/12" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `GET /formats`

**List card formats**

Role needed: **viewer**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

```bash
curl "https://acu.example.com:7580/api/v1/formats" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `200`:

```json
[
  {
    "format_id": 1,
    "name": "HID 37-bit",
    "kind": "wiegand",
    "bits": 26,
    "facility_start": 1,
    "facility_bits": 1,
    "facility_digits": 1,
    "card_start": 1,
    "card_bits": 1,
    "card_digits": 1,
    "strip_leading_zeros": true,
    "reader_device_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000002"
  }
]
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `[].format_id` | integer (int64) | yes |  |
| `[].name` | string | yes |  |
| `[].kind` | `wiegand` \| `alpha` \| `aba` | yes |  |
| `[].bits` | integer (int32) | yes |  |
| `[].facility_start` | integer (int32) | yes |  |
| `[].facility_bits` | integer (int32) | yes |  |
| `[].facility_digits` | integer (int32) | yes |  |
| `[].card_start` | integer (int32) | yes |  |
| `[].card_bits` | integer (int32) | yes |  |
| `[].card_digits` | integer (int32) | yes |  |
| `[].strip_leading_zeros` | boolean | yes |  |
| `[].reader_device_id` | string (uuid) | no | A format for one board only; absent means every board. |

Errors: `401` not signed in; `403` role too low; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /formats`

**Add a card format**

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

Request body (`application/json`).

| Field | Type | Required | Meaning |
|---|---|---|---|
| `name` | string | yes |  |
| `kind` | `wiegand` \| `alpha` \| `aba` | yes |  |
| `bits` | integer (int32) | yes |  |
| `facility_start` | integer (int32) | no |  |
| `facility_bits` | integer (int32) | no |  |
| `facility_digits` | integer (int32) | no |  |
| `card_start` | integer (int32) | no |  |
| `card_bits` | integer (int32) | no |  |
| `card_digits` | integer (int32) | no |  |
| `strip_leading_zeros` | boolean | no |  |
| `reader_device_id` | string (uuid) | no |  |

```bash
curl -X POST "https://acu.example.com:7580/api/v1/formats" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "HID 37-bit", "kind": "wiegand", "bits": 26, "facility_start": 1, "facility_bits": 1, "facility_digits": 1, "card_start": 1, "card_bits": 1, "card_digits": 1, "strip_leading_zeros": true, "reader_device_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000002"}'
```

Answer `201`:

```json
{
  "format_id": 1
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `format_id` | integer (int64) | yes |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `DELETE /formats/{id}`

**Remove a card format**

Role needed: **admin**.

Application key: **no** (operators only; see [application keys](../APPLICATION-KEYS.md)).

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `id` | path | integer (int64) | yes | The identifier. |

```bash
curl -X DELETE "https://acu.example.com:7580/api/v1/formats/1" \
  -H "Authorization: Bearer $TOKEN"
```

Answer `204`:

(no body)

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /import/people`

**Import people and cards from CSV**

The body is the CSV text (UTF-8), up to 16 MB. Every line is taken or left out and named in `problems`.

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `level_id` | query | integer (int64) | no | Give every imported person this access level. |

Request body (`text/csv`): CSV text with a header line.

```bash
curl -X POST "https://acu.example.com:7580/api/v1/import/people" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: text/csv" \
  --data-binary $'name,id\nOllie One,900001\nPat Two,900002\n'
```

Answer `200`:

```json
{
  "people": 2,
  "cards": 24,
  "rows_skipped": 0,
  "problems": [
    "[]"
  ]
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `people` | integer (int32) | yes |  |
| `cards` | integer (int32) | yes |  |
| `rows_skipped` | integer (int32) | yes |  |
| `problems` | array of string | yes | One line of text for each row left out, and why. |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---

## `POST /import/people/check`

**Try a CSV import and undo it**

The same as import, rolled back: each line as it would be imported, or its problem.

Role needed: **operator**.

Application key: **yes**, with the role; a key limited to areas needs `people`.

| Parameter | In | Type | Required | Meaning |
|---|---|---|---|---|
| `level_id` | query | integer (int64) | no | As for import. |

Request body (`text/csv`): CSV text with a header line.

```bash
curl -X POST "https://acu.example.com:7580/api/v1/import/people/check" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: text/csv" \
  --data-binary $'name,id\nOllie One,900001\nPat Two,900002\n'
```

Answer `200`:

```json
{
  "people": 2,
  "cards": 24,
  "rows_skipped": 0,
  "problems": [
    "[]"
  ],
  "lines": [
    {
      "line": 2,
      "name": "Ollie One",
      "cards": [
        "24"
      ],
      "level": "string",
      "status": "active",
      "expires": "2026-11-27T14:03:22Z",
      "pin": true,
      "problem": "string"
    }
  ]
}
```

| Field | Type | Always present | Meaning |
|---|---|---|---|
| `people` | integer (int32) | yes |  |
| `cards` | integer (int32) | yes |  |
| `rows_skipped` | integer (int32) | yes |  |
| `problems` | array of string | yes | One line of text for each row left out, and why. |
| `lines` | array of object | yes | At most 5000 lines. |
| `lines[].line` | integer (int32) | yes |  |
| `lines[].name` | string | yes |  |
| `lines[].cards` | array of string | yes |  |
| `lines[].level` | string | no |  |
| `lines[].status` | string | yes |  |
| `lines[].expires` | string (date-time) | no |  |
| `lines[].pin` | boolean | yes |  |
| `lines[].problem` | string | no |  |

Errors: `400` bad request (a field is missing or wrong); `401` not signed in; `403` role too low; `409` cannot be done now; `413` body too large; `429` too many requests (see `Retry-After`); `503` ACU or database unavailable. See [errors](../errors.md).

---
