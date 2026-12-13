---
paths:
  - "entrypoints/background.ts"
  - "utils/api/**"
  - "utils/outbox.ts"
  - "utils/message-handler.ts"
  - "utils/reading-gate.ts"
  - "utils/tracking-prefs.ts"
  - "utils/cover-*.ts"
  - "utils/detection/cover-*.ts"
  - "wxt.config.ts"
---

<!-- origin: 2026-12-02 — moved verbatim from AGENTS.md (each bullet records a failure already hit)
     review-by: 2027-06-01 — re-test with the rule removed; retire if not needed -->

# Background worker and the backend connection

- **The backend's port is discovered, never assumed.** The search is bounded by a contract
  with the installer: **ports 5150–5159** (`utils/api/ports.ts`), and a candidate only counts
  if `GET /health` returns `service: "manga-tracker-api"`. That name is mandatory on every
  port except 5150, where a bare `{status:"ok"}` is still accepted so a backend older than
  that field keeps working. `host_permissions` is generated from that same range — one
  `http://localhost:<port>/*` per port, since 0.1.4; it used to be `http://localhost/*`, every
  port on the machine. Widening the range means changing it in the installer too, and it is a
  new Web Store version.
- **A reading the backend was not there for is kept, not dropped** (`utils/outbox.ts`). The
  backend is a service so tracking works with the app closed, but it is dark for seconds at
  every login and during every update. Only a result that never reached a server
  (`neverReachedServer`: no HTTP status, including a request that hit the 10 s
  `REQUEST_TIMEOUT_MS`) is queued; one the backend answered is never retried. Drained oldest
  first by the `flush-reading-outbox` alarm, on startup, and whenever a reading gets through
  again; the backend dedupes a chapter it already has, so a replay is harmless. Each replay
  carries `readAt` (when it was queued), which a backend older than the field ignores.
- Retrying a request on a rediscovered port is only safe when the fetch itself threw —
  nothing reached a server, so a reading event cannot be posted twice. An HTTP error is an
  answer and is never retried (`Attempt` in `utils/api/client.ts`).
- **Pause and private windows hold a reading in the background**, where every reading passes,
  so a detector loaded before the pause obeys it too. Private windows do not record unless
  the person turns it on; a held reading is not queued either.
- **"Lectura real" is off by default** and comes with the extension config (edited in the
  dashboard's Extensión page): visible time and scroll, both, either dropped at 0. A page
  that cannot scroll is read to the bottom by definition.
- **Never the whole library.** At thousands of series it is megabytes per request. The cover
  capture on a series page asks for that site's cards once per visit
  (`get-library-for-site` → `/api/library?domain=`), the pixel capture asks for the one manga
  (`/api/mangas/{id}/history`), and the startup backfill walks `/api/library/page`. The full
  list is only the "Seguir leyendo" fallback for a backend older than the paged library.
  The backend stores whatever cover bytes it is sent: the check that a stored cover is not
  replaced by a screenshot lives here, in `captureCoverPixels`.
