# AGENTS.md — Egatari Live

Rules for anyone, human or AI agent, changing this repository. What the service does and what it keeps is in [README.md](README.md); the protocol is [PROTOCOL.md](PROTOCOL.md).

- This repository is Egatari Live (live.egatari.org: questions and polls, Cloudflare Workers with one Durable Object per room). The player that joins a Live, and the Viewer (viewer.egatari.org), are in Egatari Studio (`play/`), not here.
- Change the protocol first in PROTOCOL.md and `protocol/` (schema, close codes, fixture messages), then the code. Results are learner records: they stay in the room and are never written into an Egatari file (the `live` extension §3 in the spec).
- Keep the privacy promises of the README: no accounts, no cookies, no database outside the rooms, and the Live ID and join code of a join link only in the URL fragment.
- Tests: `npm ci && npm test` (vitest with Cloudflare's Workers test plugin, no network; also in CI).
- `wrangler.toml` is the development and test config; `wrangler.production.toml` is production (live.egatari.org). Keep the two in step. Deploying to production is done by the maintainer.
- Commit messages end with `Co-Authored-By:` lines only; no links to AI sessions or to private trackers. Never commit tokens or account settings.
