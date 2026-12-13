# manga-tracker-extension

Browser extension (MV3) of the local-first manga tracker. Talks only to
`manga-tracker-api`, on whichever loopback port that backend was installed on
(`utils/api/discovery.ts`; 5150 by default).
Sibling repo: `../manga-tracker-api` (its PLAN.md is the roadmap for both repos).
Full directory map: [docs/LAYOUT.md](docs/LAYOUT.md).

## Non-obvious locations

- `utils/detection/` — the pure detection pipeline (`detect.ts` → `readPage`).
- `utils/api/types.ts` — backend contract types, duplicated by hand.
- `utils/popup-model.ts` — every sentence the popup says, as plain functions.
- `.wxt/` (generated types) and `.output/` (build output, wiped by `wxt build`) — never edit.
  A stable unpacked copy is installed with `bun run install:local` (`scripts/install-local.ts`).

## Commands

- Test: `bun run test` (vitest, not `bun test`) · Single test: `bunx vitest run <file>`
- Lint: `bun run lint` · Format: `bun run format` · Typecheck: `bun run typecheck`
- Dev: `bun run dev` (HMR into `.output/chrome-mv3-dev/`) · Build: `bun run build`
- Live sites: `bun run check:sites [--backend http://127.0.0.1:<port>] [--only <host>]
  [--url <chapter url>]` — the real pipeline over `scripts/sites.json` (home pages only;
  someone's reading history never goes in the repo). Network, so never in CI: run it before a
  release and when a site stops tracking. "bloqueado" is a bot challenge the script cannot
  pass, not a detection failure; SPA sites (manhwaweb) render their title in JavaScript and
  read nothing here

> `typescript@7` is the native compiler (tsgo) — there is no `tsserver.js`, which is why
> `typescript-lsp@claude-plugins-official` stays disabled in `.claude/settings.json`.

## Area rules — read before touching these paths

Claude Code loads them automatically; other agents read the file first.

| Touching                                                                                              | Read                                  |
| ----------------------------------------------------------------------------------------------------- | ------------------------------------- |
| `utils/detection/**`, `detector.content.ts`, `detection-selectors`, `site-rules`, `remote-config`     | `.claude/rules/detection.md`          |
| `entrypoints/calibration.content/**`, `utils/calibration.ts`, `wxt.config.ts`                         | `.claude/rules/calibration.md`        |
| `background.ts`, `utils/api/**`, `outbox`, `message-handler`, `reading-gate`, covers, `wxt.config.ts` | `.claude/rules/background-backend.md` |

## Rules

- **Contract duplication**: `utils/api/types.ts` mirrors the API's Zod schemas by hand.
  A contract change in `manga-tracker-api` updates this file in the same commit.
- The background service worker is the only piece that does `fetch()` to the backend;
  popup and content scripts go through typed runtime messages (`utils/messages.ts`).
- Entrypoints stay thin (wiring only); logic lives in `utils/` where vitest can reach it;
  `utils/` never imports from `entrypoints/` (mirror of the API's routes/service split).
- The unpacked id must stay `cfjiinlnepkmlaafdclmlpjbmpofplop`: never remove or rotate
  `manifest.key` in `wxt.config.ts`. The private key (`extension-key.pem`) stays out of git.
  The **store** build is the one exception — `bun run zip:store` drops `key`, because the
  Web Store rejects a first upload that declares one ("key field not allowed in manifest")
  and assigns an id of its own. That is why the API's allowlist is a list (`EXTENSION_IDS`)
  and not a constant: the two ids coexist, **by decision** — a developer build and the store
  build installed side by side stay two extensions, which is what testing one against the
  other needs. See `docs/CHROME-WEB-STORE.md`.
- The backend's port is discovered in **5150–5159**, never assumed — a contract shared with
  the installer (details: `background-backend.md`).
- Manga-site host permissions are requested at runtime (`optional_host_permissions`),
  never added statically to the manifest. Tracking is opt-in per site: the popup requests
  the permission (user gesture) and the background registers the detector for that origin.
- What tracking a site means is said in the popup before the person agrees (the Web Store's
  prominent-disclosure rule, in force since 2026-08-01): what is read, and that it stays on
  this computer.
- Never edit `.wxt/**` or `.output/**`; never commit `.env*` or `*.pem`.

## Architecture

- `utils/detection/*` is pure (no `browser.*`, no `#imports`) — that is what makes the
  pipeline testable; effects live in `background.ts` / `message-handler.ts`.
- Cover resolution degrades level by level (`og:image` → hunt over the page → byte fetch in
  the worker → screenshot + crop): every level returns `null` on failure and detection
  carries on unaffected.

## Engineering standards

- Every feature ships with its tests (vitest; fake-browser via `wxt/testing/fake-browser`
  for `browser.*` APIs). Run `bun run lint` + `bun run typecheck` + `bun run test` before
  declaring work done; report real results.
- Handle errors explicitly at boundaries: the API client returns
  `ApiResult<T> = { ok: true; data } | { ok: false; error }` — no thrown exceptions
  cross the messaging boundary.
- UI strings are Spanish; code, identifiers and comments are English.

<!-- dev-harness:agreement:start -->
<!-- Written by `harness repo adopt` from dev-harness/standards/agreement.md. Edit it there, then adopt again. -->

## Working agreement

- **Language**: talk to the person in Spanish; code, identifiers, comments, commit messages and
  config files are in English.
- **Authorship**: commits, pull requests and issues carry only the person's identity — no
  co-author trailer, no "generated with" footer, no AI attribution anywhere.
- **Publishing**: commit, push, open or merge a pull request only when the person orders it; then
  on a branch, with Conventional Commits (`feat|fix|refactor|test|chore(scope): message`).
- **No cost**: nothing that costs money — a paid API key, credits, a plan, paid CI minutes —
  unless the person said so first.
- **Verify before you say**: run this repository's own checks and report what they really
  printed; name what stayed unverified.
- **Look it up, or ask**: for a third-party API read its official documentation instead of
  trusting memory; when a request can be read two ways, ask.

<!-- dev-harness:agreement:end -->
