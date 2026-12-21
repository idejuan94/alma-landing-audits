# Ayni temazcal — landing page audit
URL: https://almawellness.io/experiencias/ayni-temazcal
Audited: 2026-12-21

## Summary
This listing has real structural problems: there are currently no open dates to book at all ("Todavía no hay fechas abiertas"), which undermines the whole point of a landing page with a reservation CTA, and the copy contains both a hard brand-voice violation (an exclamation mark) and several claims that run close to the "no overclaimed therapeutic/medical results" line. Pricing and cancellation terms are otherwise clear, and the host bio is substantive.

## Brand voice findings
- The intro closes with an exclamation mark ("...a ti !") — a direct violation of the hard "no exclamation marks, anywhere" rule. Note this reads as a genuine punctuation mark, not a self-referential CTA exception.
- "Transformación, presencia, calma, conexión" (what-you-get list) echoes the same generic four-word wellness-buzzword pattern flagged on other recent listings (e.g. Solsticio de invierno) — reads as template copy rather than specific, curated ("curado") language describing what this particular temazcal actually offers.
- "Medicina del buen vivir," "trabajo con plantas y sus beneficios," and especially "espacios para su salud mental y emocional" and the host bio's claim to "transformar vidas" sit close to — though don't fully cross into — explicit medical claims. None promise to cure a named condition, but stacked together they read as bigger promises than the brand's "curates the selection, doesn't replace professional treatment" stance allows, particularly the mental-health framing and "transformar vidas," which should be toned down to something the host and Alma can actually stand behind.
- The host bio itself (Paloma, 12+ years, lineage and practice described, group experience with women's and mixed groups) is a genuine trust-building, non-generic bio — good example of "honesto" and specific voice, worth preserving as-is apart from the "transformar vidas" line.
- No visible use of ALL CAPS or Title Case abuse in headings; sentence-case headers like "Qué incluye" and "Sobre Ayni temazcal" are correctly cased.
- "Ahorran $50 cada uno" (pair discount) is plain, factual pricing language, not false urgency or discount-shouting — no issue here.

## Conversion UX findings
- **No open dates at all** ("Todavía no hay fechas abiertas" / "Fechas por confirmar") — this is the single biggest problem on the page: there is a full checkout flow (quantity selector, pricing, cancellation-policy table) built around a reservation that cannot actually be made yet. A visitor who gets this far has nothing to click through to.
- Cancellation policy is present and tiered (100% refund 14+ days out, down to no refund under 48h) and "Pago seguro con Stripe" is shown — same solid trust-signal pattern as other listings, good to keep.
- No reviews, ratings, or verification badges — consistent with the rest of the catalog, not a new issue.
- Logistics are otherwise clear: 4-hour duration, up to 20 people, location (Inina Cafetería, San Cristóbal de las Casas) and languages (Spanish, English, others) are all stated upfront, along with what's included/not included and a packing list.
- The malformed cancellation-policy table (header row not matching the data columns, per the raw markup) risks rendering incorrectly for some visitors — worth a visual QA pass.
- Same "Inspirarme" link pointing to `/experiencias` instead of its described destination (short host videos), as seen on other listings — likely a site-wide nav bug rather than page-specific.
- Images (3 photos) have no visible alt text and appear duplicated in the markup, matching the pattern on other recently audited pages — accessibility gap, not obviously a page-weight problem.

## Recommended changes, prioritized
1. **Critical** — Either open real bookable dates before this page goes live/stays listed, or replace the full checkout UI with a clear "notify me" / waitlist state until a date exists — currently the page asks people to go through pricing and policy detail for a reservation that doesn't exist yet, which is pure friction with no path to conversion.
2. **Critical** — Remove the exclamation mark in the intro to comply with the brand's hard no-exclamation-marks rule.
3. **Important** — Soften "transformar vidas" and the "salud mental y emocional" framing so the copy stays in curated-wellness territory rather than implying therapeutic/medical outcomes; replace the generic "transformación, presencia, calma, conexión" list with language specific to this ceremony.
4. **Nice to have** — Fix the cancellation-policy table markup, add alt text to images, de-duplicate image markup, and audit the "Inspirarme" link site-wide.
