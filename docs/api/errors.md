# Errors and request limits

## The error answer

A refused request has an HTTP status in the 400s (or 503) and a JSON body:

```json
{ "error": "no such door" }
```

`error` is a sentence for a person. Show it, log it, but **do not parse it**: the wording may be improved. Decide what to do from the **status code**. A few errors also carry a short `code` that a program may rely on:

| `code` | Status | Meaning |
|---|---|---|
| `door_uses_device` | 409 | `DELETE /devices/{id}`: a door still uses the board. |
| `board_offline_with_list` | 409 | `DELETE /devices/{id}` or `DELETE /doors/{id}`: a board is cut off and holds an offline list. |

(The phone page's own calls answer `{"result": "refused", "reason": "..."}` instead; they are not part of the public API.)

## Status codes

| Status | Means | What to do |
|---|---|---|
| `200`, `201`, `202`, `204` | Done. `201` made something (its id is in the body); `202` was accepted and is carried out by a board a little later; `204` has no body. | |
| `400` | The request is wrong: a field is missing, has the wrong type or is out of range, the body is not valid JSON, a path id is not a number. The `error` says which. | Fix the request. Do not repeat it unchanged. |
| `401` | No token, a wrong or expired token, or wrong sign-in details. | Sign in again (`POST /login`). |
| `403` | Your role is too low, **or** you must change your password first (`change your password first (PUT me/password)`), **or** a reverse proxy in front of the ACU refused the request (see [REVERSE-PROXY](../REVERSE-PROXY.md), written for site administrators). | Use a token with a higher role; change the password; ask the administrator. |
| `404` | No such door, person, card, ... (`no such door`). An address that does not exist answers `404` with no body; a wrong method answers `405` with no body and an `Allow` header. | Check the id. |
| `409` | The request is fine but cannot be done now: the thing is in use (a schedule used by a level), already exists (`that already exists`), refers to something that does not exist, a board is offline, a door is in lock-down, **or this ACU is on standby** (`this ACU is on standby; make changes on the active one (NAME)`). | Read the `error`. Do not repeat blindly. |
| `413` | The body is larger than the limit. | Send less. |
| `429` | Too many requests, too many wrong sign-ins, or too many open event streams. `Retry-After` says how many seconds to wait. | Wait that long, then try again. |
| `500` | A fault in the ACU. The body is not guaranteed to be JSON. | Report it, with the time. |
| `503` | The ACU cannot reach its database (`the database cannot be reached`), or 100 event streams are open. `Retry-After` is given for the second. | Try again later. |

## Request limits

The ACU protects itself, and the site, from a program that asks too fast or guesses passwords. The limits are set by the site's administrator when the ACU starts; these are the **defaults**.

| Limit | Default | Answer |
|---|---|---|
| Requests by a signed-in operator | 1,200 a minute, with a short burst allowed | `429`, `Retry-After` |
| Requests by someone **not** signed in, counted by address | 60 a minute | `429`, `Retry-After` |
| Wrong sign-ins from one address | 10 in 15 minutes | `429`, `Retry-After` (even for the right password) |
| Wrong passwords for one account | 5 in a row lock the account for 5 minutes for a new address (an address it signed in from in the last 30 days is not locked out) | `401`, the same answer as a wrong password; the administrator is told by an alarm |
| Size of a request body | 1 MB (a CSV import: 16 MB) | `413` |
| Open event streams | 100 in all, 10 from one address | `429` (per address) or `503` (all in use), `Retry-After` |

The ACU's own local token (used on the ACU's computer) is not limited.

What to do:

- **Honour `Retry-After`.** It is a whole number of seconds. Wait at least that long. Do not retry in a tight loop.
- **Do not poll.** To follow what happens, open the [event stream](events.md). A program that polls `GET /status` once every 10 seconds is far inside the limit; one that polls `GET /people` ten times a second is not.
- **Reuse your token.** Sign in once, keep the token, and sign in again only on a `401`. Signing in for every request counts against the sign-in limits.
- **Batch.** `POST /import/people` takes a whole file of people and cards in one request; `POST /people/{id}/cards/range` adds a run of card numbers.

A refused request is not written to the site's record of changes; it is counted in the event log as `api_refused` (a summary once a minute during a burst), so the administrator can see it.

If the site puts a reverse proxy in front of the ACU, "address" means the client's address as the proxy reports it. Several of your programs behind one outward address share the unsigned and sign-in limits; give each its own account so that the signed-in limit is counted for each.
