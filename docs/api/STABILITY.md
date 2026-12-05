# API stability policy

What the Highpower Virtual ACU's management API promises to programs that
use it, and how that promise is kept. For developers of those programs and
for the people who change the ACU.

How a program gets its credential: [APPLICATION-KEYS.md](APPLICATION-KEYS.md).
What changed in each version: [CHANGELOG.md](CHANGELOG.md).

> **Not yet published.** The API has not been published yet. Until it is,
> it may still change in ways this policy would not allow, including
> breaking ones; each such change is written in CHANGELOG.md. Version 1.0.0
> is a working baseline: its date will be the day of publication. The
> promise below begins on that day. Publishing is the owner's decision.

## 1. What is covered

Everything under `/api/v1/` that is listed in the published description of
the API (`docs/api/openapi.json`): its routes, their parameters, request
bodies and answers, the meaning of each field, the status codes of success,
the error format `{"error": "..."}`, the live event stream
(`/api/v1/events/stream`) and the shape of each event, and the credentials
it takes (operators' sessions and application keys).

## 2. What `/api/v1` promises

While `/api/v1` is offered:

- **Nothing is removed.** A route, a parameter, a request field or an answer
  field that is in the published description stays.
- **Nothing changes meaning.** A field keeps its name, its kind of value
  (number, text, true/false, list, object; whether it may be `null`) and what
  it means. A route keeps what it does and the roles that may use it, except
  as section 5 allows. A status code of success stays.
- **No new requirement.** A request that worked keeps working: no new
  required parameter or field, no optional one made required, no value that
  was accepted refused.

What may be added without notice, and what a program must therefore expect:

- **new routes**;
- **new optional parameters and request fields**;
- **new answer fields**: a program must ignore fields it does not know;
- **new event kinds**, and new values of the fields that name a kind,
  reason, result or state (`kind`, `reason`, `result`, `state`, alarm kinds,
  event `detail` keys): a program must treat an unknown value as unknown,
  not as an error;
- **new error answers** for new situations (a new 4xx), and new limits
  answered with `429` or `503` and `Retry-After`;
- the order of fields in an answer, and of items in a list unless the
  description says how it is sorted, may change;
- error **messages** (the text in `error`) may be reworded: a program must
  act on the status code, and on a `code` field where one is given, never on
  the wording.

## 3. What counts as a breaking change

Any change that could make a correct program written for the published
description fail, or do something different. In particular:

- removing or renaming a route, a method, a parameter or a field;
- changing a field's kind of value, or letting an answer field be `null`
  where it never was;
- an answer field that was always present becoming sometimes absent;
- a new required parameter or request field, or an optional one becoming
  required;
- accepting fewer values than before (a shorter list of allowed values, a
  narrower range);
- removing a success status code or a media type;
- changing what a route does, or what a field means, even with the same
  name and shape;
- requiring a higher role for a route that a lower role could use.

## 4. How a breaking change is made

Never inside `/api/v1`. Instead:

1. The new form is offered as **`/api/v2`**, beside `/api/v1`. Both work at
   the same time, on the same ACU, with the same credentials.
2. `/api/v1` (or the part that is replaced) is **deprecated**:
   - the documents say so, with the date it will be removed and what to use
     instead;
   - every answer from a deprecated route carries the headers
     `Deprecation` (RFC 9745) and `Sunset` (RFC 8594) with that date, and a
     `Link` to the notice;
   - CHANGELOG.md says so.
3. The **overlap** is at least **12 months** from the release that
   deprecates it, and at least two product releases.
4. Only then is the old form removed, in a release whose API version has a
   new major number (section 6) and whose changelog entry says "Breaking".

## 5. Security comes first

A security fix may override this promise when there is no safe way to keep
it: for example refusing a request that was accepted, requiring https or a
higher role, shortening a session, or removing a field that leaked
something. Then:

- the change is as small as the fix allows;
- it is in CHANGELOG.md under "Security", saying what changed and what
  programs should do;
- where it can be done safely, the old behaviour stays for a short period
  behind a site setting, off by default.

Limits that protect the ACU (request rates, body sizes, open event streams)
are site settings and may be tightened by a site's admin at any time; a
program must handle `429`, `413` and `503` with `Retry-After`.

## 6. Versions

- The **API version** is the `info.version` of `docs/api/openapi.json`,
  written `MAJOR.MINOR.PATCH`. The major number is the one in the address:
  `/api/v1` is API version 1.x.y. A new minor number means additions; a new
  patch number means corrections to the description only; a new major number
  means a new address (`/api/v2`) and, at the end of an overlap, a removal.
- The **product version** (the installers' version, for example 0.3.0) is
  separate. Each product release says in its notes which API versions it
  serves. A product release may add to the API (a new API minor version);
  it never removes from it, except at the end of an overlap as in section 4.
- `GET status` gives `api_version`: the API version the ACU serves.
- Before publication the API may change freely, written in the changelog
  (the note at the top, and section 8). After publication, where the
  description does not match what the ACU does, the description is
  corrected; the ACU's behaviour, not the text, is what is kept.

## 7. What is not covered

These may change at any time, without notice, and must not be used by other
programs:

- **internal routes**: anything not in the published description, and any
  route the description marks as internal;
- **the web tool's own files** (`/`, `/index.html`, `*.js`, `*.css`): their
  names, code and the way they call the API;
- **the phone page** (`/phone.html` and `/api/v1/phone/...`): it is for the
  site's phones only, and is not reachable with an application key;
- **the board protocol** (HPSP between the ACU and its door boards, port
  7500) and pairing: these follow the HPSP specification, not this policy;
- the **command line** (`hpsp-acu ...`): its output is for people;
- the **database**, files in the ACU's data folder, backups, logs and the
  record of changes' `detail` (what a request sent, as kept);
- the wording of messages, and timings.

## 8. The check

The promise is checked in CI by `tools/check_api_compat.py` (Python
standard library only), in the workflow `.github/workflows/api-stability.yml`,
which runs when anything under `docs/api/` or the checker changes.

It compares the current description `docs/api/openapi.json` with the
description as last released, `docs/api/released/openapi.json`, and fails
on any change listed in section 3 that it can see in the description
(removed routes, parameters and fields; changed kinds; new requirements;
fewer accepted values; removed success answers), unless `info.version` has a
new major number and CHANGELOG.md has a `## [N.0.0]` section for it saying
"Breaking". Additions are listed and pass. A change of meaning with the same
shape cannot be seen by any tool: that is for review.

**Two modes.** The check knows whether the API is published from
`info.x-published` in the baseline `main` had before the change: `false`
(or absent) before publication, the publication date after.

*Before publication* (now). The check is on, so every breaking change is
seen, but a breaking change is allowed when it is written down. It fails
until both of these are in the same commit as the change:

1. a line under `## [Unreleased]` in CHANGELOG.md that says what breaks
   and contains the word "Breaking", for example
   `- Breaking: GET /foo answers bar instead of baz.`;
2. the baseline updated:

   ```
   cp docs/api/openapi.json docs/api/released/openapi.json
   ```

CI then lists each such break (against `main`'s baseline) and passes.
Additions need no baseline update.

*After publication.* On the day the owner publishes the API, one commit
sets `info.x-published` to that date in `docs/api/openapi.json`, gives the
`## [1.0.0]` section of CHANGELOG.md that date, and copies the description
to `docs/api/released/openapi.json`. From the next commit on the check is
strict: a breaking change fails unless it is a new major version as in
section 4, and copying the baseline over a breaking change fails too.

**Updating the baseline at a release** (after publication). Only at a
release of the API, and only after the check has passed on `main` for the
description being released:

1. In `docs/api/openapi.json`, raise `info.version`: the minor number
   (1.1.0) when anything was added, the patch number (1.0.1) when only
   wording changed. (A new major number only as in section 4.)
2. In `docs/api/CHANGELOG.md`, move the entries under `## [Unreleased]` to a
   new section `## [X.Y.Z] - date`, naming the product release that first
   serves it, and leave `## [Unreleased]` empty above it.
3. Copy the description and commit the three files together, with a
   message such as "API release X.Y.Z":

   ```
   cp docs/api/openapi.json docs/api/released/openapi.json
   ```

After publication, never change `docs/api/released/openapi.json` in any
other way, and never copy over it to make a failing check pass: the check
fails if you do. If it fails, undo the change, or (only at the end of an
overlap, section 4) make a new major version.

Run the check by hand with:

```
git show origin/main:docs/api/released/openapi.json > /tmp/previous.json
python3 tools/check_api_compat.py --released docs/api/released/openapi.json \
        --current docs/api/openapi.json --changelog docs/api/CHANGELOG.md \
        --previous /tmp/previous.json
python3 -m unittest tools/test_check_api_compat.py
```
