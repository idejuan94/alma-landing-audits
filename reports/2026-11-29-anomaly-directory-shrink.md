# Anomaly note — chronic 404s now 38 / 14 days unresolved; directory down to 17
Date: 2026-11-29

Continuing the thread from the 2026-10-22, 2026-11-15, 2026-11-22, 2026-11-24,
2026-11-25, and 2026-11-26 anomaly notes. No new experiences were published
today (all 17 slugs on the live directory are already in
`known-experiences.json`), so this note stands alone for this run.

## What changed
The live directory page (`/experiencias`) shows **17** experiences today
(confirmed against the page's own "17 experiencias" count text), down from
**21** on 2026-11-26 — a drop of 4. `known-experiences.json` tracks 36
previously-seen slugs going into this run; of those, 17 are still live and
**19** are currently absent from the directory, continuing the same
delisting pattern noted in every prior note
(6-of-14, 14-of-25, 15-of-28, 15-of-32, 15-of-34, 13-of-34, now 19-of-36).

I re-checked the HTTP status of the two slugs flagged as broken in prior notes:

| slug | status | first flagged | days unresolved |
|---|---|---|---|
| `respirar-la-montana` | **HTTP 404** | 2026-10-22 | 38 |
| `ofrenda-laboratorio-creativo-multidisciplinar` | **HTTP 404** | 2026-11-15 | 14 |

## Why this matters
Both links are still broken, confirmed again today. `respirar-la-montana`
has now been 404ing for **over five weeks (38 days)** across seven
consecutive checks with no fix, redirect, or unpublish.
`ofrenda-laboratorio-creativo-multidisciplinar` has been 404ing for 14 days.
Neither looks like a scheduled-experience-rolled-off case (those pages
return 200 per the 2026-11-22 note) — these are broken links still
reachable from stale references (e.g. this known-experiences list, and
presumably from the live site's own historical links/sitemap), and nobody
appears to have fixed either one across seven flags now. This remains the
single most concrete, actionable item to come out of this recurring check.

The other 17 newly-absent-since-11/26 slugs were not individually
re-verified this run (last fully re-checked per-slug on 2026-11-22); only
the two chronic 404s were re-confirmed, consistent with the lighter-touch
precedent set on 2026-11-24/25/26.

## Not changed by this run
`known-experiences.json` still lists all 36 previously-known slugs — this
run adds none (zero new experiences today) and removes none, consistent
with prior precedent of never pruning delisted/404ing slugs from the known
set.
