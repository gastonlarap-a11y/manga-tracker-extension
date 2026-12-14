---
paths:
  - "utils/detection/**"
  - "utils/detection-selectors.ts"
  - "utils/site-rules.ts"
  - "utils/remote-config.ts"
  - "entrypoints/detector.content.ts"
  - "scripts/check-sites.ts"
---

<!-- origin: 2026-12-02 — moved verbatim from AGENTS.md (each bullet records a failure already hit)
     review-by: 2027-06-01 — re-test with the rule removed; retire if not needed -->

# Detection pipeline

- **Detection works with the backend away** (`utils/detection-selectors.ts`): a site's
  calibration is cached per domain as last seen, and a curated rule's selectors stand in
  when there is none. Without that, a calibrated site fell back to the heuristics that had
  failed there, and its readings never reached the outbox.
- Detection never auto-sends below the confidence threshold (0.7 compiled; the backend may
  move it, globally or per site), and a page without a chapter marker in its URL
  (catalog/home pages) is never reported — unless a site theme's reader marker is on it:
  MangaThemesia carries the chapter mid-segment (`/<slug>-capitulo-12/`), where no URL
  pattern looks.
- **A page the site answered with an error is never a reading** (`servedAsError`, from the
  navigation entry's `responseStatus`, only while the address is still the one loaded). A
  chapter whose address the site changed still renders its not-found page, under the site's
  name and with the chapter in the URL: Olympus' 404 became a card named "Olympus Scanlation".
  For the same reason a name that is only the site's branding once cleaned ("Olympus
  Scanlation | Lee cientos de cómics…") is skipped like the raw branding is.
- **The heuristic is tunable from the backend, by addition only** (`utils/detection/config.ts`
  ← `GET /api/extension-config`). Words, URL patterns, section names and prefixes from the
  backend are added to the compiled ones; numbers replace theirs within bounds; anything
  malformed is dropped on its own. A remote edit can teach, never remove — "capítulo" taken
  away would stop every site at once. Everything remote is data the compiled code interprets,
  never code: MV3 forbids it and the Web Store reviews for it.
- **Precedence on a page: calibration > the site's curated selectors > its theme > the
  generic heuristic.** A theme or rule only _hints_ (`PageHints`): a heading, a series link,
  a reader marker; the heuristic still decides. The chapter and the name may come from
  different places: a hinted series link names the manga (a chapter heading abbreviates it on
  some sites), and a heading that is the chapter alone ("Capitulo 48", Madara) gives the
  number and leaves the name to the next source.
- **A series link is a parent of the chapter, the one a theme or rule points at, or a sibling
  the page title vouches for** (heavenmanga: `/manga/leer/<id>` links to `/manga/<slug>`). A
  sibling needs the chapter's first path segment and a title that names it followed by where
  a name ends — so "Solo Leveling" in a sidebar cannot claim "Solo Leveling Ragnarok Capítulo
  5". A link to a section (`/manga/`) is never a series.
- **What this extension knows about individual sites comes from the backend** (`utils/site-rules.ts`
  ← `GET /api/site-rules`), never compiled in. Publishing here costs a Chrome Web Store review,
  so a regex for one new site used to mean days of waiting; the backend ships with the desktop
  app and lands on the machine at its next update. Rules are cached for 6h and refreshed on
  `onInstalled`/`onStartup` — **a detection never waits on the network for them**, and with no
  cache at all everything degrades to the generic heuristics. A rule belongs in the backend's
  catalogue, not here.
- **The series identity has three sources, in this order: a curated rule from the backend, the
  page's own anchor (`seriesUrlFrom`), then the chapter path (`seriesUrlFromChapterPath`).**
  A rule matched through an alias reads the URL as if it were on the rule's domain, so a site
  moving does not split its series into a card per domain.
  A rule that _composes_ an identity rather than finding one carries `navigable: false`, and
  that URL is kept away from the cover hunt: it fetches the series page, and asking a site for
  an address it never published reads as "this manga has no cover". The anchor alone
  found almost nothing — measured, 1045 of 1047 stored events carried no series key — and
  without a key the only identity a series has is its title, so one bad title does not make
  one junk card: it merges every reading that arrives under the same wrong name. The path
  fallback returns `null` rather than guess (a reader at the site root, or a chapter id
  sitting before the series), because a key two different series share is worse than none.
