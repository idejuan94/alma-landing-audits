# Sunrise Wellness Helipuerto Puebla — landing page audit
URL: https://almawellness.io/experiencias/sunrise-wellness-helipuerto-puebla
Audited: 2026-12-02

## Summary
This page has the most brand-voice violations of any audited listing so far: an ALL CAPS page header, emoji scattered through the copy and in the "Lo que te llevas" list, Title Case subheadings, and corporate/sales-adjacent phrasing ("única y diferente," a discount-style group rate framing). Conversion UX is otherwise mostly solid — logistics, pricing, included/not-included, and cancellation terms are all clearly laid out — but there's a real mismatch between the stated group size (40 people) and the seat selector (caps at 10), and zero trust signals (no host credentials, no reviews).

## Brand voice findings
- **ALL CAPS, hard rule violation:** The page header reads "SUNRISE WELLNESS HELIPUERTO PUEBLA" in full caps. The itinerary repeats this: "8:20 AM GLITTER BAR," "8:30 AM BIENVENIDA EN HELIPUERTO," "8:30 AM PILATES EN HELIPUERTO," "RITUAL ABUNDANCIA," "ACTIVACIÓN DE MARCAS & FOTOS." This is emphasis-via-caps, which the brand book explicitly disallows.
- **Emoji, hard rule violation:** The opening copy ends with "...escuchar tu intuición💖🌸" and the "Lo que te llevas" list uses 🌿 Transformación, ✦ Presencia, 🌬 Calma, 🤍 Conexión. No emoji is permitted anywhere.
- **Title Case used for emphasis:** Subhead "Sunrise Wellness: Un día para simplemente Ser" mixes sentence case with a capitalized "Ser." Section/activity labels "Sound Healing" and "Ritual de Intención" are Title Case where the rest of the page is sentence case.
- **Inconsistent/sloppy casing:** The itinerary has "9:30 aM BREATHWORK +Sound Healing+ FUTURE SELF + RITUAL ABUNDANCIA" — lowercase "aM" next to all-caps activity names reads as careless rather than "curado" (every word deliberate).
- **Generic/salesy phrasing:** "Cada experiencia de spark wellness es única y diferente" is a stock superlative-adjacent claim rather than something specific and honest about *this* experience. "Para despertar tu cuerpo y sentirte viva" and "para bajar la guardia" lean generic-wellness-marketing rather than contemplative.
- **Discount-framing close to hard-rule territory:** "Si son 2 o más: $999 por persona" paired with "Ahorran $100 ceach uno" is e-commerce savings language. It's not a fake countdown or "¡Reserva YA!," so it doesn't clearly break the no-urgency rule, but it's the kind of discount-shouting the brand book warns against and is worth flagging.
- **What's working:** No exclamation marks found anywhere on the page. The CTA "Reservar mi lugar" correctly uses first-person framing for a button, consistent with the brand book's stated exception.

## Conversion UX findings
- **Primary CTA is clear and persistent:** "Reservar" appears in the header/sticky bar and again as "Reservar mi lugar →" near pricing — easy to find without much scrolling.
- **Logistics are complete and upfront:** date (dom, 13 de dic de 2026), check-in time, duration (2h), language, full address with a Google Maps link, and group size are all present.
- **Pricing is transparent:** base price ($1,099 MXN/persona), group discount, and an optional flexible-cancellation add-on (+$120 MXN) are all shown with no hidden-cost red flags.
- **Included/not included is itemized:** Pilates, breathwork, sound healing, glitter bar, welcome kit, and 120-minute session are listed as included; "Alimentos" is explicitly called out as not included, plus a dress-code note.
- **Cancellation policy is a tiered table**, which is good for trust — but the boundaries are ambiguous: "+14 días: reembolso completo," "7 a 14 días: 50%," "48h a 7 días: solo crédito," "Menos de 48h: sin reembolso" leaves exactly-14-days and exactly-7-days undefined (which tier do they fall in?).
- **Group size mismatch:** the page states "Grupo de 40 personas" but the seat-selector widget only offers 1–10 lugares per booking. Minor friction/confusion, not a blocker, but worth a UX check — is 40 the total event capacity while 10 is a per-booking cap, and if so is that distinction made anywhere?
- **No trust signals:** no reviews/testimonials, no named instructor or host credentials beyond a generic "Spark Wellness es tu marca de experiencias Wellness" self-description. For a page asking for payment upfront, this is a gap.
- **Technical basics are fine:** viewport meta tag is present (`width=device-width, initial-scale=1`), so the page is mobile-responsive at the markup level.
- **All 6 images on the page have empty `alt` attributes** (`alt=""`) — a real accessibility gap, not a guess; confirmed in the page source.

## Recommended changes, prioritized
1. **Critical** — Remove all emoji from the copy and takeaways list; this is a hard brand-voice rule with zero exceptions.
2. **Critical** — Convert the ALL CAPS header and itinerary activity names to sentence case.
3. **Important** — Add real `alt` text to the 6 images on the page for accessibility.
4. **Important** — Add at least minimal trust signals: a host bio/credential line for Spark Wellness Mx, or past-attendee social proof.
5. **Important** — Clarify the cancellation table's boundary days (does "14 días" fall in the full-refund or 50% tier?) and reconcile the "40 personas" group size against the 10-seat booking cap.
6. **Nice to have** — Rewrite "única y diferente" and similar generic lines into something specific to this particular sunrise/helipuerto experience, and soften the "Ahorran $100" discount framing to read less e-commerce.
