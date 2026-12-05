# A worked integration: a visitor badge

A visitor system wants to do this:

1. When a visitor is registered, make a **person** in the ACU, give them a **card** and an **access level** that opens the lobby.
2. Know when the visitor's card **is used**, to mark them arrived.
3. When the visit ends, take the access away.

The steps use `curl` for the requests and a few lines of JavaScript for the stream. The host, the user name and the password are placeholders. Replace `$TOKEN` with the token from step 0.

Ask the site's administrator for: the ACU's address, an account for your application with the **operator** role (it adds people, cards and levels; it does not need to set up doors), and the id of the access level that opens the lobby (or make one: step 1).

## 0. Sign in once

```bash
curl -X POST https://acu.example.com:7580/api/v1/login \
  -H "Content-Type: application/json" \
  -d '{"username": "visitor-system", "password": "the-password-you-were-given"}'
```

```json
{ "token": "e582e1be...", "username": "visitor-system", "role": "operator", "must_change_password": true }
```

If `must_change_password` is true, change the password first (`PUT /me/password`). Keep the token; use it until you get a `401`, then sign in again.

## 1. An access level for visitors (once, not for each visitor)

A person opens a door because of an **access level**, which lists doors and, for each, when. Read the levels the site has:

```bash
curl https://acu.example.com:7580/api/v1/levels -H "Authorization: Bearer $TOKEN"
```

```json
[ { "level_id": 1, "name": "Visitors", "works_offline": false, "open_from_anywhere": false,
    "doors": [ { "door_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000001" } ] } ]
```

Remember the `level_id`. (Making a level, `POST /levels`, needs the `operator` role; it lists doors by their `door_id` from `GET /doors`.)

## 2. Make the person

```bash
curl -X POST https://acu.example.com:7580/api/v1/people \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"name": "Grace Visitor", "valid_until": "2026-12-31T23:59:59Z"}'
```

```json
{ "person_id": 2 }
```

`valid_until` makes the person stop working by themselves at the end of the visit, even if your program never gets to clean up. Times are UTC.

## 3. Give them a card

A badge's number comes in two parts, the facility code and the card number (26-bit cards), or as a card id text. See `POST /people/{id}/cards` for every way.

```bash
curl -X POST https://acu.example.com:7580/api/v1/people/2/cards \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"facility": 142, "card": 5001, "label": "Visitor badge"}'
```

```json
{ "card_id": 2 }
```

## 4. Give them the access level

```bash
curl -X PUT https://acu.example.com:7580/api/v1/people/2/levels/1 \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `204 No Content`. The visitor's badge now opens the lobby door. Read it back to check:

```bash
curl https://acu.example.com:7580/api/v1/people -H "Authorization: Bearer $TOKEN"
```

The person has `"level_ids": [1]` and one card with `"facility": 142, "card": 5001`.

## 5. Watch for the card being used

Open the [event stream](events.md) and look for `access` events about that card:

```js
const ws = new WebSocket("wss://acu.example.com:7580/api/v1/events/stream", ["hpsp-token." + TOKEN]);

ws.onmessage = (message) => {
  const e = JSON.parse(message.data);
  if (e.kind !== "access") return;                         // ignore every other kind
  if (e.detail.facility !== 142 || e.detail.card !== 5001) return;  // not our badge
  if (e.result === "granted") {
    console.log("Grace arrived at", e.detail.door, "at", e.utc);
  } else {
    console.log("Grace was refused at", e.detail.door, "because", e.reason);
  }
};

ws.onclose = () => { /* wait, sign in again if needed, reconnect and catch up (see events.md) */ };
```

An `access` event with `result: "granted"` means the ACU let the card in. `person_id` in `detail` is the person's id, which is a better key than the card number if you keep the id from step 2. Compare `detail.person_id === 2`.

What can go wrong, and what the event says:

| `reason` | Meaning |
|---|---|
| `outside_schedule` | The level's schedule for this door does not allow now. |
| `not_yet_valid`, `expired` | The person's dates. |
| `credential_lost`, `credential_stolen`, ... | The card's status. |
| `no_access_to_door` | The person's levels do not list this door. |
| `anti_passback`, `area_full` | Anti-passback or an area limit. |

## 6. End the visit

Either take the level away, or turn the person off, or delete them. Taking the level away keeps their record and history:

```bash
curl -X DELETE https://acu.example.com:7580/api/v1/people/2/levels/1 -H "Authorization: Bearer $TOKEN"
```

To stop a lost badge at once, set its status (the badge stays on the person, but is refused with `credential_lost`):

```bash
curl -X PUT https://acu.example.com:7580/api/v1/cards/2/status \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{"status": "lost"}'
```

To remove the person and their cards: `DELETE /people/2`. Everything above answers `204`.

## Things to build in

- **Sign in again on `401`**, once, then repeat the request.
- **Honour `429` and `Retry-After`** ([errors](errors.md)).
- **Keep the ids** the ACU gives you (`person_id`, `card_id`) with your own record; they are the way to change or remove the person later.
- **Do not trust names**: two people can have the same name. Use ids.
- **Handle the stream breaking**: reconnect and catch up, as in [events](events.md).
- **Give the application only the role it needs.** This one needs `operator`; it does not need `admin`.

## What was run

On 27 Nov 2026 steps 0 to 4 and 6 were run with `curl` against an ACU on `127.0.0.1` with a throwaway database (no boards, so no doors). The stream was opened and a message read in the automated test of `openapi.json` against simulated boards (`HPSP_TEST_ONLY=openapi`); the JavaScript above was **not** run (no JavaScript runtime on the machine where this was written), and no real card reader was used.
