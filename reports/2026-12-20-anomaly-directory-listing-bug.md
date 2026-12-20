# Anomaly note — directory listing: 9/41 known slugs visible
Date: 2026-12-20

Continuing the thread from 2026-10-22, 2026-11-15, 2026-11-22, 2026-11-24,
2026-11-25, 2026-11-26, 2026-11-29, 2026-12-01, 2026-12-06, 2026-12-13, and
2026-12-16.

## What changed
`/experiencias` now shows **9** experiences ("9 experiencias" count text),
down from **11** on 2026-12-16. The known catalog is unchanged at 41 slugs,
so the visible fraction has dropped again: 9/41 ≈ 22%, down from 11/41 ≈ 27%
four days ago. Zero new slugs appeared on this run; all 9 currently listed
are already-known slugs: `elige-tu-vida`, `wellness-day-sal-del-automatico`,
`unison`, `casa-somos-retreat`, `retiro-de-yoga-en-el-bosque`,
`moons-ocean-retreat`, `casa-sal-x-wellnest`, `sonoterapia-individual`,
`taller-de-constelaciones-familiares`.

Two previously-visible known slugs (`despedir-para-comenzar`,
`retiro-de-1-dia-el-latido-del-bosque`) dropped out of the listing on this
run without being replaced by anything new — the shrink is a net loss, not
churn.

## Spot check: underlying pages still mostly live
| slug | status |
|---|---|
| `respirar-la-montana` | 404 (unresolved since 2026-10-22, now 59 days) |
| `ofrenda-laboratorio-creativo-multidisciplinar` | 404 (unresolved since 2026-11-15, now 35 days) |
| `moon-wellness-retreat` | 200 — live page, still shows "Las fechas de esta edición ya pasaron. Escríbenos si quieres saber de la siguiente." with no new date set (unresolved since 2026-12-16) |

Consistent with every prior check: the two chronic dead links are still
dead, and `moon-wellness-retreat` is still live-but-unbookable with no new
date.

## Why this matters
This trend has now run for **~9 weeks** across eleven prior anomaly notes
(twelve including this one) with no sign of resolution — in fact it just
got worse. The visible fraction peaked near 100% in October, sat in the
25–36% range through most of November and December, and has now dropped to
its lowest point yet at 22%. Roughly 4 in 5 live/known experience pages are
currently undiscoverable through normal browsing on the directory; visitors
can only reach them via a direct link. This is a significant and
compounding discoverability/conversion problem that has been flagged
repeatedly without any visible fix.

## Recommended action
1. **Critical** — Flagged eleven times since 2026-10-22 with no sign of
   resolution, and the visible fraction just hit a new low (22%, down from
   27%). This needs a human with access to the `/experiencias`
   listing/query logic — the pattern (chronic 404s aside, plus a
   steadily-shrinking visibility rate) suggests a pagination, filter, or
   "active"/date-based query bug, not intentional curation.
2. **Important** — Resolve the two long-dead links
   (`respirar-la-montana`, 59 days; `ofrenda-laboratorio-creativo-multidisciplinar`,
   35 days), and decide whether past-dates listings like
   `moon-wellness-retreat` should be delisted, refreshed with a new date,
   or marked "próximamente" rather than left live-but-stale.
3. **Note for this process** — No change to this watcher's method; new
   listings will still be caught once they resolve into 200s and get linked
   from the directory.

## Not changed by this run
`known-experiences.json` is unchanged except `last_checked` — no new slugs
to add or prune (all 9 visible slugs were already known).
