---
paths:
  - "entrypoints/calibration.content/**"
  - "utils/calibration.ts"
  - "wxt.config.ts"
---

<!-- origin: 2026-12-02 — moved verbatim from AGENTS.md (each bullet records a failure already hit)
     review-by: 2027-06-01 — re-test with the rule removed; retire if not needed -->

# Calibration overlay

- `calibration.css` is web-accessible **without** `use_dynamic_url`, by decision (see the
  comment in `wxt.config.ts`): the only gain is that a site cannot probe for the file, and a
  failure would be an unstyled overlay that WXT reports nowhere. Revisit only with a manual
  check of the calibration overlay in Chrome and Brave before the store upload.
- **The calibration overlay must never take the pointer.** WXT's `position: "modal"` pins
  its container over the viewport, and that container used to be the target of every click,
  which the overlay then discarded as its own — calibrating did nothing. The container is
  `pointer-events: none` (only the bar opts back in), the pick is made from
  `document.elementsFromPoint` skipping whatever covers the viewport (manga sites lay a
  transparent ad layer over the page) and any empty element laid over a card or a row to
  make it clickable (lectorxd: `<a class="absolute inset-0">` over every chapter row), and a
  rejected click says why on screen. **A pick is checked before it can be saved**
  (`checkPick`): a name that also holds the chapter (lectorxd's `<h1>` is both, glued) or a
  chapter with no number is refused — a calibration replays with full confidence on every
  chapter, so a bad one records wrong readings until someone removes it from the
  dashboard's Extensión page.
