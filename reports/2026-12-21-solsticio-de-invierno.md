# Solsticio de invierno — landing page audit
URL: https://almawellness.io/experiencias/solsticio-de-invierno
Audited: 2026-12-21

## Summary
Structurally solid: single clear CTA, visible cancellation policy, Stripe mention, and a warm, specific description. The main problems are a cluster of internal inconsistencies (price format, group size, duration, start time) that read as sloppy rather than "curado," plus a couple of minor brand-voice slips (Title Case tag labels, an inconsistency between "única" language and the page's otherwise plain tone).

## Brand voice findings
- "Te invito a una práctica de yoga suave al aire libre para agradecer lo vivido y un picnic para reflexionar sobre tus nuevos proyectos." — good: tú voice, warm, concrete, no hype. Exemplary.
- Tag labels rendered in Title Case: "Transformación", "Presencia", "Calma", "Conexión" — violates the sentence-case rule. These read as generic wellness-marketing buzzwords rather than curated, specific language, and Title Case styling amplifies the generic feel.
- "Al ser al aire libre se vuelve único" — a mild superlative ("único"). Not egregious, but worth tightening since the brand rule bars empty superlatives; this one is borderline since it's tied to a concrete fact (outdoors), not a blanket claim.
- No exclamation marks, no emoji in body copy beyond 🌿 and 📍ーthe leaf emoji in the closing line and a pin emoji near location are a direct violation of the "no emoji, anywhere" rule.
- "Ceci... se está formando en yoga terapéutico" paired with "acompañar a mujeres a soltar el estrés y sentirse mejor consigo mismas" — this stays on the safe side of the line (wellness language, in-progress credential disclosed honestly) rather than claiming a therapeutic result; no change needed, but worth keeping an eye on as "terapéutico" language can drift toward overclaiming.
- Casing inconsistency: "CDMX" vs "Cdmx" used in different spots — not a brand-voice rule per se, but undercuts "curado" (every word deliberate).

## Conversion UX findings
- Single clear CTA ("Reservar" / "Reservar mi lugar →") repeated in the top bar and price block — easy to find, no excessive scrolling. Good.
- Cancellation policy is tiered and transparent (full refund 14+ days out, down to no refund under 48h) — strong trust signal.
- "Pago seguro con Stripe" is a lightweight but real trust signal. No reviews, ratings, or verification badges are shown — consistent with the rest of the catalog per prior audits, so not a new issue, but still an opportunity.
- Pricing is inconsistently formatted across the page: "$100", "$100MXN", and "$100MXN · por persona" all appear for what should be the same number — this is a real friction point, since a shopper doing a double-take on price formatting is a bad sign right before checkout.
- Group size is stated two different ways: "Grupo de 12 personas" in the body copy vs. a "9 lugares" quantity selector — a buyer can't tell if 9 or 12 is the real cap, or if 3 spots are already taken (in which case that should just say so).
- Duration is stated as "1h" in one place, but the published itinerary runs from 8:50 (llegada) to 11:00 (cierre), i.e. ~2h10m — this materially understates the time commitment a visitor should plan for.
- Start time has a small internal wrinkle: check-in listed at 9:00 a.m. while the itinerary separately shows arrival/mat setup at 8:50 and practice starting at 9:00 — minor, but could confuse someone about when to actually show up.
- The "Inspirarme" nav link (described as leading to short host videos) points to the same `/experiencias` URL as the main "Experiencias" link — a likely broken/misconfigured link, not a dead end but not doing what its label promises.
- Carousel images all have empty `alt` text and each image appears duplicated in the markup — an accessibility gap (screen readers get nothing) and mildly wasteful markup, though not an obvious page-weight red flag on its own.

## Recommended changes, prioritized
1. **Critical** — Fix the price/group-size/duration inconsistencies (pick one number for each and use it everywhere: price "$100 MXN", a single group-size figure, and a duration that matches the stated itinerary). Mismatched numbers right before checkout are a direct conversion risk.
2. **Important** — Remove the 🌿 and 📍 emoji to comply with the brand's no-emoji rule; convert the Title Case tag labels ("Transformación", "Presencia", "Calma", "Conexión") to sentence case or replace with more specific, curated phrasing. Fix the "Inspirarme" link so it doesn't just repoint to `/experiencias`.
3. **Nice to have** — Add alt text to the carousel images; de-duplicate the repeated image markup; standardize "CDMX" capitalization.
