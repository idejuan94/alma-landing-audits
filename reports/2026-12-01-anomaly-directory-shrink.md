# Anomaly note — chronic 404s now 40 / 16 days unresolved; directory recovers to 19 (+2 new)
Date: 2026-12-01

Continuing the thread from the 2026-10-22, 2026-11-15, 2026-11-22, 2026-11-24,
2026-11-25, 2026-11-26, and 2026-11-29 anomaly notes.

## What changed
The live directory page (`/experiencias`) shows **19** experiences today
(confirmed against the page's own "19 experiencias" count text), up from
**17** on 2026-11-29 — the first increase in this thread. The increase is
entirely from 2 newly published listings (`1212-bano-de-gong` and
`wellness-day-sal-del-automatico`, both audited in separate reports today),
not from previously-delisted slugs reappearing. `known-experiences.json`
now tracks 38 slugs going into this run (36 previously known + 2 new); of
those, 19 are live today and **19** remain absent — the same absent count
as the last several notes, just against a growing known-set denominator.

I re-checked the HTTP status of the two chronic 404s flagged in every prior
note:

| slug | status | first flagged | days unresolved |
|---|---|---|---|
| `respirar-la-montana` | **HTTP 404** | 2026-10-22 | 40 |
| `ofrenda-laboratorio-creativo-multidisciplinar` | **HTTP 404** | 2026-11-15 | 16 |

## Why this matters
Both links are still broken, confirmed again today. `respirar-la-montana`
has now been 404ing for over **five and a half weeks (40 days)** across
eight consecutive checks with no fix, redirect, or unpublish.
`ofrenda-laboratorio-creativo-multidisciplinar` has been 404ing for 16
days. This remains the single most concrete, actionable item from this
recurring check — someone should either restore or formally remove these
two URLs.

## Not changed by this run
`known-experiences.json` now lists 38 slugs after adding the 2 new ones —
this run adds the 2 newly audited slugs and removes none, consistent with
prior precedent of never pruning delisted/404ing slugs from the known set.
