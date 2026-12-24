# Egatari Live protocol, version 1

This document defines the wire protocol between an Egatari player (the learner's side; the service's own join page `/join` speaks the same learner protocol), the teacher page, and the Egatari Live room service. It implements the extension `live` of the Egatari format (`egatari-spec/extensions/live.md`). The machine-readable parts are in [`protocol/`](protocol/):

| File | Contents |
|---|---|
| `protocol/schema.json` | JSON Schema (2020-12). Entry points: `#/$defs/learnerToServer`, `serverToLearner`, `teacherToServer`, `serverToTeacher`, `createRequest`, `createResponse`, `setupPayload`, `results`, `httpError`. |
| `protocol/close-codes.json` | Close codes with names, meaning and whether a player may retry. |
| `protocol/fixtures/**.json` | One example per message type and HTTP body. Every fixture validates against the schema (checked by `npm test`). |

`protocol/` is MIT-licensed so that players and editors can vendor it. The server is AGPL-3.0.

## 1. Conventions

- Every WebSocket message is one UTF-8 JSON object in a text frame, with `"v": 1` and a type `"t"`. Binary frames are refused.
- A client may add `"ref"` (1–32 characters of `[A-Za-z0-9_-]`) to a request; the reply (`ack` or `error`) echoes it.
- Unknown members are refused (`additionalProperties: false`), so that a v1 server never silently ignores a field a newer client relies on. A future version changes `v`; a v1 server answers any other `v` with `error unsupported_version` and closes with 4400.
- Times are RFC 3339 with an offset (`Z` or `±hh:mm`).
- Identifiers:

| Name | Format | Made by |
|---|---|---|
| `room` | `r-` + 8 base32 characters (`a-z`, `2-7`), 40 bits | service, or the editor in a one-way setup (§2.1, derived from `setup`) |
| `key` (learner capability) | base64url, 22 characters (128 bits) | service, or the editor in a one-way setup (§2.1, derived from `setup`); goes into the exported play-only file |
| `setup` (one-way setup secret) | base64url, 43 characters (32 random bytes, 256 bits) | the editor, with a cryptographic random source; only in the setup string the host pastes once, never in a file, never stored by the service |
| `adminKey` (teacher key) | base64url, 43 characters (256 bits) | service; shown once, kept in the teacher page's fragment, never in a file |
| `pid` (participant id) | 16–43 characters of `[A-Za-z0-9_-]` | the learner's device, at random (e.g. 16 random bytes, base64url), kept in `localStorage` per room |
| step key | `slideKey:stepKey` as in the format spec, or `*` | the lesson |
| activity id | 1–32 characters of `[A-Za-z0-9_-]` | the lesson |
| activity label (optional) | up to 80 characters of display text, e.g. `Slide 4 'XML の壁', step 1` | the editor, when it creates the activity |
| item id | `q-` + 10 base32 characters | service |
| group id | `g-` + 10 base32 characters | service (the host groups similar questions) |
| `sourceSha256` | 64 lowercase hex digits | the lesson (format spec §3.4); a play-only file carries it in `extensions.live` |

## 2. HTTP endpoints

All JSON responses carry `cache-control: no-store`. No endpoint sets CORS headers, and none uses cookies.

| Method and path | Auth | Body / reply |
|---|---|---|
| `GET /` | none | The create page (HTML, en/ja). The only page that loads Cloudflare Turnstile. It takes a setup string from the editor (§2.1) or, as before, the room's settings typed in. Its own resources: `/teacher.js`, `/teacher.css`, `/join-core.js`, `/setup-core.js`. |
| `GET /room` | none (the teacher key is in the fragment) | The room page (teacher dashboard). Its CSP allows no third party. `/teacher.js`, `/teacher.css` and `/join-core.js` are its only own resources. |
| `GET /join` | none (room and learner key are in the fragment) | The learner join page (§7.1). Same CSP as `/room`. Its only resources are `/join.js`, `/join-core.js` and `/join.css`. |
| `POST /api/rooms` | a Turnstile token in the body; `Origin`, if present, must be the service origin; 5 per minute per sender | `createRequest` → `201 createResponse`. Errors: `400` (`bad_request`, `window_too_long`, `room_too_large`, `turnstile_required`), `403` (`forbidden`: foreign Origin; `turnstile_failed`), `409` (`room_exists`: one-way setup only), `413`, `415`, `429` (`rate_limited`), `503` (`unavailable`: Turnstile or the limiter not configured, or siteverify unreachable). |
| `GET /api/rooms/{room}/results` | `Authorization: Bearer <adminKey>` | `200 results`; `401` without or with a wrong key; `404` when the room does not exist (or was deleted). |
| `GET /api/health` | none | `{"v":1,"ok":true,"service":"egatari-live"}` |

Errors are `httpError`: `{"v":1, "error": "<code>", "message": "..."}`.

**Create.** `createRequest` is `{v, window: {from, to}, turnstile, size?, graceHours?, requireApproval?, activities?}`, plus `{room, key, setup}` for a one-way setup (§2.1):

- `turnstile`: the Cloudflare Turnstile token from the widget on the create page (action `create-room`). The service verifies it with siteverify after validating the rest of the request, so a malformed request does not spend the token. Each token works once.
- `window.to` must be after `window.from` and in the future; at most **3 hours** long (`window_too_long`); it may start at most 180 days ahead.
- `size` (optional): the number of learners expected. More than **60** is refused (`room_too_large`). v1 rooms are for one class.
- `graceHours` (default 24, 0–168): how long after `window.to` the room is kept so the teacher can download results. Then the room deletes itself.
- `activities` (optional): the `extensions.live.activities` object of the lesson. The room tells *absent* apart from *declared empty* (format spec live §3). **Declared** (any object, `{}` included): the room accepts only those activities, and `{}` accepts nothing (every `ask`, `vote` and `confused` gets `error unknown_activity`; the connection stays). **Absent** (the member left out; stored as `null`, or missing in rooms stored by older versions): transitional, for rooms created before their activities were given to them (the two-step setup); the room accepts questions and votes under any activity id (up to 64; the lesson file declares them) and records the kind it first sees, but never a `confused`, since the room does not record an activity kind the teacher did not choose: a `confused` there gets `error unknown_activity`. A one-way setup always declares its activities (§2.1). The teacher's `activities` message declares them from then on (`{}` too). Kinds: `qa` (questions), `confused` (a one-tap "I don't follow", no text) and `poll`. Each activity may carry `label` (optional, at most 80 characters after trimming, whitespace runs folded to one space; `text_too_long` if longer): display text for where it is in the lesson, written by the editor (slide number, slide heading, step number). It is text only: keys and step keys stay as they are, the server never interprets it, and pages show it with `textContent`. An activity without a label is shown by its step key (`*` as "whole lesson"; `s-xxx:0` as `s-xxx · step 1`).

`createResponse` returns `endpoint`, `room`, `key`, `adminKey`, the `window`, `graceHours`, `expiresAt` (= `window.to` + grace), `requireApproval` and `teacherUrl` = `<endpoint>/room#room=<room>&admin=<adminKey>`. The teacher page shows the link once and tells the teacher to bookmark it. There is no recovery: a teacher who loses it creates a new room.

### 2.1 One-way setup from the editor

The editor makes no network request (format spec live §4). Instead of copying a room's `room` and `key` from the service into the editor, the editor may choose them itself and give the host **one string** to paste once on the create page. This is the preferred way; the earlier way (the service chooses, the host copies the settings back) stays.

**The setup secret and the ids.** The editor draws `setup` = 32 bytes from a cryptographic random source (`crypto.getRandomValues`), base64url without padding (43 characters). It derives:

```
room = "r-" + base32( SHA-256( UTF-8("egatari-live/v1/room:" + setup) )[0..5] )     // RFC 4648 alphabet, lowercase: 8 characters
key  = base64url( SHA-256( UTF-8("egatari-live/v1/key:" + setup) )[0..16] )         // 22 characters
```

`room` and `key` go into the exported play-only file as usual; `setup` never does. Because the service creates a room from a one-way request only when `room` and `key` are the ones derived from `setup`, someone holding only a copy of the lesson file (for example a learner who received it before the host created the room) cannot create the room, and so cannot become its host. `protocol/fixtures/setup/payload.json` is a test vector (its `room` and `key` are derived from its `setup`).

**The setup string** is `egatari-live-setup-v1:` followed by base64url (no padding) of the UTF-8 JSON of a `setupPayload`: `{v: 1, endpoint, room, key, setup, window, activities}` (all required; `activities` as in `extensions.live`, labels included). It carries the learner key and the setup secret, so the host treats it like the host link: it is for the create page only. Readers ignore whitespace inside it (mail and chat programs break long lines). The create page refuses a string whose `endpoint` is not its own origin.

**The request.** The create page sends `createRequest` with `room`, `key` and `setup` from the string, its `window` and `activities`, the host's choices (`requireApproval`, `graceHours`) and the Turnstile token. The service:

- requires `room`, `key` and `setup` together, and then `activities` (the room gets exactly that set; the activity limits apply as for any create);
- checks their formats (`room` as above, `key` exactly 22 base64url characters, `setup` exactly 43 characters that are the canonical base64url of 32 bytes) and refuses a `setup` that is plainly not random (fewer than 16 distinct characters, or a run of 8 equal characters; random secrets fail this with p < 1e-10);
- derives `room` and `key` from `setup` and compares them in constant time; any difference is `400 bad_request`;
- only then verifies Turnstile (so a malformed or foreign request does not spend the token), under the same per-sender rate limit and Origin rule as every create;
- creates the room with exactly that `room`, `key` and `activities` and a new `adminKey`, or answers **`409 room_exists`** when a room with that id exists. An existing room is never changed or handed over; the id is free again only after the room has deleted itself at the end of its grace period. The service does not store `setup`.

`createResponse` is the same as for any create; its `room` and `key` equal the string's. The create page then opens the room page as usual (the host link is shown once) and tells the host that there is nothing to paste back into the editor.

**Results.** `results` is `{v, room, window, activities, responses, exportedAt}` (format spec live §3). `responses` is a list sorted by time; each entry has `kind` (`qa`, `confused` or `poll`), `activity`, `step`, `pid`, optional `name`, `at`, and for `qa` the `id`, `text`, moderation flags (`read`, `answered`, `shown`, `hidden`) and, if present, `strokes` (the circled region), `sourceSha256`, `group` and `reply` (`{text, at, public}`); for `poll` the `choice` (index). Only the last vote of each participant per poll is kept. A `confused` entry is a mark that was on at export (one per participant and step). `activities` keeps each activity's `label`. If the teacher never set activities, `activities` lists the questions and polls received (polls then have no `choices`; never a `confused`). Results contain only the activities in `activities` and the responses to them: "I don't follow" marks in a room without activities (accepted before this rule) and responses to an activity the teacher removed by setting new activities are left out (the room keeps them; setting the activity again brings them back). The teacher's `state` counts `confused` the same way.

## 3. Learner WebSocket

```
wss://live.egatari.org/ws?room=<room>
{"v":1,"t":"join","key":"<key>","pid":"<pid>"}
```

- The URL carries only the room. The learner key and the pid travel in the **first message**, `join`, so that they never appear in a request line, a proxy log or a server log. The server accepts no other message before `join` (anything else: 4400; a wrong or malformed key or pid: 4403) and closes a socket that has not sent `join` within 10 s with 4403. The ping auto-response (below) answers an exact `{"v":1,"t":"ping"}` at any time without reaching the room. At most 60 sockets per room may be waiting for their `join` (4430 beyond).
- **Transition.** Until the date given in README "Deploy", the server also accepts the earlier form `/ws?room=<room>&key=<key>&pid=<pid>`, without a `join` message, so that lesson files exported before this change keep working. New players and the join page never use it.
- Any `Origin` is accepted, including `null` (lessons opened from `file://`), because the key is the capability.
- The server always completes the upgrade and reports refusals as close codes (§5), because browsers do not expose HTTP status codes of a failed WebSocket handshake.
- Only one connection per `pid`: a newer one closes the older with 4409.
- The player connects only inside the window and only after the learner has tapped **Join / 参加する** once (§7).

### 3.1 Server → learner

| `t` | Members | When |
|---|---|---|
| `welcome` | `room`, `pid`, `status` (`admitted` \| `waiting`), `window`, `shown` (projected questions), `limits`, `replies?` | first message after connecting. `replies` (only when there are some, only when admitted): the host's replies to this participant's own questions, so that a reply reaches a learner who was away |
| `admitted` | `shown`, `replies?` | the teacher admitted a waiting learner |
| `shown` | `items` | the list of projected questions changed (the full list, at most 50) |
| `reply` | `item`, `question` (the participant's own text), `step`, `text`, `public`, `at` | the host replied to one of this participant's questions. Sent only to that participant's sockets |
| `ack` | `ref?`, `item?` (item id for `ask`) | a request was accepted |
| `error` | `code`, `ref?` | a request was refused; see §4 |
| `pong` | | reply to `ping` |
| `activities` | `ref?`, `activities`, `declared` | reply to `activities` (and later updates to the sockets that asked). `activities` is the same object as `extensions.live.activities`; `declared: true` for any declared object, `{}` included; `declared: false` means the activities are absent (the teacher set none), so the list holds the questions and polls received (questions and votes under any activity id are then accepted, polls have no `choices`, and there is never a `confused`). `welcome` and `admitted` do not carry the activities: a join page learns them only from this reply. |

Projected questions carry `id`, `activity`, `step`, `text` and, if the host replied to everyone, `reply` (the reply's text) only, never who asked. **Learners never receive other learners' questions** except those the host shows (`mark shown`) or answers for everyone (`reply` with `public: true`); "I don't follow" marks are never sent to learners.

### 3.2 Learner → server

| `t` | Members | Notes |
|---|---|---|
| `join` | `key`, `pid` | the first message, and only then (§3). Reply `welcome`, or a close code |
| `ask` | `activity`, `step`, `text` (1–500 characters), `strokes?`, `sourceSha256?` | a question for a `qa` activity. `step` is the step key under which the activity is declared, or, for an activity declared under `*`, the step key on screen when the learner pressed Send (the player MAY send `*`; the step key already names the slide, `slideKey:stepKey`). `strokes` (optional): a region the learner circled on that step, in stage coordinates (1280 × 720), the shape of Egatari Studio's review notes: `[[[x, y], …], …]`, 1–20 strokes of 2–500 points, 2000 points in all, each coordinate rounded to 0.1, no two consecutive points equal (players normalise before sending; the server refuses anything else with `bad_region` and keeps the connection; never with step `*`). `sourceSha256` (optional): the lesson's source hash, so that the question can be mapped onto that version of the lesson. An `ask` frame may be up to 40960 bytes; every other learner message stays within 2048. |
| `confused` | `activity`, `step`, `on?` (default `true`) | "I don't follow" for a `confused` activity, without text: `on: true` marks the step, `on: false` takes the mark back. One mark per participant and step (a repeated tap changes nothing). `step` as for `ask`: the step on screen for an activity under `*` (the join page, which has no step, sends `*`). |
| `vote` | `activity`, `step`, `choice` (0-based index) | a single-choice poll; a new vote replaces the previous one |
| `name` | `name` (0–40 characters; empty clears) | only if the learner typed a name; allowed while waiting, so the teacher can recognise who is waiting |
| `ping` | | keep-alive; answered without waking the room (Hibernation auto-response). Send it exactly as `{"v":1,"t":"ping"}`. At most once per 30 s. |
| `activities` | | ask for the room's activities. Used by the join page (§7.1), which has no lesson file; a player has them in `extensions.live` and need not send it. Only from admitted learners (`error not_admitted` otherwise). The reply is `activities`, and the server sends it again to that socket whenever the teacher changes the activities. Carries no learner data. |

**Approval.** In a room that requires approval, a learner the teacher has not decided on yet gets `welcome` with `status: "waiting"` and **stays connected**; `admitted` follows when the teacher admits them. Close code **4441 always means a definite decline**: it is sent only after the teacher declined this pid (`deny`), either at that moment or when the declined pid connects again. It never means "still pending". A player shows "The teacher did not admit you" and does not reconnect by itself (the teacher may later admit the pid; a manual "Try again" is fine).

Nothing else is sent: no viewing position, timing, playback events or device information. `ask`, `confused` and `vote` from a learner who is still waiting get `error not_admitted`.

## 4. Teacher WebSocket

```
wss://live.egatari.org/ws/teacher?room=<room>
```

The first message must be `{"v":1,"t":"auth","adminKey":"…"}` within 10 s; otherwise, or with a wrong key, the server closes with 4401. The admin key is not put in the URL so that it does not appear in logs. Browsers must connect from the service origin (`Origin` checked; 403 before upgrade otherwise). At most 4 teacher sockets per room.

### 4.1 Teacher → server

| `t` | Members | Effect |
|---|---|---|
| `auth` | `adminKey` | first message; reply `state` |
| `state` | | reply `state` |
| `open` / `close` | | open or close the room. Closing disconnects all learners (4423) and refuses new ones until reopened. |
| `approval` | `required` (bool) | require approval; turning it off admits everyone waiting |
| `admit` | `pid` | admit one waiting learner (remembered for reconnects) |
| `admitAll` | | admit everyone waiting |
| `deny` | `pid` | decline; the learner is closed with 4441 and refused afterwards |
| `rekey` | | replace the learner key; all learners are closed with 4440; reply `rekeyed` |
| `mark` | `item`, any of `read`, `answered`, `shown`, `hidden` (bool) | moderate a question. `hidden: true` clears `shown`; `shown: true` clears `hidden`. Showing broadcasts `shown` to admitted learners. |
| `activities` | `activities` | set or replace the room's activities (same object as `extensions.live.activities`) |
| `reply` | `item`, `text` (1–200 characters), `public?` (default `false`) | a short reply to a question and to every question in its group. It goes to each asker (`reply`), marks the questions answered, and is kept for askers who reconnect. With `public: true` the addressed question is also shown to everyone together with the reply (counts towards the 30 shown questions). Replying again replaces the reply. |
| `group` | `items` (2–50 item ids) | group similar questions: they join the first item's group (or a new one); an item already in another group brings that whole group. Changed items are sent as `item`. |
| `ungroup` | `item` | take a question out of its group; a group left with one question is dissolved |

### 4.2 Server → teacher

| `t` | Members |
|---|---|
| `state` | `room`, `key`, `window`, `graceHours`, `expiresAt`, `open`, `requireApproval`, `activities`, `people` (`connected`, `waiting[]`), `items[]` (with `pid`, `name`, `at`, flags and, if present, `strokes`, `sourceSha256`, `group`, `reply`), `tallies` (`{activityId: {counts[], total}}`), `confused` (`{stepKey: participants who marked it}`) |
| `people` | `connected`, `waiting[]` (`pid`, `name`, `since`) |
| `item` | `item` (new or changed question) |
| `tally` | `activity`, `counts[]`, `total` |
| `confused` | `step`, `count` (participants whose "I don't follow" is on at that step) |
| `rekeyed` | `room`, `key` (the new learner key, to paste into the editor) |
| `ack`, `error` | as for learners; teacher errors may carry `message` |

## 5. Error codes and close codes

**Error codes** (`error.code`, `httpError.error`):

| Code | Meaning | Learner connection |
|---|---|---|
| `bad_message` | not JSON, not an object, missing or unexpected members | closed 4400 |
| `too_large` | frame larger than 2048 bytes (learner) / 32768 (teacher) | closed 4400 |
| `unsupported_version` | `v` is not 1 | closed 4400 |
| `unknown_type` | unknown `t` | closed 4400 |
| `unknown_activity` | activity not declared (when the room declares activities, `{}` included: then every activity), or declared under another step; any `confused` in a room whose activities are absent | kept |
| `wrong_kind` | `ask` to a poll or `vote` to a Q&A | kept |
| `bad_choice` | choice out of range | kept |
| `text_too_long`, `empty_text` | text caps | kept |
| `rate_limited` | the participant's message budget is empty; on create: too many rooms from this sender | kept; closed 4429 after 10 drops |
| `quota_exceeded` | more than 20 questions from one participant, or "I don't follow" on more than 100 steps | kept |
| `room_limit` | the room is full of items, activities, shown questions, region points (40000) or "I don't follow" steps (500) | kept |
| `not_admitted` | waiting for approval | kept |
| `bad_region` | the circled region of an `ask` is not a valid strokes value (shape, bounds, rounding, limits) or comes with step `*` | kept |
| `not_found`, `bad_request`, `unauthorized`, `forbidden` | HTTP and teacher errors | — |
| `window_too_long` | create: window longer than 3 hours | — |
| `room_too_large` | create: `size` above 60 | — |
| `turnstile_required` | create: no Turnstile token | — |
| `turnstile_failed` | create: siteverify refused the token (invalid, expired, spent, wrong action or hostname) | — |
| `unavailable` | create: Turnstile secret or limiter not configured, or siteverify unreachable (fails closed) | — |
| `room_exists` | create (one-way setup, §2.1): a room with that id already exists; nothing is changed | — |

**Close codes** (also in `protocol/close-codes.json`). "Retry" says whether a player may reconnect by itself (with backoff, still only inside the window).

| Code | Name | Meaning | Retry |
|---|---|---|---|
| 4400 | `bad_message` | protocol violation (malformed, oversize, unknown type, wrong version; on a learner socket, any first message other than `join`) | no |
| 4401 | `unauthorized` | teacher socket without a valid admin key, or no `auth` within 10 s | no |
| 4403 | `bad_key` | wrong learner key (or malformed pid), or no `join` within 10 s | no |
| 4404 | `room_not_found` | no such room (never created, or deleted) | no |
| 4409 | `superseded` | the same pid connected again elsewhere | no |
| 4410 | `room_expired` | the window is over / the room was deleted | no |
| 4423 | `room_closed` | the teacher closed the room | yes, slowly (≥ 30 s, with jitter) |
| 4425 | `too_early` | the window has not started (clock skew) | yes, at `window.from` |
| 4429 | `rate_limited` | too many messages | yes, after ≥ 60 s |
| 4430 | `room_full` | room size limit (60 connected, 200 participants ever, or 60 waiting) | yes, after ≥ 60 s |
| 4440 | `key_replaced` | the teacher replaced the key; this file no longer works | no |
| 4441 | `not_approved` | definite decline by the teacher (never "pending"; pending is a `waiting` welcome) | no |

The server tolerates 2 minutes of clock skew at both window edges.

## 6. Limits (constants, `src/limits.js`)

v1 rooms are sized for one class: text Q&A and polls, about 40 people, for up to 2 hours. Each cap leaves headroom over that target. Larger rooms will need a light sign-in for teachers in a later version.

| Limit | Value | Why |
|---|---|---|
| learner frame | 2048 bytes; an `ask` up to 40960 | a 500-character question in UTF-8 plus the envelope; an `ask` may carry a region of 2000 points |
| region | 20 strokes, 500 points each, 2000 in all; 40000 points per room | the review-notes shape of Egatari Studio; keeps the host's `state` small |
| reply | 200 characters | a short reply; longer answers belong in the lesson |
| "I don't follow" | one mark per participant and step; 100 steps per participant, 500 steps per room | |
| grouping | 50 questions per `group` message | |
| question / name / poll prompt / choice / activity label | 500 / 40 / 300 / 100 / 80 characters | text only |
| rate | bucket of 5 messages, one more every 2 s; closed after 10 dropped messages | a person types far slower |
| questions per participant | 20 | |
| concurrent learners per room | **60** | 40 + 50 % for late joiners and a second device |
| participants ever per room | **200** | 5× the class: a new browser or private window makes a new pid |
| waiting at once | 60 | the whole room may wait |
| questions per room | **400**; at most 30 shown at once | 10 per expected learner; 30 fit a projected screen |
| activities per room | 64; poll choices 2–12 | |
| teacher sockets | 4 | a laptop, a projector, a phone |
| window | **≤ 3 h**, starting ≤ 180 days ahead | a 2-hour lesson plus an hour of slack |
| grace for results | 0–168 h, default 24 h | time to download results |
| room creation | 5 per 60 s per sender (Workers Rate Limiting binding, by `CF-Connecting-IP`), plus Turnstile; the same for a one-way setup | |

`welcome.limits` gives learners the ones a player needs to shape its UI.

## 7. Player behaviour (informative; normative text is in the format spec)

1. Read `extensions.live`. If the time is outside `window` or the context forbids network access, make no request.
2. Show the notice ("From this file you can send questions and votes to the host through Live at live.egatari.org" / 「このファイルから、live.egatari.org のライブでホストに質問や投票を送信できます」) with a **Join / 参加する** button. Connect only after the learner taps it; remember the choice for this room only.
3. Generate `pid` once per room on the device. Send `name` only if the learner typed one.
4. Show activities in a pane outside the stage. In Studio, the player-side client listens to the `deck:pos` event (`detail.key` is the step key) to show a step's poll when that step is reached; `qa` is available for the whole window.
5. While connected, show a persistent indicator with Disconnect. Reconnect only for close codes marked "retry", with backoff; never outside the window.
6. Show every server-provided string as text (`textContent`), never as HTML.
6a. Never load Turnstile or anything else from the endpoint. Turnstile exists only on the service's create page; the learner endpoint does not use it.
7. Producers write a CSP `<meta>` into derivatives that carry `live`, with `connect-src` limited to the endpoint (`wss://live.egatari.org`).

### 7.1 The join page (`/join`)

Some devices cannot connect from the distributed file: a lesson opened inside a chat app's browser (for example Slack on iPhone), a file viewer that runs no scripts (iOS Files), a frame. For them the teacher page shows a **Join link / 参加用のリンク** with a Copy button:

```
https://live.egatari.org/join#room=<room>&key=<key>
```

- The room and the learner key are **only in the fragment**, which browsers never send, so they reach neither the server's request line nor any log. The page reads them with `location.hash`. Its own requests are `/join`, `/join.js`, `/join-core.js` and `/join.css`, with no query; no URL carries the key: the learner WebSocket is `/ws?room=` and the key goes in its first message, `join` (§3).
- The link is built from the room and the **current** learner key. After `rekey` the teacher page updates it and warns that links shared before stop working (the page then stops with 4440).
- Same data rules as a player (format spec live §2.3): it sends only `ask`, `vote`, `confused` (the learner's own tap), `name` (only if typed), `activities` and `ping`. The `pid` is random (16 bytes, base64url), kept in `localStorage` per room (key `egatari-live-pid:<room>`), in memory if storage is blocked. No telemetry; no third parties; every server string is shown with `textContent`. Same CSP as `/room` (`default-src 'none'; script-src 'self'; style-src 'self'; connect-src 'self' wss://<host>; img-src 'self'; base-uri 'none'; form-action 'none'; frame-ancestors 'none'`), with `referrer-policy: no-referrer`, `x-content-type-options: nosniff`, `x-frame-options: DENY`. No Turnstile.
- Before connecting it shows the notice 「このファイルから、live.egatari.org のライブでホストに質問や投票を送信できます」 / "From this file you can send questions and votes to the host through Live at live.egatari.org" and a **参加する / Join** button; it connects only after the tap (remembered for the tab in `sessionStorage`, so a reload reconnects). While joined, a persistent indicator with **Disconnect**; while waiting for approval, a waiting notice (and the name field, so the teacher can recognise the learner).
- Retry table, the same as the Studio player: never by itself after 4400, 4401, 4403, 4404, 4409, 4410, 4440 or 4441 (4441 and 4409 offer a manual "Try again"); 4423 after ≥ 30 s with jitter; 4425 at `window.from`; 4429 and 4430 after ≥ 60 s; network errors with backoff 1–30 s, only inside the window. The link does not carry the window, so before the first `welcome` the page does not know it: a network error is then retried at most 8 times before a manual "Try again", and 4425 waits ≥ 30 s, growing to 5 min.
- What it shows: the replies the host sent to this learner's questions (also after a reload: the room sends them again in `welcome`), an "I don't follow" toggle button only when the room declared a `confused` activity under `*` (sent with step `*`, since the page has no step on screen; a room with no activities set has none, and the page offers nothing that depends on the activities until the room has answered `activities`, also after each reconnect), the Q&A with a send box (the first `qa` activity, preferring one under `*`; with no activities set, activity `qa` under `*`), the questions the teacher marked "shown", and **all polls the room has activities for**, in declaration order, each with its prompt and its step: the activity's `label` if it has one, otherwise the step key ("whole lesson" for `*`, `s-xxx · step 1` for `s-xxx:0`), with the step key in a tooltip. The page has no deck position and the protocol has no notion of an "open" poll, so it cannot show only the current one; the learner answers the one the teacher points to. A `qa` declared under `*` is sent with step `*` (§3.2); a vote is sent with the poll's declared step key and the 0-based choice index.
- ja and en, from `navigator.language`, with a manual toggle (remembered in `localStorage`). Mobile first; it works from 320 px wide.

---

## 日本語の要約

Egatari Live は、配った Egatari ファイル（再生専用のファイル）から、そのまま授業の Q&A と投票に参加するための通信の約束です。ライブは、通信の約束とコードでは `room` と呼びます。

- **HTTP**：`POST /api/rooms` でライブを作る（ホストのページから。Cloudflare Turnstile のトークンが要る。送り手ごとに 1 分 5 ライブまで。ライブの時間は 3 時間まで（`window_too_long`）、人数の見込みは 60 人まで（`room_too_large`））。返るのはライブ ID `room`、参加の鍵 `key`（書き出すファイルに入る）、ホストの鍵 `adminKey`（一度だけ表示、ページのアドレスの `#` の後ろにだけ置き、ファイルには入れない。なくしたら作り直す）。結果は `GET /api/rooms/{room}/results` に `Authorization: Bearer <adminKey>` を付けて JSON（`{room, window, activities, responses}`）で受け取る。
- **エディタからの一方向の設定**（§2.1）：エディタ（Egatari Studio）は通信しない。エディタが 32 バイトの乱数 `setup` を作り、そこから `room` と `key` を SHA-256 で導き、`egatari-live-setup-v1:` で始まる 1 本の文字列（`{v, endpoint, room, key, setup, window, activities}` の JSON を base64url にしたもの）をホストに渡す。ホストはそれをライブを作るページに 1 回だけ貼り、Turnstile の確認を通す。サービスは `room` と `key` が `setup` から導いたものと一致するとき（比べるのは一定時間）だけ、その `room`・`key`・活動のとおりにライブを作る。同じ id のライブがあれば `409 room_exists` で断り、既にあるライブは変えない。ファイル（`room` と `key` だけ入っていて `setup` はない）を持っているだけではライブを作れない。前からのやり方（サービスが id を選び、ホストが設定を Studio に貼り戻す）も残る。
- **参加用のページ**：ファイルからつながらない端末（スマートフォンのチャットのアプリの中のブラウザ、ファイルを見るだけのアプリなど）のために、`/join#room=…&key=…` のリンクをホストのページに出す。ライブ ID と鍵は `#` の後ろにだけあり、サーバーには送られない。送るもの・決まり・つなぎ直し方はプレーヤーと同じ。投票は、ライブにあるものをすべて、段階の表示（活動の `label`。なければ段階の鍵。`*` は「ファイル全体」）と一緒に出す（このページには今の段階がなく、通信の約束にも「いま開いている投票」がないため）。ライブの活動は、新しい `activities` の問い合わせで受け取る（§7.1）。
- **参加者の WebSocket**：`/ws?room=`。参加の鍵と端末の id は、つないだ後の最初のメッセージ `join` で送る（アドレスに入れないので、プロキシやサーバーの記録に残らない）。10 秒以内に `join` が来なければ 4403 で切る。`join` より前のほかのメッセージは受け付けない（4400）。移行の間は、前の形 `/ws?room=&key=&pid=` も受け付ける（README「Deploy」の日付まで）。`file://` から開いたファイル（Origin が `null`）も受け付ける。送るのは活動の id・段階の鍵・質問の文または投票の選択・端末で作った乱数の id・（入力したときだけ）名前だけ。視聴の位置や時間などの記録は送らない。最初の接続の前に「参加する」を 1 回押してもらう。
- **活動の表示名**：活動（`qa`・`poll`）は任意で `label`（80 字まで。例「4 枚目『XML の壁』・段階 1」）を持てる。編集アプリが活動を作るときに書く表示のための字で、鍵や段階の鍵はそのまま。ホストのページと参加用のページは、段階の鍵の代わりにこれを出し（鍵は title の吹き出し）、結果の JSON の `activities` にも残る。`label` のない古い活動は段階の鍵（「s-xxx · 段階 1」）で出す。
- **ホストの WebSocket**：`/ws/teacher?room=`。最初のメッセージで `adminKey` を送る。ライブを開ける・閉じる、承認（待合）、参加の鍵の取り替え（古い鍵の人は切断）、質問の「読んだ・答えた・映す・隠す」、投票の集計。
- **質問とわからない**：質問（`ask`）には、送ったときに画面にあったステップ（`slideKey:stepKey`）と、任意で囲んだところ（`strokes`。舞台の座標、Studio の手書きメモと同じ形で 20 本・1 本 500 点・合わせて 2000 点まで）と、ファイルのバージョン（`sourceSha256`）が付く。質問はホストだけが見る。ホストは似た質問をまとめ（`group`・`ungroup`）、短い返事（`reply`。200 字まで）を送れる。返事は質問した人にだけ届き（まとめた質問なら質問した人みんなに）、ホストが選べば質問と一緒に全員に出る（`public`）。「わからない」（活動の種類 `confused`）は文のない一押しで、1 人 1 ステップに 1 回、取り消せる。ホストにはステップごとの人数だけが届き、参加者には何も届かない。
- **版**：すべてのメッセージに `v: 1`。知らない項目・知らない種類は拒否する。
- **承認**：待っている人には `welcome`（`status: "waiting"`）が届き、接続は切れない。4441 はホストが「断る」を選んだときだけで、「まだ待っている」の意味にはならない。
- **切断の番号**：4400 不正なメッセージ、4401 ホストの鍵がない、4403 鍵が違う、4404 ライブがない、4409 同じ id の新しい接続、4410 期限切れ、4423 ライブが閉じた、4425 まだ始まっていない、4429 送りすぎ、4430 満員、4440 鍵が替わった、4441 承認されなかった。
- **上限**：v1 のライブは 1 クラス分（文字の Q&A と投票、40 人ほど、2 時間まで）。1 通 2048 バイト、質問 500 字、名前 40 字、1 人 20 問、同時 60 人、延べ 200 人、ライブの質問 400 件、ライブの時間 3 時間まで（`src/limits.js` の定数）。もっと大きなライブには、のちの版で軽いサインインが要る。
- `protocol/` の Schema と例は MIT で、Studio に取り込める。
