# API changelog

Changes to the management API (`/api/v1`), newest first. The rules are in
[STABILITY.md](STABILITY.md): a new major version (`## [N.0.0]`) is the only
place for a change that says "Breaking"; "Security" marks a fix that
overrides the promise (STABILITY.md section 5).

Each entry: `## [API version] - date`, then the product release that first
serves it, then lines under Added, Deprecated, Security, Breaking.

**Not yet published.** Until the owner publishes the API, it may still
change, breaking changes included; each is written here under
`[Unreleased]` with the word "Breaking" (STABILITY.md, section 8). The
stability promise begins on the day of publication.

## [Unreleased]

Add each change here, in the same commit as the change to `openapi.json`.

Added
- `GET assistant`, `POST assistant/ask`, `GET` and `PUT settings/assistant` (not part of the public API;
  application keys may not use them): the web tool's assistant, a cloud model that answers questions.
  The ACU holds the API key and passes the conversation on; it is read-only (the caller carries out
  the model's look-ups with its own rights).
- `POST restore/users` and `POST restore/site` (admin; not part of the public API): the web tool's
  restore from a backup file. `restore/users` puts the users' side of a backup back over the running
  site after a safety backup; `restore/site` loads a whole backup into an ACU that has no site yet,
  then the ACU ends for its service to start it again. The file is the body; an encrypted backup's
  passphrase goes in the header `X-Backup-Passphrase` (base64 of its UTF-8 text).
- `GET status` gives `api_tls`: `library` (`openssl`, `schannel`, `system`), `version`,
  `required_version`, `post_quantum_key_exchange` (`offered`, `not_offered`,
  `unknown`) and `old_version_allowed` (true when the ACU was started with
  `--allow-old-openssl` on an OpenSSL older than 3.5). The management API's TLS
  is post-quantum only with OpenSSL 3.5 or later on Linux; certificates stay
  classical.
- `GET status` gives `api_version`, the version of the API the ACU serves.
- `PUT settings/exit-input-alarm` `{seconds}` (admin; 10 to 3600): how long a
  door's request-to-exit input may stay active before the alarm
  `exit_input_stuck` (60 seconds unless set). `GET settings/site` gives
  `exit_input_stuck_s`. New alarm kind `exit_input_stuck` (the `alarm`
  event's `detail` carries `advice`).

Changed
- An operator's open live event stream (`events/stream`) is closed at once
  when the account is disabled or removed, its role changed or its
  password reset, as an application key's already was.
- `info.x-published` in `openapi.json`: `false` until the API is published,
  then the publication date.

## [1.0.0] - not yet published (working baseline)

The first description of the API (`docs/api/openapi.json`, 133
operations), and the baseline of the stability check
(`docs/api/released/openapi.json`) since 27 Nov 2026. Its date here will
be the day the API is published; the product release that first serves
it will be named then.

Added
- The whole of `/api/v1` as described in `openapi.json`, with the
  reference pages (`reference/`), the developer guide (`README.md`), the
  event kinds (`events.md`) and the error answers (`errors.md`).
- Application keys: an admin makes a key for each outside program
  (`GET`, `POST app-keys`; `PUT`, `DELETE app-keys/{key_id}`); a key is
  viewer or operator, may be limited to areas, an expiry and addresses
  (APPLICATION-KEYS.md). In `openapi.json`: the security scheme
  `applicationKey`, and `x-application-key-area` on each operation a key
  may use.
- `GET me` gives `application_key` (true for a key).
- The `operator_unlock` event's `detail` gives `by` and `by_kind`
  (`operator`, `local` or `application`).
- Event kind `app_key` (a key made, disabled, enabled or revoked).
