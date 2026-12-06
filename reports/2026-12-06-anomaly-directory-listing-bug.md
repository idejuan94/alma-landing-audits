# Anomaly note — directory listing shows 14/39 known slugs, but 37/39 still return HTTP 200 (discoverability bug, not mass delisting)
Date: 2026-12-06

Continuing the thread from the 2026-10-22, 2026-11-15, 2026-11-22, 2026-11-24,
2026-11-25, 2026-11-26, 2026-11-29, and 2026-12-01 anomaly notes.

## What changed
The live directory page (`/experiencias`) now shows only **14** experiences
(confirmed against the page's own "14 experiencias" count text), down from
**19** on 2026-12-01 — a drop of 5 in less than a week, and the lowest count
seen in this thread. Zero new slugs appeared today; this run is otherwise a
no-op per the standard daily check.

## New finding: most "missing" slugs are not actually 404 — they're just unlisted
Every prior note in this thread treated shrinking directory counts and
missing slugs as roughly equivalent to delisting/removal. Today I checked
the HTTP status of all 25 slugs that are in `known-experiences.json` but not
linked from the current `/experiencias` page, instead of only the two
previously-flagged ones:

| result | count | slugs |
|---|---|---|
| HTTP 200 (page loads fine) | 23 | `moon-wellness-retreat`, `labrinto-al-mictlan`, `play-ground-retreat`, `renacer-al-amor`, `emotions-in-motion-by-belu-labanca`, `activacion-kundalini-gong-bath`, `cacao-mantra-sounbath`, `soft-sunday-a-wellnes-treat`, `soft-sunday-temazcal-en-teotihuacan`, `breath-and-sound`, `alaya-14-anima`, `bano-de-gong`, `breath-in-sound-vision-clara`, `bloom-balance-2nd-edition`, `1-day-retreat-cdmx-wellnest-pedre`, `run-reset`, `autopilot-off-tu-vida-como-jardin`, `ttre-y-tambor-chamanico`, `codigo-origen`, `ayurveda-sensorial-reset-regresa-a-tu-centro`, `retiro-en-la-selva-de-catemaco`, `donde-descansa-el-ruido`, `breath-in-sound-sigie-tus-suenos` |
| HTTP 404 | 2 | `respirar-la-montana` (first flagged 2026-10-22, now 45 days unresolved), `ofrenda-laboratorio-creativo-multidisciplinar` (first flagged 2026-11-15, now 21 days unresolved) |

So of the 25 slugs absent from the directory, **23 are fully live, working
pages** — they just aren't being surfaced by the `/experiencias` listing
anymore. Only the same two chronic links that have been broken for weeks are
genuinely dead.

## Why this matters
This reframes the whole anomaly thread: this is not primarily a pattern of
listings being quietly removed or expiring. It looks like the `/experiencias`
directory's own listing/filtering logic is broken or has been configured to
show only a small, shrinking subset of the catalog (14 of 39 known
experiences today). For a marketplace, that means roughly 60% of live,
bookable listings are currently undiscoverable through normal browsing —
visitors can only reach them with a direct link. That is a materially worse
problem than a couple of broken URLs: it's a site-wide discoverability
outage that has been getting worse for over six weeks (count has only gone
one direction except for the brief 17→19 blip on 2026-12-01).

It also puts a caveat on this watcher's own method: Step 1 of this task can
only discover new experiences that are linked from `/experiencias`. If the
same listing logic that's hiding 23 existing pages also delays or skips
linking brand-new ones, new listings could go unaudited by this process
until they happen to reappear in the directory — a detection blind spot, not
just a display bug.

## Recommended action
1. **Critical** — Investigate why `/experiencias` only renders 14 of the
   site's ~39 experience pages. This is very likely a pagination, filter,
   or query bug (e.g., a default filter stuck on, a broken "load more", or a
   query limit), not a removal of content, since the underlying pages all
   still resolve.
2. **Important** — Separately, finally resolve the two long-dead links
   (`respirar-la-montana`, 45 days; `ofrenda-laboratorio-creativo-multidisciplinar`,
   21 days) — restore or formally remove them.
3. **Note for this process** — Future runs should keep checking HTTP status
   of *all* known-but-unlisted slugs (not just the two chronic ones) to catch
   if the directory recovers, worsens, or if any of the 23 currently-live
   pages eventually do go 404.

## Not changed by this run
`known-experiences.json` is unchanged except `last_checked` — no new slugs
to add, and per established precedent this process does not prune
delisted/unlisted slugs from the known set (several of them, e.g.
`respirar-la-montana`, are still genuinely live-but-undiscoverable pages or
long-404 links, not confirmed-removed content).
