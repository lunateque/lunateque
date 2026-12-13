systems and backend work in rust, python and go.

by day i work on financial data services - clickhouse, postgres, elasticsearch, that sort of stack.

almost everything here exists for my own use, usually because existing tools felt bloated or treated windows as an afterthought. i build a lot with ai agents, and hrn came out of getting tired of juggling them across half a dozen terminal tabs.

- [hrn](https://github.com/hrn-rs) - multi-agent orchestration daemon in rust and a native gpu desktop client ([hrn-desk](https://github.com/hrn-rs/hrn-desk), built on [gpui-hrn](https://github.com/hrn-rs/gpui-hrn)) that drives claude, codex, agy, hrn and shells from one place. made for my own workflow and used daily.
- [timbre](https://github.com/gettimbre) - post-quantum-encrypted personal music platform in rust. std-only kernel, removable modules, out-of-process source plugins (mit sdk), cross-source playback fallback and a native gpu client.

<details>
<summary>see more</summary>

- [tg-cli](https://github.com/lunateque/tg-cli) - minimal telegram userbot cli backed by a persistent local mtproto daemon
- [trawl](https://github.com/lunateque/trawl) - how i get music into my library (python)
- [agy-kit](https://github.com/lunateque/agy-kit) - to get the telemetry i needed out of antigravity cli (go)
- [quackiso](https://github.com/lunateque/quackiso) - query iso 20022 (camt/pacs/pain) messages as sql in duckdb
- upstream: [duckdb/community-extensions](https://github.com/duckdb/community-extensions/pulls?q=author%3Alunateque+is%3Amerged) · [opensanctions/yente#1283](https://github.com/opensanctions/yente/pull/1283) · [GoPlasmatic/MXMessage#5](https://github.com/GoPlasmatic/MXMessage/pull/5)

and some stuff that stays private:
- blotter - my finances, study notes and a personal tutor in one place
- dogear - a study helper for fellow aitu students (web app + browser extension)
- mandate - my own auth and vault, plus a broker that keeps raw credentials away from ai tools

</details>

now: getting my head around olap / oltp internals and going deeper into lower-level programming.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/activity-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/activity-light.svg" />
    <img alt="commit activity (github + gitlab)" src="./assets/activity-dark.svg" width="100%" />
  </picture>
</p>

[lunateque.com](https://lunateque.com) · [telegram](https://t.me/lunateque) · me@lunateque.com
