# Despedir para Comenzar — landing page audit
URL: https://almawellness.io/experiencias/despedir-para-comenzar
Audited: 2026-12-09

## Summary
Structurally this page is in good shape: single clear CTA, full pricing, dates, location, host bio, and a detailed cancellation policy are all present. The copy itself is mostly on-brand (warm, no exclamation marks, no overclaimed medical results), but there's one capitalization slip in the headline, every image is missing alt text, and the booking panel appears to have a real pricing bug where the total doesn't reflect the selected number of places.

## Brand voice findings
- Headline reads "Despedir para _Comenzar_" — capitalizing "Comenzar" mid-sentence (with italics for emphasis) breaks the sentence-case rule. Should be "Despedir para comenzar."
- Subheading "Una ceremonia para honrar lo vivido en el 2026" — good example of the contemplativo, honest tone: short, concrete, no hype.
- Body copy ("En DescubriendoSer creo experiencias diseñadas para reconectar con nosotros mismos... con intención, sensibilidad y atención a los pequeños detalles") stays in tú voice, no exclamation marks, no emoji (aside from a 📍 pin marker next to the address, which is a map icon rather than decorative emoji and reads as acceptable).
- No empty superlatives, no false urgency/discount language, no overclaimed therapeutic results found anywhere on the page.
- Primary CTAs ("Reservar mi lugar →", "Reservar →") correctly use the first-person-claimed phrasing the brand book allows.

## Conversion UX findings
- Single clear CTA ("Reservar mi lugar"/"Reservar") appears in the header, the booking panel, and a sticky bottom bar — easy to find without excessive scrolling.
- **Pricing bug:** the booking panel defaults to 5 places but still shows "Total $549" (the price for 1 place at $549 MXN/person). If this isn't updating the total as people change the quantity, it under-quotes the price and could cause checkout confusion or disputed charges.
- Logistics are upfront and complete: date (sáb, 19 de dic de 2026), check-in time, 2-hour duration/itinerary, group size (15 people), language, and a Google Maps–linked address.
- Included/what-to-bring items are listed ("Cacao ceremonial," "Rituales simbólicos," "Agua," "Ropa cómoda"), but there's no explicit "not included" list — minor, since the experience is simple and low-cost, but worth adding for consistency with pricier listings.
- Trust signals: host bio (lactation advisor → certified women's-circle/ceremony/meditation guide) is present but has no mention of marketplace verification, years active, or reviews/ratings — no social proof of any kind on this page.
- Cancellation/refund policy is unusually clear and tiered (100% >14 days, 50%/credit 7–14 days, credit-only 48h–7 days, none <48h), plus an optional paid flexible-cancellation add-on — a genuine conversion-trust strength.
- "Pago seguro con Stripe" is a reasonable trust signal for payment security.
- All three listing images have empty `alt=""` attributes — an accessibility and SEO gap, not visible to sighted users but still a real issue.
- Viewport meta tag is present and correct (`width=device-width, initial-scale=1`), so no mobile-responsiveness flag.

## Recommended changes, prioritized
1. **Critical** — Fix the booking panel so "Total" updates correctly with the selected number of places; as observed it shows $549 total while defaulting to 5 places, which misstates the price a guest would be charged.
2. **Important** — Fix the headline capitalization: "Comenzar" → "comenzar" to comply with sentence case.
3. **Important** — Add real `alt` text to the three listing images for accessibility/SEO.
4. **Nice to have** — Add an explicit "no incluye" line and/or a one-line note on host verification or past reviews, to match the trust-signal depth of the cancellation policy.
