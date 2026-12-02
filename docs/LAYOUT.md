# Repository layout

Full map, moved verbatim from AGENTS.md (most of it is derivable by reading the tree; the
rules that must always hold stay in AGENTS.md and `.claude/rules/`).

- `entrypoints/` — WXT file-based entrypoints: `background.ts` (service worker),
  `detector.content.ts` (auto-detection) and
  `calibration.content/` (two-click calibration overlay in a Shadow DOM via
  `createShadowRootUi`); all content scripts are `registration: "runtime"`, injected on
  demand. `popup/` (React)
- `utils/` — shared logic (auto-importable dir, but imports are explicit via `#imports`/`@/`)
  - `utils/api/` — backend contract types (hand-duplicated), fetch client, and
    `discovery.ts` (finds the backend's port and caches it in `storage.session`)
  - `utils/detection/` — pure detection pipeline: `detect.ts` (`readPage`: calibration or
    curated selectors → heuristics fed the site's rule and theme), `config.ts` (the
    heuristic's vocabulary and thresholds, compiled defaults plus the backend's additions),
    `themes.ts` (Madara, MangaThemesia… recognised by markup), `page-signals.ts`,
    `heuristics.ts`, `site-rule.ts` (reading one rule; aliases)
  - `utils/remote-config.ts` — the backend's extension config (tuning, themes, notices,
    reading settings), cached and validated field by field
  - `utils/tracking-prefs.ts` — pause, private windows, dismissed notices (`storage.local`)
  - `utils/badge.ts` — the toolbar badge per tab, from the detection log
  - `utils/reading-gate.ts` — "lectura real": when a page counts as read
  - `utils/popup-model.ts` — every sentence the popup says, as plain functions
  - `utils/message-handler.ts` — background business logic (entrypoint stays thin)
  - `utils/site-registration.ts` — runtime registration of the detector per granted origin
  - `utils/detection-log.ts` — last detection per tab (in-memory), feeds the popup diagnosis
  - `utils/outbox.ts` — readings the backend was not reachable for, in `storage.local`, until
    it is
  - `utils/detection-selectors.ts` — which selectors detection uses on a site: its
    calibration (cached for when the backend is away), else the curated rule
  - `utils/calibration.ts` — selector generation for the overlay (@medv/finder,
    round-trip validated)
  - covers — `detection/cover-hunt.ts` (hunt over the page), `cover-capture.ts` (byte fetch
    in the worker), `cover-pixels.ts` (screenshot + crop), `base-domain.ts` (permission is
    granted per base domain: cover CDNs live on sibling subdomains)
- `wxt.config.ts` — manifest definition (permissions, fixed `key` for the stable id)
- `.wxt/` — generated types (`wxt prepare`); never edit, gitignored
- `.output/` — build output; `chrome-mv3-dev/` (dev) and `chrome-mv3/` (build), gitignored.
  `wxt build` wipes this directory, so a stable copy is loaded unpacked instead: `bun run
  install:local` (`scripts/install-local.ts`) swaps the build into the `extension` folder
  beside the backend's data — `~/Library/Application Support/MangaTracker/` on macOS,
  `%APPDATA%\MangaTracker\` on Windows
