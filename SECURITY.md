# Security

Egatari Live is the service behind live.egatari.org: participants of a Live send questions, poll answers and "I don't follow" marks from inside a distributed Egatari file, and the host reads them on the host page. What it stores, for how long and who sees what is in the README ([Privacy](README.md#privacy)); the limits on a Live and on creating one are in [Live size in v1](README.md#live-size-in-v1) and [Abuse controls on Live creation](README.md#abuse-controls-on-live-creation). The protocol, with its close codes and limits, is [PROTOCOL.md](PROTOCOL.md).

## Supported versions

Only the version deployed at live.egatari.org, which is the `main` branch of this repository, gets security fixes. There are no releases to patch separately. The players that join a Live are part of the Egatari files that hosts hand out; problems in them belong to [Egatari Studio](https://github.com/egatari/egatari-studio/security) (the player and the editor) or to [Egatari Viewer](https://viewer.egatari.org/).

## In scope

- Reading or changing another Live's settings, questions, votes or results without its host link, or joining a Live without its join code.
- Learning a participant's name, participant id or question text when the host has not shown it to everyone.
- The service storing or logging something the README says it does not (IP addresses, user agents, viewing position, timing or playback events).
- Getting around the Turnstile check or the per-sender limit on creating rooms, or making the service run code or load third-party content on the host or join pages.

Load tests and denial-of-service attempts against live.egatari.org are out of scope; please do not run them.

## Reporting a vulnerability

Please report security issues privately through GitHub's **Report a vulnerability** button (Security → Advisories) on <https://github.com/egatari/live>, rather than in a public issue. Include what you did, what you saw, and the impact; do not include other people's data. You should get a reply within two weeks. There is no bug bounty.

---

## 日本語

Egatari Live は live.egatari.org を動かすサービスです。ライブの参加者は、配られた Egatari ファイルの中から質問・投票の答え・「わからない」の印を送り、ホストはホストのページでそれを読みます。保存するもの・期間・見える人は README の「プライバシー」、ライブの大きさと作成の制限は「v1 のライブの大きさと悪用の対策」、通信の約束は [PROTOCOL.md](PROTOCOL.md) にあります。

- **対象のバージョン**：live.egatari.org で動いているもの（このリポジトリの `main`）だけを直します。プレーヤーは配られた Egatari ファイルの一部なので、その問題は [Egatari Studio](https://github.com/egatari/egatari-studio/security) へ。
- **対象**：ホスト用リンクなしで他のライブの設定・質問・投票・結果を読む・変える、参加コードなしで参加する、全員に表示していない名前・参加者の id・質問を知る、README が保存しないと書いているもの（IP アドレス・ブラウザの情報・視聴の位置や時間）が保存・記録される、ライブの作成の確認（Turnstile）や回数の上限を回避する、ホストや参加のページでコードを動かす・外のものを読み込ませる。live.egatari.org への負荷テストやサービス妨害の試みはしないでください。
- **報告**：公開の Issue ではなく、<https://github.com/egatari/live> の Security → Advisories の **Report a vulnerability** から非公開で報告してください。したこと・見えたこと・影響を書き、他の人のデータは含めないでください。2 週間以内に返事をします。報奨金はありません。
