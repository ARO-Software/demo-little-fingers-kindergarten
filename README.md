# Little Fingers Kindergarten — روضة الأنامل الصغيرة

Static single-page demo site built for ARO Solutions' outreach pipeline.

| | |
|---|---|
| **Business** | Little Fingers Kindergarten · روضة الأنامل الصغيرة |
| **Category** | Kindergarten / nursery (روضة) |
| **pitch_type** | site |
| **Locale** | ar — Arabic-first, full RTL |
| **Address** | Amman, Jordan (no finer address provided) |
| **Phone / WhatsApp** | 962798875712 → https://wa.me/962798875712 |
| **Hours** | Sun–Thu 7:00 AM – 5:30 PM · Friday & Saturday closed |
| **Build date** | 2026-07-25 |
| **Demo URL** | https://aro-software.github.io/demo-little-fingers-kindergarten/ |

## Art-direction note
Bright, trustworthy, warm — playful-but-premium. The site frame is a calm warm-cream
canvas (#FFFDF7) with deep indigo-plum ink so it reads as premium studio work, while the
brand's own rainbow palette (grape, sky, magenta, sun, grass, teal — sampled from their
gate sign) is spent as a disciplined signature accent. The whole design is built around
their tagline "In Good Hands / بأيدي أمينة" (trust/care) and the "Little Fingers" name:
the signature elements are (1) a rebuilt CSS/SVG smiley-handprint logo mark echoing their
sign, and (2) "five little fingers" rainbow underline strokes beneath each section heading.
Type: Lalezar (playful rounded Arabic+Latin display), Tajawal (Arabic/Latin body), Baloo 2
(rounded Latin for the "Little Fingers" wordmark). No stretched-photo logo.

## Content-policy note (Places-grounded)
No fabricated credentials or statistics — no years in business, child/staff counts,
accreditations, testimonials, or prices. The only citable metric shown is the Google
rating (4.9), attributed to Google. Opening hours and the business's own tagline
("In Good Hands / بأيدي أمينة") are shown as provided. Program/level cards use truthful,
generic kindergarten language (age groups, daily learning, arts, music, routine) without
inventing specifics. No jewellery / Khalili reference anywhere.

## Assets note
Only the privacy-screened photos supplied by the pipeline were used (copied into
`assets/`, never hotlinked): facade-sign, classroom-smartboard, classroom-desks,
classroom-small-steps, exterior-street. No children appear in any image. No web
downloads or hotlinking. The logo is generated (CSS/SVG), not derived from a photo.

## Tech
Single self-contained `index.html` (inline CSS + JS). Only external request is Google
Fonts. Mobile-first at 375px, fluid `clamp()` type, tap targets ≥44px, IntersectionObserver
scroll reveals, condensing sticky header, gentle gallery zoom — all transform/opacity,
`prefers-reduced-motion` fully respected (content visible without JS). No trackers,
no localStorage-dependent core features.

Footer credit: **Demo by ARO Solutions** (links https://www.aro.solutions).
