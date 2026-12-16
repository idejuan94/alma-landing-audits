# Anomaly note — directory listing: 11/41 known slugs visible
Date: 2026-12-16

Continuing the thread from 2026-10-22, 2026-11-15, 2026-11-22, 2026-11-24,
2026-11-25, 2026-11-26, 2026-11-29, 2026-12-01, 2026-12-06, and 2026-12-13.

## What changed
`/experiencias` now shows **11** experiences ("11 experiencias" count text),
up by one from **10** on 2026-12-13. The known catalog also grew by one
(`elige-tu-vida`, added 2026-12-15), so the visible fraction is essentially
flat: 11/41 ≈ 27% vs. 10/39 ≈ 26% three days ago. Zero new slugs appeared on
this run; the 11 currently listed are all already-known slugs:
`elige-tu-vida`, `despedir-para-comenzar`, `wellness-day-sal-del-automatico`,
`unison`, `casa-somos-retreat`, `retiro-de-1-dia-el-latido-del-bosque`,
`retiro-de-yoga-en-el-bosque`, `moons-ocean-retreat`, `casa-sal-x-wellnest`,
`sonoterapia-individual`, `taller-de-constelaciones-familiares`.

## Spot check: underlying pages still mostly live
| slug | status |
|---|---|
| `respirar-la-montana` | 404 (unresolved since 2026-10-22, now 55 days) |
| `ofrenda-laboratorio-creativo-multidisciplinar` | 404 (unresolved since 2026-11-15, now 31 days) |
| `moon-wellness-retreat` | 200 — live page, but shows "Las fechas de esta edición ya pasaron" (dates passed) with no new date set, so currently unbookable even though it's not delisted |

Consistent with every prior check: the two chronic dead links are still
dead (now 55 and 31 days respectively), and other sampled catalog pages
remain reachable by direct URL even though they don't appear in the
listing. `moon-wellness-retreat` adds a second, related issue: pages with
no current bookable date aren't being pulled from the directory either —
or aren't being refreshed with a new date — so a visitor who does find it
hits a dead end.

## Why this matters
This trend has now run for **~9 weeks** across ten anomaly notes and has
not meaningfully improved: the visible fraction has been stuck in the
25–36% range since late November, after starting near 100% in October.
At today's count, roughly 3 in 4 live/known experience pages are
undiscoverable through normal browsing on the directory — visitors can
only reach them via a direct link. This is a significant, compounding
discoverability and conversion problem that has not been addressed despite
repeated flags.

## Recommended action
1. **Critical** — Flagged ten times since 2026-10-22 with no sign of
   resolution. This needs a human with access to the `/experiencias`
   listing/query logic, not another automated note — the pattern (fixed
   chronic 404s aside, plus a stuck ~25–30% visibility rate) suggests a
   pagination, filter, or "active date" query bug rather than content
   being intentionally hidden.
2. **Important** — Resolve the two long-dead links
   (`respirar-la-montana`, 55 days; `ofrenda-laboratorio-creativo-multidisciplinar`,
   31 days), and decide whether past-dates listings like
   `moon-wellness-retreat` should be delisted, refreshed with a new date,
   or marked "próximamente" rather than left live-but-stale.
3. **Note for this process** — No change to this watcher's method; new
   listings will still be caught once they resolve into 200s and get
   linked from the directory.

## Not changed by this run
`known-experiences.json` is unchanged except `last_checked` — no new slugs
to add or prune.
