# Anomaly note — directory listing: 11/43 known slugs visible, but 2 genuinely new slugs surfaced
Date: 2026-12-21

Continuing the thread from 2026-10-22 through 2026-12-20 (twelve prior
anomaly notes).

## What changed
`/experiencias` now shows **11** experiences ("11 experiencias" count
text), up from 9 on 2026-12-20. Unlike recent runs, this uptick includes
**two genuinely new slugs** that were not in the known catalog:
`solsticio-de-invierno` and `ayni-temazcal` — both have been audited in
full (see this date's other two report files) and added to
`known-experiences.json`. The known catalog is now 43 slugs, so the
visible fraction is 11/43 ≈ 26%, roughly flat versus 11/41 ≈ 27% on
2026-12-16 and up from 9/41 ≈ 22% on 2026-12-20.

Of the 9 slugs visible on 2026-12-20, all 9 are still visible today, plus
the 2 new ones — this run is a net gain, not churn (unlike 2026-12-20's
net loss).

## Spot check: chronic issues unchanged
| slug | status |
|---|---|
| `respirar-la-montana` | still not visible on the directory (chronic since 2026-10-22, ~60 days) |
| `ofrenda-laboratorio-creativo-multidisciplinar` | still not visible on the directory (chronic since 2026-11-15, ~36 days) |

Not independently re-fetched this run (budget went to auditing the 2 new
listings instead); flagging as still-open based on continuity with prior
notes, for a human to re-verify.

One of today's new listings, `ayni-temazcal`, has its own availability gap
worth noting separately: it has a full checkout UI but **no open dates at
all** ("Todavía no hay fechas abiertas") — see
`2026-12-21-ayni-temazcal.md` for detail. This is a different failure mode
than the directory-visibility bug (the page itself is reachable and
correctly new), but it's the same family of problem: a bookable-looking
page with nothing actually bookable behind it.

## Why this matters
The long-running directory-visibility problem (eleven straight anomaly
notes before this one) has not resolved, but today's run is the first in
weeks where new real content broke through it rather than the visible set
just reshuffling or shrinking. That's a mild positive signal, but with
roughly 3 in 4 known listings still undiscoverable via normal browsing,
this remains a significant, long-standing discoverability issue that
should still be treated as a human-needed fix on the `/experiencias`
query/pagination logic.

## Recommended action
1. **Critical** — Same ask as the last twelve notes: a human with access
   to the `/experiencias` listing logic needs to investigate why the
   visible set is consistently a small, shifting fraction of the known
   catalog.
2. **Important** — Separately, `ayni-temazcal` ships with a checkout flow
   but no open dates — worth checking whether that's intentional (page
   published ahead of dates being finalized) or a publishing-process gap.
3. **Note for this process** — No change to this watcher's method. New
   listings are still being caught correctly when they resolve into 200s
   and get linked from the directory, as today's two new audits show.

## Not changed by this run
`known-experiences.json` now includes `solsticio-de-invierno` and
`ayni-temazcal` in addition to the prior 41 slugs; `last_checked` is set to
today.
