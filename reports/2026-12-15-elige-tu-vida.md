# Elige tu vida — landing page audit
URL: https://almawellness.io/experiencias/elige-tu-vida
Audited: 2026-12-15

## Summary
Mostly brand-compliant: consistent **tú** voice, sentence case throughout, no exclamation marks, and an explicit (and well-handled) disclaimer that the workshop isn't clinical care. Two real defects pull it down: two emoji icons violate a hard brand rule, and the booking date-picker says no dates are open yet even though the body copy commits to three specific January dates — a structural mismatch that can stall a ready buyer right at the point of booking.

## Brand voice findings
- **Emoji present (hard rule violation).** The location line renders as `📍 online` and the pricing badge as `🎟 Precio anticipado (early bird) −20%`. The brand book says no emoji anywhere; these are small UI glyphs but they are still emoji characters.
- **Discount-shouting tension.** `Precio anticipado (early bird) −20%` paired with a strikethrough `antes $3,000` next to `$2,400` reads like e-commerce sale merchandising — an English loanword ("early bird") plus a markdown-style discount badge — which sits oddly against the "curado" (deliberate, unhurried) tone the rest of the page keeps. It's not shouting in caps or with exclamation marks, so it's a tone mismatch rather than a hard-rule break.
- **Tú voice used correctly.** "Sales sintiendo que tú decides sobre tu vida" and the rest of the description address the reader directly in second person throughout; "Reservar →" and "Crear cuenta" are the acceptable first-person-claim CTA style. No instances of *usted*.
- **Sentence case maintained.** Headings like "Qué incluye," "No incluye," "Sobre Lucia Estevez," and "Política de cancelación" are all plain sentence case — no title case or all-caps emphasis found anywhere on the page.
- **No exclamation marks** found anywhere in the visible copy.
- **Good example — honest boundary on scope:** "No incluye sesiones individuales, atención psicológica o clínica ni grabaciones de las sesiones." This is exactly the kind of explicit, honest line the brand book asks for — it keeps the workshop from reading as a substitute for professional care.
- **Tone lands well** in the body description and host bio ("Leí todo, estudié todo y probé todo para dejar de sentirme tan chiquita...") — warm, personal, unhurried, no generic corporate phrasing.

## Conversion UX findings
- **Critical mismatch — dates described but not bookable.** The description and itinerary name exact dates ("tres miércoles (6, 13 y 20 de enero)"), but the date selector on the same page shows "Todavía no hay fechas abiertas" / "Fechas por confirmar." A visitor reads three concrete dates, then hits a booking widget that can't actually reserve them — this is the kind of friction that kills a conversion at the last step.
- **Thin trust signals for a reflective/life-direction workshop.** No reviews, testimonials, or verification badge anywhere on the page. The host bio is a personal narrative with no stated training, certification, or professional background, even though the page claims the method has "ciencia detrás" (science behind it). "Pago seguro con Stripe" and the detailed tiered cancellation policy are solid trust signals, but they don't substitute for host credibility on a workshop like this.
- **Pricing is clear.** Single price tier ($2,400 MXN after the early-bird discount from $3,000) plus one clearly priced optional add-on (+$120 MXN for flexible cancellation). No hidden costs.
- **Primary CTA is easy to find.** "Reservar →" appears both inline and in what the markup shows is a persistent mobile price bar — no excessive scrolling needed.
- **Accessibility gap.** All three images on the page have empty `alt=""` attributes.
- **Minor irrelevant element.** The page shows an "Abrir ubicación en Google Maps →" link even though the location is listed as "online · MX" — likely a template field left over from in-person listings, and confusing for a fully online session.
- Viewport meta tag is present and correct (`width=device-width, initial-scale=1`) — no mobile-rendering issue.
- Could not verify actual image file sizes (the storage host wasn't reachable from this environment), so no page-weight finding either way.

## Recommended changes, prioritized
1. **Critical**
   - Either open real bookable slots for the three stated January dates, or remove the specific dates from the description/itinerary until the date picker can actually offer them — don't show firm dates next to a picker that says none are open.
   - Remove the two emoji (📍, 🎟); replace with plain text or a non-emoji icon treatment.
2. **Important**
   - Soften the "early bird / −20%" badge and strikethrough-price treatment to something plainer and less e-commerce-coded, consistent with the rest of the page's restrained tone.
   - Add a line or two of concrete background/training for Lucia Estevez, or drop/soften "con ciencia detrás" if there's nothing to substantiate it — the current bio alone doesn't support that claim.
   - Add descriptive alt text to the three listing images.
3. **Nice to have**
   - Remove the Google Maps link for this online-only listing.
   - Consider surfacing at least one review or a verification signal on the listing, since none exists here currently.
