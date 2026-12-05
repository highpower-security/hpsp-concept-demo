# Application keys

How another program links to a Highpower Virtual ACU: for developers who
write such a program, and for the site admins who let it in.

Every request to the management API (`/api/v1`) carries a credential. A
person signs in with a user name and password. A program uses an
**application key**: a long random secret that the site's admin makes for
that one program. A program never uses a person's password, and never the
ACU's own local token (that is for the ACU's own computer).

The API's promise about routes and fields is in [STABILITY.md](STABILITY.md).

## 1. For the site admin

### Making a key

An admin makes a key in one of three ways:

- the web tool: Administration, "Application keys", "Make a key";
- the command line: `hpsp-acu appkey add --name "Visitor desk" --role viewer`;
- the API: `POST /api/v1/app-keys` (admin only).

Give the key:

- **a name**: the program it is for ("Visitor desk", "Building dashboard").
  2 to 64 letters, digits, spaces, `.`, `-`, `_`, `(` or `)`. The name is
  what the record of changes and the event log show for everything the key
  does, so it must be unique, also among revoked keys. To replace a key,
  make the new one with a new name ("Visitor desk 2027"), move the program
  to it, then revoke the old one.
- **a role**: `viewer` (the default: may read) or `operator` (may also run
  the site: people, cards, levels, unlock a door, door modes, lock-down,
  alarms). A key cannot be `admin`: setting the system up stays with people.
- **areas** (optional): limit the key to some parts of the API:
  - `people`: people, cards, access levels, schedules, holidays, CSV
    import, card formats (read), anti-passback (read and reset), the people
    and expiring reports;
  - `doors`: doors, unlocking, door modes, lock-down, readers, boards (read),
    inputs and outputs, elevators (read), areas (read), offline lists (read),
    door stickers;
  - `events`: the event log, the live event stream, alarms, the activity and
    door-access reports.

  With no areas the key may use every part its role allows. `status` and
  `me` are always open to a key.
- **an expiry** (optional): a date and time after which the key no longer
  works.
- **allowed addresses** (optional): up to 20 addresses or networks
  (`192.0.2.10`, `10.20.0.0/16`, `2001:db8::/48`) the key may be used from.
  Behind a reverse proxy listed with `--trusted-proxy`, this is the real
  client's address (see `docs/REVERSE-PROXY.md`).

The key itself is shown **once**, when it is made. Copy it into the
program's settings at once. The ACU keeps only a hash of it; nobody can see
it again. A lost key cannot be recovered: make a new one.

### Watching and stopping keys

The list of keys (web tool, `hpsp-acu appkey list`, `GET app-keys`) shows
each key's name, role, areas, expiry, allowed addresses, who made it and
when, and when and from which address it was last used (to within a
minute).

- **Disable** stops a key until it is enabled again.
- **Revoke** ends a key for good. It cannot be enabled again.

Both take effect at once on this ACU: the next request with the key is
refused, and any live event stream it has open is closed within about a
second. On a standby pair, the other machine sees the change within about
5 seconds.

### What a key can never do

Whatever its role or areas, a key can never:

- make, change or remove operators, or application keys (its own included);
- sign in or out, or change a password;
- reach the phone page's addresses (`phone/...`) or the first-operator
  set-up (the first admin is made on the ACU's own computer only);
- do anything that needs the admin role: devices, doors' set-up, settings,
  backups, the record of changes, standby machines.

### Where a key shows up

- **Record of changes**: every request a key makes that is not a read is
  written with the name `app:<key name>` (for example `app:Visitor desk`)
  and the key's role. Operators' user names cannot contain `:`, so an
  application is never mistaken for a person.
- **Event log**: unlocking a door (`operator_unlock`) carries
  `by` (the key's name) and `by_kind: "application"`; a door mode change
  says `application <name>`; a site lock-down says `application` and the
  name; an acknowledged alarm names `app:<name>`. Making, disabling,
  enabling and revoking a key are events of kind `app_key`.

## 2. For the program's developer

### Sending the key

Send the key on every request, over https:

```
GET /api/v1/doors HTTP/1.1
Host: acu.example.com:7580
Authorization: Bearer hpsp_ak_3f9c0a71d2e4b856_6b1e...
```

For the live event stream (a WebSocket at `/api/v1/events/stream`), send the
same `Authorization` header. A browser, which cannot set that header on a
WebSocket, may offer the sub-protocol `hpsp-token.<key>` instead.

Plain `http://` is accepted only from the ACU's own computer (127.0.0.1).
From anywhere else the ACU must be reached over https, directly or through
the site's reverse proxy. Never put a key in an address (a query string is
written to logs by proxies and browsers).

### What a key looks like

```
hpsp_ak_<16 hex digits: the key's id>_<64 hex digits: the secret>
```

for example `hpsp_ak_3f9c0a71d2e4b856_` followed by 64 characters `0-9a-f`.
The secret is 256 random bits from the operating system's secure random
number generator. The fixed prefix lets anyone scan code, logs and shared
files for leaked keys; this expression finds them:

```
hpsp_ak_[0-9a-f]{16}_[0-9a-f]{64}
```

The id part is not secret: it is shown in the key list and names the key in
the ACU's answers. If a key is found where it should not be, the admin
revokes it.

### Answers

- A wrong, unknown, disabled, revoked or expired key, or one used from an
  address it is not allowed from, gets the same answer as any bad
  credential: `401` with `{"error": "sign in, or give the ACU's local
  token"}`. The answer does not say which, so a guesser learns nothing.
  Such tries count, per address, with wrong sign-ins: too many and the
  address waits (`429`, `Retry-After`).
- A request the key's role or areas do not cover: `403` with
  `{"error": "..."}` saying what is needed.
- Too many requests: `429` with `Retry-After` (seconds). Each key may make
  1,200 requests a minute by default (the site's `--api-requests-per-minute`
  setting), with short bursts allowed; all keys used from one address share
  a second count of the same size. Retry after the time given.
- `GET /api/v1/me` tells the program who it is:
  `{"username": "app:Visitor desk", "role": "viewer", "application_key": true, ...}`.

### Good practice

- Keep the key in a secret store or a file only the program's account can
  read; never in source code, a repository or a log.
- Ask the admin for the lowest role and the fewest areas the program needs,
  an allowed address if the program runs on a fixed machine, and an expiry
  if the program is a trial.
- Ignore fields in answers that the program does not know: new ones may be
  added (see STABILITY.md).

## 3. How it is built (for reviewers)

- The ACU stores, per key: its id, name, role, areas, expiry, allowed
  addresses, enabled, who made it and when, when and where it was last used,
  whether and when it was revoked and by whom, and the SHA-256 hash of the
  whole key. A revoked key's hash is overwritten with zeros. A fast hash is
  enough because the secret is 256 random bits: it cannot be guessed, so
  slowing a guesser down (as for passwords) adds nothing.
- A request's key is found by its id, then its hash is compared with the
  stored one in constant time (`CryptographicOperations.FixedTimeEquals`).
- No key is ever written to a log, the record of changes or an answer
  (except once, in the answer that makes it). The ACU's logging is at
  warning level and never includes request headers.
- Keys live in the database (table `app_key`), so both machines of a
  standby pair know them and a backup carries them (as hashes). Each machine
  reads the list again at most every 5 seconds, and at once after a change
  it made itself.
- "Last used" is written at most once a minute per key, so a busy program
  does not write to the database on every request.

## 4. Not built yet

Points left for the owner to decide (NOTES.txt):

- keys that may only read inside an area while writing in another (today:
  role and areas together);
- changing a key's role, areas, expiry or addresses after it is made (today:
  make a new key);
- an alarm when a key is used from a new address, or after a long silence
  (planned: the owner said yes, later);
- webhooks (the ACU calling the program), planned for later.
