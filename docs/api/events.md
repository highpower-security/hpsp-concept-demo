# Events: the live stream and the event log

Everything that happens at the site is an **event**: a card is read, a door opens, a board goes offline, an alarm is raised, an operator unlocks a door. The ACU writes each event to its **event log** and also sends it to everyone who has the **event stream** open.

To follow the site, open the stream. To look back, read the log (`GET /events`) or a report (`GET /reports/activity`).

## Connecting to the stream

The stream is a **WebSocket** at:

```
wss://acu.example.com:7580/api/v1/events/stream
```

(`ws://` on a plain-http ACU.) Needs the `viewer` role or higher.

Give your token one of two ways:

- an `Authorization: Bearer <token>` header on the upgrade request (the way for a program), or
- the WebSocket **sub-protocol** `hpsp-token.<token>` (the way for a browser, which cannot set headers on a WebSocket). The ACU accepts the sub-protocol back, so the browser is happy. The token is in a header either way, never in the address.

Without a token the answer is `401`. A request that is not a WebSocket upgrade is `400` (`this address is a WebSocket`). Too many open streams: `429` or `503` with `Retry-After` (see [errors](errors.md)).

The token is checked when the stream opens. Open a new stream with a fresh token after a sign-in.

A browser or Node 22+ example (`TOKEN` from `POST /login`):

```js
const ws = new WebSocket("wss://acu.example.com:7580/api/v1/events/stream", ["hpsp-token." + TOKEN]);
ws.onmessage = (m) => {
  const event = JSON.parse(m.data);
  console.log(event.utc, event.kind, event.result, event.reason, event.detail);
};
ws.onclose = () => { /* reconnect: see below */ };
```

A command-line example, with `websocat`:

```bash
websocat -H "Authorization: Bearer $TOKEN" wss://acu.example.com:7580/api/v1/events/stream
```

## What a message looks like

Each message is one **text** frame holding one JSON object. Nothing you send to the ACU is used (it reads only to notice that you have closed).

```json
{
  "utc": "2026-11-27T14:03:22.114Z",
  "kind": "access",
  "door_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000001",
  "device_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000002",
  "reader_number": 1,
  "reader_name": "Lobby in",
  "result": "granted",
  "reason": "granted",
  "detail": {
    "door": "Front door", "reader": "Front board", "reader_cid": 0, "tech": "wiegand", "bits": 26,
    "raw_hex": "c7084900", "facility": 142, "card": 4242, "person_id": 12, "credential_id": 31, "who": "Ada Example"
  }
}
```

| Field | Meaning |
|---|---|
| `utc` | When it happened, UTC. |
| `kind` | What sort of event. See the table below. |
| `door_id` | The door it is about, if any. |
| `device_id` | The board it is about, if any. |
| `reader_number`, `reader_name` | The reader it is about, if any: its site-wide number and its name. |
| `result` | How it ended, for example `granted`, `denied`, `alarm`, `restored`. Meaning depends on `kind`. |
| `reason` | Why, a short code, for example `outside_schedule`. Meaning depends on `kind`. |
| `detail` | An object of further facts. Its keys depend on `kind` and **may grow**. A PIN, a password or a setup code is never in it. |

Fields with no value are left out. The same event in the log (`GET /events`) also has `event_id`, `person_id` and `credential_id` (the stream message has no `event_id`, see below).

**Ignore what you do not know.** New event kinds and new `detail` keys can appear. A program must skip a `kind` it does not know, not stop.

## The event kinds

Not every kind is useful to an application. The ones most often wanted are first.

| `kind` | When | `result` | `reason` | `detail` (main keys) |
|---|---|---|---|---|
| `access` | A card, PIN or phone was used at a reader and the ACU decided | `granted` or `denied` | `granted`, or why not: `unknown_credential`, `credential_disabled`, `credential_lost`, `credential_stolen` (and other card statuses), `credential_not_yet_valid`, `credential_expired`, `person_disabled`, `not_yet_valid`, `expired`, `no_access_to_door`, `outside_schedule`, `not_from_anywhere`, `lockdown`, `anti_passback`, `area_full`, `wrong_pin`, `card_required`, `stale_read`, `bad_read`, `no_door`, `lock_offline`, and others | `door`, `reader`, `reader_cid`, `tech` (wiegand, osdp, pin, phone), `bits`, `raw_hex`, `facility`, `card`, `person_id`, `credential_id`, `who` (the person's name, or "unknown card") |
| `offline_access` | A card was used at a board that had lost the ACU, and the board reports it afterwards | `granted` or `denied` | | `door`, `reader`, `bits`, `raw_hex`, and when it happened |
| `operator_unlock` | An operator or program unlocked a door by the API | `sent` or `denied` | a code if denied | `door`, `duration_ms`, `by` (the operator's user name, or the application key's name), `by_kind` (`operator`, `local` or `application`) |
| `door_forced` | A door was opened without being unlocked | `alarm`, `restored` | | `door` |
| `door_held` | A door was held open too long | `alarm`, `restored` | | `door`, `seconds` |
| `lock_state` | A lock changed state | the state | the cause | `door` |
| `door_mode` | A door's mode changed | `normal`, `passage`, `lockdown` (or `refused`) | who: `operator <name>`, `application <key name>`, or what did it | `door` |
| `door_schedule` | A schedule locked or unlocked a door | `unlocked`, `locked` | the cause | `door` |
| `lockdown` | The site-wide lock-down went on or off | `on`, `off` | `operator`, `application`, or what did it | `who` (the operator's or the application key's name) |
| `panic_card` | A panic or reset card was used | `lockdown_on`, `lockdown_off` | | the card's details |
| `alarm` | An alarm was raised, acknowledged, cleared or restored | `raised`, `acknowledged`, `cleared`, `restored` | the alarm kind | `alarm_id`, `source`, `open`, `acknowledged_by` |
| `input` | A board's input changed | the state | its role | `name`, `cid`, `supervision` |
| `output` | A board's output was switched | `on`, `off`, `timed`... | | `name`, `cid`, `duration_ms` |
| `device_online`, `device_offline` | A board connected or was lost | | | `name`, `address` |
| `device_removed`, `door_removed` | A board or door was removed | | | `name`, `by` |
| `keypad_lockout`, `reader_lockout` | Too many wrong PINs or cards at a reader | `alarm` | | `door`, `reader`, `seconds` |
| `passback`, `elevator`, `link` | Anti-passback decided; an elevator released floors; a link ran | | | `door`, `person_id`, `link`... |
| `security_event` | A board reported a security event (tamper, for example) | the board's kind | cause | `name`, `seq` |
| `refused` | A board refused a command | | its code | `name` |
| `reader_status`, `reader_key`, `reader_named`, `reader_port_missing`, `reader_conflict` | The reader's state, key, name or port configuration | | | `name`, `reader_number`... |
| `offline_list`, `offline_list_left`, `offline_lockdown`, `offline_entry_invalid` | A board's signed offline list was sent, cleared, left behind, or an offline lock-down or bad entry was found | | | `name`, `number`, `cards`... |
| `enrol` | A programming card was used | | | the card's details |
| `access_level_changed` | An access level was changed | `changed` | `board_offline_with_list` if a board is cut off | |
| `notify` | An alarm e-mail was sent or failed | `sent`, `failed` | the problem | `to`, `alarm` |
| `cluster` | This ACU became active or standby | `active`, `standby` | | `node`, `node_id` |
| `app_key` | An application key was made, disabled, enabled or revoked | `created`, `disabled`, `enabled`, `revoked` | | `key_id`, `name`, `by`; `role`, `areas` when made |
| `operator_locked` | An account was locked by wrong passwords | `locked` | `wrong_passwords` | `username`, `address`, `minutes` |
| `api_refused`, `api_certificate` | A request was refused by a limit; the certificate's state changed | | | |
| `phone_link`, `phone_enrolled`, `phone_refused` | A phone was enrolled or refused | | | |

The `detail` of an event is whatever the ACU knew when it happened; do not rely on a key unless it is listed above, and expect more. The list of kinds is not closed.

An **alarm** is a state that stays until someone deals with it (a door forced, a board offline); an event is a moment. To know what is wrong *now*, read `GET /alarms`; to be told when it changes, watch for `alarm` events.

## Slow clients, and what the stream does not do

- The ACU keeps up to 1,000 messages for each open stream. A client that cannot keep up **loses its oldest messages**; it never slows the ACU.
- There is **no replay**. A stream carries what happens while it is open.
- A stream message has **no event number**. Use `utc`, `kind`, `door_id` and `device_id` to recognise an event.
- A stream has no filter. Every event comes; filter in your program.

## Reconnecting and catching up

A stream can end at any time: a network break, the ACU restarting or handing over to a standby, your token running out. Plan for it:

1. Keep the `utc` of the last message you handled.
2. When the stream closes, wait a moment (start with 1 second, double each time up to about 30 seconds) and sign in again if you get a `401`, then open the stream again.
3. **Open the stream first, then catch up**: read `GET /events?limit=N` (newest first; N up to 10,000) and handle every event whose `utc` is **later than, or the same as**, the one you kept, skipping those you already handled (compare `utc`, `kind`, `door_id`, `device_id`, `result`, `reason`). Opening the stream first means nothing falls into the gap; the overlap is what the skipping is for.
4. If `N` events were not enough to reach back to your last `utc`, you have a gap larger than the log you asked for; ask for more, or accept it and read a report (`GET /reports/activity?from=...`) for the gap.

The log is kept for a time the administrator sets (365 days by default; 0 keeps everything); older events are moved to archive files and are no longer in the API.

## Reading the log

```bash
curl "https://acu.example.com:7580/api/v1/events?limit=2&kind=access" -H "Authorization: Bearer $TOKEN"
```

```json
[
  {
    "event_id": 4711, "utc": "2026-11-27T14:03:22.114Z", "kind": "access",
    "door_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000001", "device_id": "3f2c9a6e-7b1d-4c58-9e0a-000000000002",
    "result": "granted", "reason": "granted", "person_id": 12, "credential_id": 31,
    "reader_number": 1, "reader_name": "Lobby in",
    "detail": { "door": "Front door", "who": "Ada Example", "facility": 142, "card": 4242 }
  }
]
```

`event_id` rises with time; use it to tell two log reads apart. For a table of what a person did, or of a door, use the [reports](reference/reports.md) (CSV, Excel, Word, PDF).
