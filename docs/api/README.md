# Highpower Virtual ACU: management API

> **Preview: not the final version.** This is an early look at the management API of the Highpower Virtual ACU. Routes, fields and behavior may still change before version 1 is frozen, and nothing here is a product announcement. Please do not build a production system on it yet. Feedback is welcome: open an issue on this repository.
>
> Some pages mention files of the ACU's own source repository (`tools/`, `docs/api/released/`); that repository is not public yet.
>
> These documents are licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), like the other documents in this repository.

This is the guide for people who write programs that work with a Highpower Virtual ACU: a visitor system, a human-resources system, a dashboard, a script.

- [`openapi.json`](openapi.json) is the description a program can read (OpenAPI 3.1). It is the source for everything below.
- [`reference/`](reference/README.md) has one page for each area, with an example for every operation. These pages are made from `openapi.json`.
- This guide explains the parts a list of operations cannot: how to get started, roles, errors, limits, the live event stream, and a worked example.

| Page | What is in it |
|---|---|
| [This page](README.md) | What the API is, getting started, roles, formats |
| [errors.md](errors.md) | Error answers, request limits, what to do when refused |
| [events.md](events.md) | The live event stream and the event log: connecting, messages, every event kind, reconnecting |
| [example-integration.md](example-integration.md) | A short worked integration: add a person and a card, then watch for the card being used |
| [reference/](reference/README.md) | The reference, one page for each area |
| [APPLICATION-KEYS.md](APPLICATION-KEYS.md) | Application keys: the credential your program should have, for you and the site's admin |
| [STABILITY.md](STABILITY.md) | What `/api/v1` promises: what may change, what will not, and how a breaking change is made |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version of the API |

## What the API is, and is not

An ACU (access control unit) is the program that decides who may open which door. A site has one ACU (and, optionally, a standby ACU). Small networked boards at the doors connect to it and carry out its decisions.

The management API is how the **site is managed**: people, cards and PINs, doors, access levels, schedules, alarms, settings, operators, reports and the record of what happened.

It is **not**:

- a way to talk to boards or readers. The ACU does that itself; nothing in this API sends a command to a board except the ones that ask the ACU to (unlock a door, switch an output).
- an offline or "cloud" service. Each site runs its own ACU and its own API; there is no shared address for all sites.
- a card-reading interface. A card is read by a board, and the ACU decides. A program that wants to know that a card was used reads the [event stream](events.md).

## Getting started

### 1. The address

The API is at `/api/v1` on the ACU's management address, for example:

```
https://acu.example.com:7580/api/v1
```

The site decides the host, port and scheme; ask the site's administrator. By default an ACU listens for plain `http` on `127.0.0.1:7580`, which is that computer only. For other computers the administrator turns on `https`. Your application should use `https`; the ACU refuses plain `http` from any other computer.

All examples here use `https://acu.example.com:7580` and a token in `$TOKEN`. Put in your own.

### 2. https and the certificate

The ACU shows either a certificate the site gave it (from the site's own certificate authority, or a public one), or a certificate of its own, which no program trusts until you tell it to.

- If the site gave the ACU its own certificate, you need nothing special.
- If the ACU made its own certificate, the administrator gives you a copy of its public part (the file `api-cert.pem` in the ACU's data folder). Tell your program to trust **only that file**:

```bash
curl --cacert api-cert.pem https://acu.example.com:7580/api/v1/me -H "Authorization: Bearer $TOKEN"
```

Do not switch certificate checking off. The certificate's names are the ones the administrator chose; use one of those names in the address.

### 3. A credential

Every request, except signing in, carries a **bearer token**:

```
Authorization: Bearer <token>
```

There are two kinds, and both are issued by the site's administrator; there is no built-in account and no default password.

- **An application key: ask for this.** A long random key the administrator makes for your program alone, shown once. You send it on every request as it is; there is no sign-in, no password to change and no session to renew. It is `viewer` or `operator` (never `admin`), may be limited to areas (people, doors, events), to an expiry and to your program's addresses, and everything it does is recorded under your program's name. Tell the administrator what your program does so they can give it the least it needs. Details, for you and for the administrator: [APPLICATION-KEYS.md](APPLICATION-KEYS.md).

  ```bash
  curl https://acu.example.com:7580/api/v1/me -H "Authorization: Bearer $ACU_KEY"
  ```

  ```json
  { "username": "app:Visitor desk", "role": "operator", "must_change_password": false, "local_token": false, "application_key": true }
  ```

  A wrong, disabled, revoked or expired key answers `401`, exactly like no credential; your program should then stop and tell a person, not retry. Each operation in the [reference](reference/README.md) says whether a key may use it ("Application key"), and `openapi.json` gives it as `x-application-key-area` and in each operation's `security`.

- **An operator account**, for a person, or for a program that needs something a key may not do (an `admin` task). The administrator gives you a user name and a first password. You sign in:

```bash
curl -X POST https://acu.example.com:7580/api/v1/login \
  -H "Content-Type: application/json" \
  -d '{"username": "ada", "password": "a-long-passphrase-1"}'
```

```json
{
  "token": "e582e1befe8d0a4e16b23e219132ff4558efd7213667777433e9cca43f9ef9f5",
  "username": "ada",
  "role": "admin",
  "must_change_password": true
}
```

A first password is temporary. While `must_change_password` is true, every request except `GET /me`, `PUT /me/password` and `POST /logout` is refused with 403. Change it once (`PUT /me/password`; at least 12 characters, not containing the user name), and keep the new one secret.

Keep the token as secret as a password. A token stops working after **30 minutes without use**, or **12 hours** after sign-in at the most, or when you sign out (`POST /logout`), or when the ACU restarts, or when the account is disabled, removed or has its password reset. Then you get `401`: sign in again. A program should sign in again by itself when it gets a `401`. Do not put the token in an address (a URL) and do not write it to logs.

A key or a token: keep it as secret as a password, in a secret store or a file only your program's account can read. Keys start with `hpsp_ak_`, so a leaked one can be found by scanning; if one leaks, the administrator revokes it.

### 4. A first call

```bash
curl https://acu.example.com:7580/api/v1/status -H "Authorization: Bearer $TOKEN"
```

```json
{
  "devices_paired": 4,
  "devices_online": 4,
  "role": "active",
  "node": "acu-1",
  "doors": 4,
  "lockdown": false,
  "open_alarms": 0,
  "people": 120,
  "credentials": 120,
  "signer": { "reachable": true, "ecdsa_key": "software", "hybrid_only": true, "signed": 220, "refused": 0 },
  "database": { "events_queued": 0, "events_written": 5200, "state_revision": 120, "state_revision_in_database": 120 },
  "event_listeners": 1,
  "started_utc": "2026-11-27T08:00:00Z"
}
```

`status` is safe to call often. `GET /me` says who your token is and what role it has.

## Roles

Each operator has one role. Each operation needs a least role, shown in the reference and in `x-required-role` in `openapi.json`.

| Role | May |
|---|---|
| `viewer` | Read: people, doors, levels, alarms, events, reports. |
| `operator` | Also run the site: add people and cards, grant levels, unlock a door, change a door's mode, lock-down, acknowledge alarms, import. |
| `admin` | Also set the site up: boards, doors, card formats, links, elevators, areas, settings, operators, backups, the record of changes. |

Give your application the **least role that does its job**. A dashboard needs `viewer`; a system that adds people and cards needs `operator`.

A few things need `admin` even to read, because they hold secrets or the record of who did what: operators, the record of changes (`audit`), settings, backups.

A request that is refused for its role is `403` with a message such as `your role (viewer) may not do this; it needs operator`.

An **application key** has a role too, `viewer` or `operator`, never `admin`. A key limited to areas is also refused (`403`) outside them. Whatever its role, a key can never manage operators or keys, sign in or out, change a password, or use the phone page.

## Not part of the public API

Some routes exist but are **not promised** to outside applications. They are marked in `openapi.json` with `x-internal: true`, and in the reference pages "(not public)". They may change or go without notice. They are: the phone page's own calls (`/phone/...`), the standby machine's controls (`/cluster/release`, `/cluster/nodes/{id}/trust`, `/cluster/endpoints`) and `POST /backup`. Do not build on them.

## Formats

- **JSON** in and out. Send `Content-Type: application/json`. Names are `snake_case`.
- **Fields with no value are left out** of an answer; they are not sent as `null`. So `valid_until` is missing for a person with no end date. Treat a missing field as "none". In a request, leave a field out to leave it alone. Where `null` means something (for example `{"pin": null}` removes a PIN) the reference says so.
- **Unknown fields**: ignore fields you do not know. New fields may be added to answers. What may change is set out in [STABILITY.md](STABILITY.md).
- **Time**: moments are UTC in ISO 8601 with a `Z`, for example `2026-11-27T14:03:22.114Z`. Send the same form. The only exceptions are: holidays given as a range (`starts`, `ends`) and the times in a schedule (`HH:MM`) are in the **site's own time**, and the rows of a report are text in the site's time (`yyyy-MM-dd HH:mm`). `GET /settings/site` gives the site's time zone.
- **Identifiers**: doors, boards (devices), alarms and elevator floors have a **UUID** (`3f2c9a6e-7b1d-4c58-9e0a-000000000001`). People, cards, levels, schedules, holidays, areas, links, elevators, formats, operators and alarm recipients have a **whole number** (64-bit). Readers have a **site-wide number** (`1`, `2`, ...), given once and never reused; a reader may also have a name. Use ids as given; do not work them out.
- **Empty answers**: a change that has nothing to say answers `204 No Content` with no body.
- **Files**: a report can be asked for as CSV, Excel, Word or PDF; a person's photo is an image; a backup is a file. Those answers are not JSON.

### Paging and filtering

There is no paging. Lists such as `GET /people` and `GET /doors` answer all of them in one go. Where a list can grow without end it takes a limit:

| Operation | Filters |
|---|---|
| `GET /events` | `limit` (1 to 10000, default 100), `kind`. Newest first. |
| `GET /audit` | `limit` (1 to 10000, default 100). Newest first. |
| `GET /reports/activity` | `from`, `to`, `person_id`, `door_id`, `kind`, `result`, `limit` (up to 100000). Oldest first. |
| `GET /alarms` | `all=true` for acknowledged and restored alarms too. |

To follow what happens, use the [event stream](events.md); do not poll `GET /events`.

## A standby ACU

A site may have a second ACU on standby. A standby answers `GET` requests and sign-ins; any request that would change the site is refused with `409` and the name of the active machine. Your application should be given the address of the site (not of one machine), or be ready to try the other machine on a `409` that names it.

## Written for people, checked by tests

`openapi.json` is checked by a test against the running server: every route, method and required role must match, and answers from a running test server must have exactly the documented fields. The reference pages are made from `openapi.json` by `tools/gen_api_reference.py`, and CI fails if they differ. If a page and the server ever disagree, that is a bug; please report it. A second check (`tools/check_api_compat.py`) compares `openapi.json` with the description as last released and fails on any change that could break a program (see [STABILITY.md](STABILITY.md), section 8).

## Stability

**The API is not yet published.** Until it is, it may still change, and
each change is written in [CHANGELOG.md](CHANGELOG.md). From the day of
publication, in short: inside `/api/v1` nothing is removed and nothing changes meaning; new routes, new optional request fields, new answer fields and new event kinds may be added at any time, so **ignore what you do not know**. A breaking change comes only as a new `/api/v2` beside v1, announced in the documents and in `Deprecation` and `Sunset` headers, with at least 12 months to move. Security fixes come first and are listed as such. The full promise, and what it does not cover (internal routes, the web tool's files, the phone page, the board protocol), is in [STABILITY.md](STABILITY.md); every change is in [CHANGELOG.md](CHANGELOG.md).
