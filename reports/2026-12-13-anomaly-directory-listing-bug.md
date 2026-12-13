# Anomaly note — directory listing hits a new low: 10/39 known slugs visible
Date: 2026-12-13

Continuing the thread from 2026-10-22, 2026-11-15, 2026-11-22, 2026-11-24,
2026-11-25, 2026-11-26, 2026-11-29, 2026-12-01, and 2026-12-06.

## What changed
`/experiencias` now shows **10** experiences ("10 experiencias" count text),
down from **14** on 2026-12-06 — the lowest count seen in this thread yet,
and the first time the visible fraction has dropped below a third of the
known catalog (10/39 ≈ 26%, vs. 14/39 ≈ 36% a week ago). Zero new slugs
appeared; this run is otherwise a standard no-op per the daily check.

The 10 currently listed: `despedir-para-comenzar`,
`wellness-day-sal-del-automatico`, `unison`, `casa-somos-retreat`,
`retiro-de-1-dia-el-latido-del-bosque`, `retiro-de-yoga-en-el-bosque`,
`moons-ocean-retreat`, `casa-sal-x-wellnest`, `sonoterapia-individual`,
`taller-de-constelaciones-familiares`.

## Spot check: underlying pages still mostly live
Sampled 5 of the 29 known-but-unlisted slugs:

| slug | status |
|---|---|
| `respirar-la-montana` | 404 (unresolved since 2026-10-22, now 52 days) |
| `ofrenda-laboratorio-creativo-multidisciplinar` | 404 (unresolved since 2026-11-15, now 28 days) |
| `moon-wellness-retreat` | 200 |
| `labrinto-al-mictlan` | 200 |
| `renacer-al-amor` | 200 |

Consistent with every prior check in this thread: the two chronic dead links
are still dead, nothing new appears broken, and sampled pages beyond those
two are still live — reinforcing that this is a worsening **directory
listing/filter bug**, not mass content removal.

## Why this matters
The trend has now run for ~8 weeks and has only gotten worse (39 → 19 → 17 →
14 → 10 visible, with one brief uptick). At today's count, roughly three
out of every four live experience pages on the site are unreachable through
normal browsing — visitors can only find them with a direct link. This is
a significant, compounding discoverability/conversion problem for the
marketplace that has not been addressed across nine anomaly notes.

## Recommended action
1. **Critical** — This has been flagged nine times since 2026-10-22 and is
   still worsening. Escalate past automated notes: someone with access to
   the `/experiencias` listing logic needs to investigate the
   pagination/filter/query behind it directly.
2. **Important** — Resolve the two long-dead links (`respirar-la-montana`,
   52 days; `ofrenda-laboratorio-creativo-multidisciplinar`, 28 days).
3. **Note for this process** — Continuing to track rather than re-litigate;
   no change to this watcher's method is needed, since new listings would
   still be caught once they resolve into 200s and get linked (or flagged
   as a detection gap if they don't).

## Not changed by this run
`known-experiences.json` is unchanged except `last_checked` — no new slugs
to add or prune.
