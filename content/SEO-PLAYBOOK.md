# SEO playbook for performanceandpixel.com

Read this before writing or publishing anything on the site. It is the brief for both
people and the weekly blog automation.

## Goal
Rank in the top 5–10 on Google India for:
1. solar marketing agency (Delhi NCR / India) → `solar-marketing-agency-delhi-ncr.html`
2. best / performance / digital marketing agency in Delhi NCR → homepage, `digital-marketing-agency-delhi-ncr.html`, `blog/best-digital-marketing-agency-delhi-ncr.html`
3. digital marketing agency in Dwarka → `digital-marketing-agency-dwarka.html`
4. Industry + city long-tails → blog posts (see `content/blog-queue.md`)

## Current focus (from 20 Nov 2026): solar marketing across Delhi NCR
Every new blog post is about marketing for solar businesses (installers, EPCs, dealers,
manufacturers), aimed at ranking for solar-marketing keywords across Delhi, Gurugram, Noida,
Greater Noida, Ghaziabad, Faridabad and the wider NCR. Publishing cadence: 5 posts a day,
one every 2 hours (9:47, 11:47, 13:47, 15:47, 17:47 IST).

Rules for city posts, so they help rankings instead of looking like copy-paste pages:
- Each city post must carry facts specific to that place (which DISCOM serves it, state
  subsidy or net-metering rules, the kinds of homes and industrial areas there, local
  search behaviour). Verify these with a web search; never reuse another city post's text.
- Never publish two posts in one day for the same city or the same primary keyword.
- If the keyword is essentially the same search as an existing post or service page, pick a
  sharper angle or skip it and note why in the queue.
- Link every solar post to `../solar-marketing-agency-delhi-ncr.html` and to 1–2 other solar
  posts, so the solar section builds topical authority.

## Second focus (from 23 Dec 2026): interior design, real estate and D2C
A separate scheduled task publishes 2 posts a day for EACH of these three niches (one run in
the morning, one in the afternoon; each run publishes one interior, one real estate and one D2C
post). Queue: `content/niche-blog-queue.md`. Keyword map: `content/keywords-interior-realestate-d2c.md`.
Target: Delhi NCR (Delhi, Noida, Gurugram/Gurgaon, Ghaziabad, Faridabad, Greater Noida), e.g.
"best D2C marketing agency in Delhi NCR", "real estate marketing agency in Gurugram",
"interior design marketing agency in Noida".

Pages each post must link to (plus 1–2 related posts in the same niche):
- Interior design (category "Interior design") → `../interior-design-marketing-agency-delhi-ncr.html`
- Real estate (category "Real estate") → `../real-estate-marketing-agency-delhi-ncr.html`
- D2C (category "D2C and ecommerce") → `../d2c-marketing-agency-delhi-ncr.html`

Facts allowed for these niches (in addition to the general list below):
- Real estate: Performance and Pixel has run digital marketing for real estate brands including
  Godrej Properties, Heliconia and Suhana Group (Kota). For Suhana Group: website and SEO
  (suhanagroup.com), Meta ads for Suhana Housing flats and shops, and instant-form and WhatsApp
  lead ads for the Green Aalyam project on Mala Road, Kota. Do NOT invent results, budgets,
  project names or details for Godrej Properties or Heliconia.
- D2C: Biogetica (US-based wellness supplement brand; Google Performance Max for the US and
  Canada, Meta ads, AdRoll display, MGID native, GTM + GA4), BoneVeda (doctor-led ortho Ayurvedic
  e-commerce store built from scratch: frontend, backend, payments, delivery partners),
  Kidinthestory (personalised children's books on Shopify, custom theme, automated book
  generation) and Viral Product India (performance marketing). No invented ROAS or revenue.
- Interior design: no client names. Use third-party market facts only with a cited source and
  verify them first.
- Mention brand names sparingly (at most once or twice per post, where relevant); posts are
  guides first, not case-study ads.
- Real estate ads: verify RERA rules per state before stating them (UP RERA QR code, HRERA).

## How to publish a blog post
1. Take the first unchecked keyword in `content/blog-queue.md`.
2. Check the existing posts (`ls blog/`) so the new post doesn't repeat one. If it overlaps
   heavily, pick a sharper angle or skip to the next keyword and note why in the queue.
3. Write a spec at `content/posts/<slug>.json` (copy the shape of
   `content/posts/best-digital-marketing-agency-delhi-ncr.json`). Slug = keyword in
   kebab-case, short.
4. Build: `python3 tools/sitegen.py post content/posts/<slug>.json`
   This writes the page, makes the cover image, adds the card to `blog/index.html`, and
   updates `sitemap.xml` and `llms.txt`.
5. Validate: `python3 tools/sitegen.py check` must print `0 with issues`.
6. Tick the queue line: `- [x] ... → blog/<slug>.html`
7. Commit with message `Blog: <headline>` and push to `main` (Hostinger deploys `main`).

## Writing rules
- **Length:** 900–1,500 words of body (the build prints the count). Say everything useful;
  never pad.
- **Keyword use:** primary keyword in the SEO title (≤ 60 characters is best, hard limit 70),
  in the headline, in the first 100 words, and in one H2. Meta description 120–160 characters
  with the keyword and a concrete benefit. Use natural variations; never stuff.
- **Structure:** short intro (2 paragraphs) → 5–8 H2 sections → 3–5 FAQs (written as real
  questions people type into Google) → related links. Use tables for comparisons and
  numbered lists for steps.
- **Internal links (3–6 per post, descriptive anchors):** always one to the most relevant
  service page:
  - Solar posts → `../solar-marketing-agency-delhi-ncr.html` (anchor: "solar marketing agency")
    and `../solar-portfolio.html`
  - Paid ads → `../google-ads-agency-delhi-ncr.html` or `../facebook-instagram-ads-agency-delhi-ncr.html`
  - Local SEO / Dwarka / city → `../local-seo-services-delhi-ncr.html`, `../digital-marketing-agency-dwarka.html`
  - Everything else → `../digital-marketing-agency-delhi-ncr.html`
  Plus 1–2 links to related existing blog posts.
- **Voice:** plain English, practical, specific to Delhi NCR and India, ₹ for money,
  Indian spelling (optimise, enquiry). Sentence case headings. No hype words
  ("revolutionary", "game-changer", "unlock", "in today's digital landscape").
- **Facts — strict:**
  - Only use these Performance and Pixel results (plus the niche facts above): rooftop solar leads at ₹60–80 per
    qualified enquiry; solar clients typically get 20–30 leads a day and 5–10 site visits a
    week at scale; work with 30+ solar EPCs and manufacturers across India; 120+ brands
    scaled; four solar case studies (Solarxp website, Sungrid Google reviews + local SEO,
    Skynxt Solar video + social, RK Solar lead generation); office at 124, Triveni Heights,
    Dwarka, New Delhi; 90-day sprint then flexible arrangement.
  - Never invent client names, quotes, testimonials, statistics or study results.
  - For anything that changes (government schemes, ad platform rules, prices), search the
    web and use the current official figure, phrased so it stays true ("check the current
    rules before you launch").
  - Never promise rankings or guaranteed ROI.
- **Cover image:** `cover_labels` = two short chip labels (2–3 words each) that describe a
  win in that industry, e.g. "New admission enquiry", "Site visit booked". `accent` = a hex
  colour that fits the topic.

## Backlinks
See `seo/backlinks.csv`. Update the status column as links go live.
