# Egatari Live

Part of the Egatari project ([Egatari Studio](https://github.com/egatari/egatari-studio), [egatari.org](https://egatari.org/)); the reference implementation behind live.egatari.org.
（Egatari プロジェクトの一部（[Egatari Studio](https://github.com/egatari/egatari-studio)・[egatari.org](https://egatari.org/)）。live.egatari.org を動かす参照実装です。）

Egatari Live lets participants ask questions and answer polls from inside a distributed Egatari file, without scanning a code or opening another app. The host creates a Live on this service's page, pastes its settings (Live ID, join code, live time) into Egatari Studio (**Export ▾ → Distribute with Live (questions and polls)…**), and hands out the Egatari file (play only). During the live time, a player that implements the `live` extension shows a **Join** button; after one tap the file joins the Live. (In the protocol and the code a Live is a *room*, and the join code is the learner *key*.)

For devices that cannot connect from the file (a file opened inside a chat app's browser such as Slack on iPhone, a file viewer that runs no scripts such as iOS Files), the host page also gives a **join link**, `https://live.egatari.org/join#room=…&key=…`, that participants open in a browser. The Live ID and join code are only in the fragment, so they never reach the server or its logs; the page speaks the same learner protocol with the same data rules (PROTOCOL.md §7.1).

It runs on Cloudflare Workers with one Durable Object per Live, using the WebSocket Hibernation API so that idle Lives cost nothing. There is no database outside the Lives, no R2, no accounts and no cookies.

- Protocol: [PROTOCOL.md](PROTOCOL.md), with the JSON Schema, close codes and fixture messages in [`protocol/`](protocol/).
- Format extension: [the `live` extension](https://egatari.org/extensions/live) in the Egatari spec.

## Privacy

**What is stored, in the Live's Durable Object only:**

- the Live settings: Live time, grace period, open/closed, approval setting, the join code, a SHA-256 hash of the host link's secret (the *teacher key* in the protocol; the secret itself is never stored), and the activities if the host gave them;
- for each participant: the random participant id generated on the participant's device, the name only if the participant typed one, whether they are admitted, waiting or declined, and how many questions they asked;
- each question (text, activity, step key, time, participant id, name if any, and the host's flags; the area the participant circled on the slide and the file's version hash, if the player sent them; the host's group and reply), each participant's last vote per poll, and each participant's "I don't follow" mark per step (on or taken back, with its time; no text).

**Hosts, when creating a Live:** the sender's IP address is used for the per-sender creation limit (the Workers Rate Limiting binding counts it in memory at Cloudflare for a minute; this service stores nothing) and is passed to Cloudflare Turnstile's verification together with the token. The create page loads the Turnstile widget from challenges.cloudflare.com; no other page does.

**What is not stored or sent:** no IP addresses stored, no user agents, no viewing position, timing or playback events, no telemetry of any kind. The player sends only what an activity needs. Observability (request logs) is turned off in `wrangler.toml`.

**How long:** a Live and everything in it is deleted by a Durable Object alarm at the end of its Live time plus the grace period (24 hours by default, at most 7 days), so that the host can download the results. After that there is nothing left to recover. Participants are disconnected when the Live time ends.

**Who sees what:** questions are visible to the host only, unless the host marks one **show to everyone** or replies with **Also show to all participants**; shown questions (and such replies) reach participants without any name or participant id. Any other reply reaches only the participant who asked. "I don't follow" reaches the host as a count per step and never reaches other participants. Results belong to the host and are downloaded as JSON from the host page.

## Live size in v1

v1 Lives are for one class: text Q&A and polls, about 40 people, for up to 2 hours. The caps leave some headroom: 60 participants connected at once, 200 participants ever, a Live time of at most 3 hours, 400 questions (see PROTOCOL.md §6 for the reasons). A request for a larger Live is refused with `room_too_large` or `window_too_long`. There are no accounts in v1; **larger Lives will need a light sign-in for hosts later.**

## Abuse controls on Live creation

Anyone can open the create page, so creating a Live needs:

1. **Cloudflare Turnstile.** The create page shows the widget; `POST /api/rooms` verifies the token server-side with siteverify, using the Worker secret `TURNSTILE_SECRET` (never in the repo). The public site key is the var `TURNSTILE_SITEKEY` in `wrangler.toml`. The host page (which holds that secret) and participants never load Turnstile. If the secret is missing, creation fails closed (`503 unavailable`).
2. **A per-sender rate limit**: 5 Lives per 60 s per `CF-Connecting-IP`, with the [Workers Rate Limiting binding](https://developers.cloudflare.com/workers/runtime-apis/bindings/rate-limit/) (`CREATE_LIMITER` in `wrangler.toml`). It was chosen over a Durable Object counter because Miniflare implements it locally (so it is tested offline), it keeps no state of ours, and it costs nothing extra. Its counts are per Cloudflare location and eventually consistent, so it is a brake, not an exact quota.
3. **An extra layer, recommended:** a Cloudflare rate-limiting rule (WAF) on `POST /api/rooms`, and a usage alert on the account.

For tests and offline development the server answers Cloudflare's documented Turnstile **test secrets** (`1x…AA` always passes, `2x…AA` always fails, `3x…AA` token already spent) locally, without network; with an empty site key the create page sends Cloudflare's dummy test token, which a production secret rejects. Copy `.dev.vars.example` to `.dev.vars` for `npm run dev`.

## Using it

1. **Recommended, one way:** in Egatari Studio's **Distribute with Live (questions and polls)…**, make the Live ID and join code there, set the live time and the questions and polls, and copy the one string it shows. Open the service page (`https://live.egatari.org/`), paste the string once, pass the check and **Create this Live** (then step 2; skip step 3: there is nothing to paste back, and the file you export from Studio already carries the join code). Studio itself never connects to the service. The string holds a setup secret that is not in the Egatari file, so a copy of the file alone cannot be used to create the Live (PROTOCOL.md §2.1).

   **The earlier way:** open the service page, under **Create without a string from Egatari Studio** set the live time (start and end, up to 3 hours), choose **Use a waiting room** if only people you admit may join, pass the check, and **Create Live**.
2. **Bookmark the host link** that appears (`…/room#room=…&admin=…`). It is shown once; if it is lost, create a new Live.
3. Copy **Settings to paste into Egatari Studio** (server, Live ID, join code, live time) into Egatari Studio's **Distribute with Live (questions and polls)…**, and export the Egatari file (play only). When you hand it out, paste the **Text to share** (Copy button on the host page, in the page's language) next to the file: computers download the file and open it in a browser, phones and tablets open the join link (iPhone and iPad cannot run a downloaded HTML file; chat apps such as Slack may not preview a large file).
4. During the Live, keep the host page open: **End Live** or **Reopen Live**, admit participants from the waiting room (**Admit**, **Decline**, **Admit all**), mark questions read, answered, show to everyone or hidden, group similar questions and send a short reply (to the askers only, or also to all participants), watch poll tallies and the "I don't follow" count per step.
5. If a participant's device cannot join from the file, send them the **Join link** (Copy button on the host page). They open it in a browser, tap **Join**, and see the question box, an **I don't follow** button, your replies to their questions, the questions you show to everyone, and all the Live's polls (each labelled with where it is in the file, e.g. "Slide 4 'XML の壁', step 1", or its step key for activities made before labels existed, since the page has no slide position: tell them which poll to answer).
6. If the file leaks, **Change join code**: everyone who joined with the old code is disconnected; export again with the new code, and share the new join link (old join links stop working too).
7. After the Live, **Download results (JSON)** before the time to keep results ends.

## Development

```sh
npm ci --ignore-scripts
npm test          # vitest + @cloudflare/vitest-plugin, fully local (Miniflare/workerd)
npm run dev       # wrangler dev on http://localhost:8787
```

Dependencies are pinned to exact versions. The tests cover creation and joining, a wrong join code, join code replacement, approval, close and reopen, the expiry alarm, the rate limits (messages and Live creation), oversize messages, `Origin: null`, host endpoints without that secret, the results shape, hibernation, Turnstile (missing, failed and passed tokens; the siteverify call with an injected fetch), the v1 caps, the pages' CSPs, the join page (its headers and files, the join link on the host page before and after rekey, its retry table, and its client core driven against a running Live: join, ask→ack, vote→ack, waiting→admitted, 4440 stops, 4423 retries, and that no URL carries the key or the pid), the participant's `join` message (nothing accepted before it, 4403 after 10 s without it, the cap on sockets that have not joined, the transition form), and that every fixture in `protocol/` validates against the schema. No test touches the network.

### Dependencies and supply chain

- **Node floor:** 22.23.4, 24.22.1 or 26.12.1 or later on the same line (the 2026-10-20/21 Node security release); Node 20, 23 and 25 are end-of-life. `engines` in `package.json` says so (npm warns, it does not refuse). CI asks `actions/setup-node` for `'>=22.23.4 <23'` and `'>=24.22.1 <25'`, not a bare `22` / `24`: those took the runner's cached 22.23.3 and 24.21.0 (2026-10-23).
- **Dependabot cooldown:** `.github/dependabot.yml` proposes a new npm release only after it has been public for 7 days (14 for a major version), and a new action release after 7 days. Security updates are not delayed.
- **No install scripts:** CI installs with `npm ci --ignore-scripts`; use the same locally. The packages with an install script are `esbuild` and `workerd` (both `postinstall: node install.js`, in two copies each, under `wrangler` and `@cloudflare/vitest-plugin`) and `fsevents` (optional, macOS only). None is needed: esbuild and workerd find their binary in the platform package (`@esbuild/<os>-<arch>`, `@cloudflare/workerd-<os>-<arch>`, optional dependencies) at run time, and the scripts only check it or copy it to start faster. The tests and `wrangler dev` run this way. If a future version needs one, add `npm rebuild <package>` for that package alone after `npm ci --ignore-scripts`. Check the list after each update: `npm query ':attr(scripts, [install]), :attr(scripts, [preinstall]), :attr(scripts, [postinstall])'`.
- **Overrides:** `undici` 7.30.1 and `zod` 4.6.7 are forced in `package.json` `overrides`, because `@cloudflare/vitest-plugin` and `miniflare` pin versions with advisories (undici up to 7.30.0, zod below 4.6.6). Remove each override once the pinned versions move past them (`npm ls undici zod`). All of this is dev-only: the Worker has no runtime dependencies.

## Deploy (for the maintainer)

Deploying is done by hand after the end-to-end tests with Studio pass.

1. Sign in, if this machine is not signed in yet: `npx wrangler login`.
2. **Turnstile widget.** In the Cloudflare dashboard → Turnstile → Add widget: name "Egatari Live", hostname `live.egatari.org` (add `localhost` too if you want to try the real widget with `wrangler dev`), mode "Managed". Copy the site key and the secret key.
   - Put the site key in `wrangler.toml`: `TURNSTILE_SITEKEY = "<site key>"` (it is public).
   - Store the secret as a Worker secret (it is never written to the repo): `npx wrangler secret put TURNSTILE_SECRET` and paste the secret key.
3. Production settings live in `wrangler.production.toml` (a copy of `wrangler.toml` with the `live.egatari.org` route as a Custom Domain, `PUBLIC_ORIGIN` and the Turnstile site key; `wrangler.toml` stays the development and test config). The zone `egatari.org` must be in the same Cloudflare account. With `custom_domain = true`, `wrangler deploy` creates the DNS record and the certificate itself; no manual DNS entry is needed. The account id is passed at deploy time, not committed.
4. `npm ci --ignore-scripts && npm test && CLOUDFLARE_ACCOUNT_ID=<account id> npx wrangler deploy -c wrangler.production.toml` (Workers paid plan; Durable Objects use the SQLite backend via the `v1` migration).
5. Check:

   ```sh
   curl -s https://live.egatari.org/api/health
   # {"v":1,"ok":true,"service":"egatari-live"}
   curl -sI https://live.egatari.org/ | grep -i content-security-policy
   # the participant join page: strict CSP, no third party
   curl -sI https://live.egatari.org/join | grep -i -E 'content-security-policy|x-frame-options|referrer-policy'
   # content-security-policy: default-src 'none'; script-src 'self'; style-src 'self'; connect-src 'self' wss://live.egatari.org; img-src 'self'; base-uri 'none'; form-action 'none'; frame-ancestors 'none'
   # Live creation without a token must be refused:
   curl -s -X POST https://live.egatari.org/api/rooms -H 'content-type: application/json' \
     -d '{"window":{"from":"2030-01-01T09:00:00Z","to":"2030-01-01T10:00:00Z"}}'
   # {"v":1,"error":"turnstile_required",...}
   ```

   Then create one Live from the page in a browser to see the widget pass.

6. Recommended extra layer: a Cloudflare rate-limiting rule on `POST /api/rooms` (e.g. 10 per minute per IP), and a usage alert on the account, since Live creation needs no account.

### Changing the participant socket: key and pid in the first message (2026-11)

Participants used to put the key and the pid in the socket URL (`/ws?room=&key=&pid=`), where proxies and server logs could keep them. They now send them in the first message, `join` (PROTOCOL.md §3). Egatari files already handed out carry the old player and cannot be updated, and a Live may start up to 180 days after it was created, so the server accepts both forms for a while:

1. **Deploy this server first.** It accepts the new form and, for the transition, the old one (`Room.joinByQuery`). Nothing changes for players already out there.
2. **Then release Egatari Studio v0.6.6** (its player and the Egatari Viewer send `join`). Files exported from it never put the key in a URL.
3. **Remove the old form** (`joinByQuery`, the `key`/`pid` branch in `Room.fetch`, the transition note in PROTOCOL.md §3 and its test) **no earlier than 181 days after the Studio release in step 2**: by then every Live that a file exported before it could join has ended. Removal date: on or after 2027-05-08 (Studio v0.6.6 was released on 2026-11-08). An editor saved before v0.6.6 (`editor.html` kept offline) still exports the old player until it is updated; after the removal such a file gets 4403.

To opt out of Wrangler's own usage metrics on the maintainer's machine: `npx wrangler telemetry disable`.

## License

The service (everything outside `protocol/`) is licensed under the **GNU Affero General Public License v3.0** ([LICENSE](LICENSE)); if you run a modified version as a network service, you must offer its source to its users. The protocol files in [`protocol/`](protocol/) (schema, close codes, fixtures) are **MIT** ([protocol/LICENSE](protocol/LICENSE)) so that players and editors such as Egatari Studio can vendor them.

---

## 日本語

**Egatari プロジェクトの一部（[Egatari Studio](https://github.com/egatari/egatari-studio)・[egatari.org](https://egatari.org/)）。live.egatari.org を動かす参照実装です。**

Egatari Live は、配った Egatari ファイルの中から、参加者が質問し、投票に答えられるようにするサービスです。QR コードを読んだり別のアプリを開いたりする必要はありません。ホストはこのサービスのページでライブを作り、その設定（ライブ ID・参加コード・ライブの時間）を Egatari Studio の **エクスポート ▾ →「ライブ（質問・投票）を付けて配る…」** に貼って、Egatari ファイル（再生のみ）を配ります。ライブの時間のあいだ、`live` 拡張に対応したプレーヤーは「参加する」のボタンを出し、1 回押すとライブにつながります（通信の約束とコードでは、ライブは room、参加コードは参加者の key と呼びます）。

ファイルからつながらない端末（Slack などチャットのアプリの中のブラウザで開いたとき、iOS の「ファイル」のようにスクリプトを動かさないアプリ）のために、ホストのページは**参加用リンク** `https://live.egatari.org/join#room=…&key=…` も出します。参加者はこれをブラウザで開きます。ライブ ID と参加コードは `#` の後ろにだけあるので、サーバーにもログにも届きません。通信の約束と送るものの決まりはプレーヤーと同じです（PROTOCOL.md §7.1）。

Cloudflare Workers の上で、1 ライブに 1 つの Durable Object を使い、WebSocket Hibernation で待ち時間には課金されません。ライブの外のデータベース、R2、アカウント、Cookie はありません。

### プライバシー

- **保存するもの（そのライブの Durable Object の中だけ）**：ライブの設定（ライブの時間・猶予・開閉・承認の設定・参加コード・ホスト用リンクの秘密の値（通信の約束では teacher key）のハッシュ。その値そのものは保存しない・ホストが入れた活動）。参加者ごとに、端末で作った乱数の id、入力したときだけ名前、承認の状態、質問の数。質問（文・活動・ステップの鍵・時刻・参加者の id・名前・ホストの印。プレーヤーが送ったときは、スライドの上で囲んだところとファイルのバージョンのハッシュ。ホストのまとめと返事）と、投票ごとの最後の 1 票と、ステップごとの「わからない」の印（押した・取り消した、と時刻。文はない）。
- **ホストがライブを作るとき**：送り手の IP アドレスを、作成の回数の上限（Cloudflare の Rate Limiting がメモリ上で 1 分数えるだけで、このサービスは保存しない）と、Cloudflare Turnstile の確認に使います。Turnstile を読み込むのはライブを作るページだけです。
- **保存も送信もしないもの**：IP アドレスの保存、ブラウザの情報、視聴の位置や時間・再生の操作、そのほかの利用状況の記録は一切ありません。リクエストのログも切ってあります。
- **期間**：ライブとその中身は、ライブの時間の終わりから猶予の時間（既定 24 時間、最大 7 日）が過ぎると、Durable Object の alarm で消えます。消えた後は取り戻せません。ライブの時間が終わると参加者の接続は切れます。
- **見える人**：質問はホストだけが見ます。ホストが「全員に表示」にした質問と、「参加者全員にも見せる」を付けて返事をした質問（と返事）だけが、名前も id も付けずに参加者に届きます。ほかの返事は、質問した人にだけ届きます。「わからない」は、ステップごとの人数としてホストにだけ届き、ほかの参加者には届きません。結果はホストのもので、ホストのページから JSON でダウンロードします。

### 使い方

1. **おすすめ（一方向）**：Egatari Studio の「ライブ（質問・投票）を付けて配る…」でライブ ID と参加コードを作り、ライブの時間と質問・投票を決めて、出てくる 1 本の文字列をコピーする。サービスのページにその文字列を 1 回だけ貼り、確認を済ませて「このライブを作る」（このあと 2. へ。3. の貼り戻しは要らない。Studio でエクスポートするファイルには参加コードがもう入っている）。Studio 自体はサービスに接続しない。文字列には Egatari ファイルに入らない秘密の値が入っているので、ファイルを持っているだけではそのライブを作れない（PROTOCOL.md §2.1）。

   **前からの方法**：サービスのページの「Egatari Studio の文字列を使わずに作る」でライブの時間（開始と終了。3 時間まで）を決め、ホストが許可した人だけにするなら「待機室を使う」をオンにし、確認を済ませて「ライブを作る」。
2. 表示されるホスト用リンク（`…/room#room=…&admin=…`）を**すぐブックマークする**。一度しか表示されず、なくしたらライブを作り直す。
3. 「Egatari Studio に貼る設定」（接続先・ライブ ID・参加コード・ライブの時間）を Egatari Studio の「ライブ（質問・投票）を付けて配る…」に貼り、Egatari ファイル（再生のみ）をエクスポートする。
4. ライブの間はホストのページを開いておく：「ライブを終える」「ライブを再開」、待機室の「許可」「許可しない」「全員を許可」、質問の「既読・回答済み・全員に表示・非表示」、似た質問をまとめる、短い返事（質問した人にだけ、または参加者全員にも）、投票の集計、ステップごとの「わからない」の人数。
5. ファイルから参加できない端末の人には「参加用リンク」を送る（ホストのページのコピーのボタン）。ブラウザで開いて「参加する」を押すと、質問の欄、「わからない」のボタン、自分の質問への返事、全員に表示した質問、このライブのすべての投票が出る（このページには今のスライドがないので、投票にはファイルのどこか（例「4 枚目『XML の壁』・ステップ 1」。表示名のない古い投票ではステップの鍵）を添えて全部出す。どれに答えるかは口で伝える）。
6. ファイルが外に出たら「参加コードを変更」。古い参加コードで参加していた人は切断されるので、新しい参加コードでエクスポートし直し、新しい参加用リンクを配る（古いリンクも使えなくなる）。
7. ライブの後、結果を残す時間が終わる前に「結果をダウンロード（JSON）」。

### v1 のライブの大きさと悪用の対策

- v1 のライブは 1 クラス分です（文字の Q&A と投票、40 人ほど、2 時間まで）。上限は少し余裕を持たせて、同時 60 人・延べ 200 人・ライブの時間 3 時間・質問 400 件。もっと大きなライブは `room_too_large`・`window_too_long` で断ります。v1 にはアカウントがなく、**大きなライブには、のちにホストの軽いサインインが要ります。**
- ライブを作るには Cloudflare Turnstile の確認が要り（秘密の鍵は Worker の secret `TURNSTILE_SECRET`、サイトキーは `wrangler.toml` の `TURNSTILE_SITEKEY`）、送り手ごとに 1 分 5 ライブまでです（Workers の Rate Limiting。手元のテストでも動くのでこれを選んだ）。Cloudflare の rate limiting のルールも重ねて使うことを勧めます。

### 開発とデプロイ

`npm ci` のあと `npm test` で、手元だけでテストが通ります（Miniflare / workerd）。デプロイは Studio との通しのテストが通った後に手で行います（上の英語の「Deploy」の手順）。Cloudflare のダッシュボードで Turnstile のウィジェットを作り（ホスト名 live.egatari.org、試すなら localhost も）、秘密の鍵は `npx wrangler secret put TURNSTILE_SECRET` で入れます（会話のできるターミナルで）。本番の設定は `wrangler.production.toml`（`routes` の custom domain・`PUBLIC_ORIGIN`・サイトキー入り。`wrangler.toml` は開発とテスト用のまま）で、`CLOUDFLARE_ACCOUNT_ID=<アカウントの ID> npx wrangler deploy -c wrangler.production.toml` とすると、DNS の記録と証明書は自動で作られます。アカウントの ID はリポジトリに入れません。

**参加者の接続の変更（2026-11）。** 参加コードと端末の id を、接続のアドレス（`/ws?room=&key=&pid=`）でなく、つないだ後の最初のメッセージ `join` で送るようにしました（プロキシやサーバーの記録に残らないように。PROTOCOL.md §3）。配った Egatari ファイルは古いプレーヤーのままなので、しばらくは両方の形を受け付けます。順番は、(1) このサーバーを先にデプロイする、(2) その後で Egatari Studio v0.6.6 を出す、(3) 前の形（`Room.joinByQuery`）を消すのは、(2) から 181 日より後（ライブは作ってから 180 日先まで始められるため）。消してよいのは 2027-05-08 以降（Studio v0.6.6 は 2026-11-08 に出た）。くわしくは英語の「Deploy」の節。

### ライセンス

サービス本体（`protocol/` の外）は **GNU AGPL-3.0**、`protocol/` の Schema・切断の番号・例のメッセージは Studio などが取り込めるように **MIT** です。
