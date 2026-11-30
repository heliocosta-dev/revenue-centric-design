# Changelog

All notable changes to this skill are documented here. Dates are BRT (UTC−3).
The **Coverage** line in each release records the date of the most recent source
post included, so future updates know where to pick up.

## [1.5.0] — 2026-11-30

- **+4 principles** distilled after individually reviewing the 14 [@richardrx](https://x.com/richardrx)
  original posts published from 23 Nov through 29 Nov 2026 that 1.4.0 had not decided (158 → 162;
  166 → 170 cited posts). Builds on 1.4.0 (PR #7).
- **Coverage** extended to **2025-11-03 → 2026-11-29**. The candidate window was reviewed through
  **2026-11-30**; candidates were listed from the public timeline (api.fxtwitter.com) instead of
  the X API.
- Expanded Checkout & Forms (+1): ask for each signup field only when the product first uses it,
  judged by activation rather than accounts created.
- Expanded Metrics & Experimentation (+1): below ~10k visits a month, customer research before
  A/B testing — extends "Don't bet your product on an underpowered A/B test" (2026-06-01).
- Expanded Pricing & Monetization (+1): a free plan pays off only when free use acquires and
  qualifies paying accounts (Zoom's S-1) — pairs with the 2026-06-30 freemium entry.
- Expanded Revenue-Centric Design (+1): portfolios that document business consequences rather
  than process.
- Not re-checked against primary sources in this pass: Zoom's S-1 figures (as Richard cites them), the 18% account-creation abandonment figure,
  the 90% TTV reduction and the 38% → 7.9% churn case are attributed to Richard.
- Rejected as already covered: `2125621789946495223` (account-level activation, covered by the
  2026-09-22 entry).
- Rejected as weak, promotional, or out of scope: `2124842364518965704`, `2124952776333738336`,
  `2124999350611005586`, `2125579185792159769`, `2125599264676176081`, `2125891926347931701`,
  `2126098908463997258`, `2126447435048427757`, `2126788305702228240`. These 10 IDs are review
  decisions, not uncited sources, and therefore are intentionally absent from `updater/posts.txt`.

## [1.4.0] — 2026-11-23

- **+24 principles** distilled after individually reviewing 121
  [@richardrx](https://x.com/richardrx) posts published from 26 Aug through 23 Nov 2026 (134 →
  158; 136 → 166 cited posts). Six entries combine two posts on the same idea.
- **Coverage** extended to **2025-11-03 → 2026-11-20**, the newest source actually included. The
  complete candidate window was reviewed through **2026-11-23**; coverage was not advanced past
  rejected posts. The eight in-window posts already decided in 1.3.0 were not reviewed again.
- Expanded Pricing & Monetization (+4): window-style paywalls placed after first value, the
  annual-discount break-even against monthly churn, public pricing vs "talk to sales", and a
  first purchase priced below the buyer's no-approval limit.
- Expanded Checkout & Forms (+4): local payment methods (Pix, boleto) next to the card, no
  "check your email" wall at signup, the calendar right after the demo form, and marking both
  required and optional fields.
- Expanded Conversion & Landing Pages (+4): verifiable social proof, a hero that wins the first
  30 seconds with the full pitch below, one landing page per search intent, and heroes that look
  like the end of the page.
- Expanded Metrics & Experimentation (+5): account-level activation in B2B, revenue per user as
  the decision metric for funnel tests, findability tests before button tests, benchmarks by
  model and conversion definition, and churn on the start-of-month base.
- Expanded Onboarding & Activation (+3), AI-Era Differentiation (+2), Churn & Retention (+1) and
  Positioning, ICP & GTM (+1): the demo as undesigned onboarding, a scoped invite modal, the
  trial email audit, AI as an in-context suggestion, keeping "AI" out of the hero, crossing "too
  expensive" with usage, and visibility in AI answers.
- Cross-referenced the entries that sit in tension with existing advice: verifiable social proof
  is a stated exception to "No clicks out, plus brutal CTA contrast" (2026-02-05); the window
  paywall explains how it differs from "Frame the upgrade as a loss at the moment of value"
  (2026-04-21); the 30-second hero reads with "Design the features page for skimming, not
  reading" (2026-02-09); the "too expensive" entry points to "Design the cancel screen"
  (2026-05-13); and the findability entry to "Don't bet your product on an underpowered A/B
  test" (2026-06-01).
- Bundled four informational images: the window paywall, the tested testimonial section, the
  accountant-invite modal, and the Unbounce sector chart. The image on `2118384265180135935` was
  not bundled: it shows a declined-card error with a Pix fallback, not the field marking its
  post describes.
- Checked the external figures against their primary sources. Where a figure in the post
  differed from its source (Baymard field marking, Microsoft Research dwell time, the Wynter
  AI-prompt survey, Unbounce dates, Optimizely sample size), the entry follows the source; the
  ROSS Intelligence figure could not be traced and is attributed to Richard.
- Rejected as already covered or redistilled: `2124922293277102449`, `2124876535270134023`,
  `2123498261482811600`, `2122754671672479838`, `2122711703380955455`, `2122669904239235465`,
  `2122359530860286325`, `2122298590047396348`, `2120861922299945063`, `2120562190583292411`,
  `2119789624293822556`, `2118729813615685683`, `2118319881418330519`, `2117235348929487217`,
  `2115794215212855653`, `2115414752314687726`, `2115180051503169625`, `2115083305108312444`,
  `2113895972438700115`, `2112948064017096787`, `2112865596211626428`, `2112633809569227215`,
  `2112529030243127763`, `2112189157653033451`, `2110112980251611464`, `2108960577846395304`,
  `2108651973885010106`, `2108525044473192951`, `2108241720416571489`, `2107473699020398866`,
  `2107169386494599391`, `2107093857183674541`, `2106000935780552947`, `2105689074765885479`,
  `2105405659475030459`, `2104905625473892360`, `2104542608093577258`, `2103482070844453163`,
  `2103089400749904285`, `2102851760943517943`, `2102747846525018224`, `2102720850415718593`,
  `2102039796407292222`, `2102008416956751948`, `2100982161360773471`, `2100588470359978232`,
  `2100200515803975844`, `2099859772036055283`, `2099853605054316775`, `2099567572307869703`,
  `2098420162571452573`, `2098059694283583701`, `2097767518962332061`, `2097743061883269142`,
  `2097349555272450223`, `2097291190987084181`, `2096997268226289807`, `2095899216367271951`,
  `2094479242956283961`, `2092932038760272382`.
- Rejected as weak, promotional, or out of scope (including two betting-related posts under the
  reuse exclusion): `2124554688016355693`, `2120684974311412068`, `2120148778808201368`,
  `2119802423128596844`, `2118426591407546459`, `2116553306386423968`, `2115468005282828694`,
  `2114793678166426052`, `2114703232224100683`, `2113255191176720878`, `2112875136919458087`,
  `2112650627767574558`, `2110408963627901226`, `2108326504387985650`, `2107904397447483530`,
  `2106140954025472112`, `2105718033771880511`, `2105220351890162126`, `2105004857006674121`,
  `2104549332087091430`, `2104341677565415482`, `2104240887412695370`, `2104230578727932324`,
  `2103052954320203783`, `2101243169316770236`, `2100572045553582261`, `2099935555505050075`,
  `2098499451656819001`, `2097364506594677182`, `2095214020710076628`, `2093310753088434487`.
  These 91 IDs are review decisions, not uncited sources, and therefore are intentionally absent
  from `updater/posts.txt`.

## [1.3.0] — 2026-09-03

- **+1 principle** distilled after individually reviewing 16 [@richardrx](https://x.com/richardrx)
  posts published from 13 Aug through 3 Sep 2026 (133 → 134; 135 → 136 cited posts).
- **Coverage** extended to **2025-11-03 → 2026-08-26**, the newest source actually included.
  The complete candidate window was reviewed through **2026-09-03**; coverage was not advanced
  past rejected posts.
- Expanded Pricing & Monetization (+1): a disfluent font on genuine promotional prices plus the
  distinct effects of tier labels on purchase incidence and initial tier choice.
- Cross-referenced the new entry with "Build a single value axis" (2026-02-02), which recommends
  aspirational Starbucks-style tier names, so the two naming positions read as one tradeoff
  (units vs tier mix) rather than opposing advice.
- Bundled the three pricing screenshots quoted by the 26 Aug source. The two pricing
  studies were checked against their abstracts, and the entry distinguishes their experimental
  conditions from Richard's practitioner application.
- Rejected as already covered or redistilled: `2095539158592729523`, `2095131360054723045`,
  `2094880682627784875`, `2094769345821905094`, `2092589156509581614`,
  `2092230297999786254`, `2091906704489271659`, `2091869359618584658`,
  `2090509133405380624`, `2089358047487344848`, `2088270847324594453`,
  `2087885887895904369`.
- Rejected as weak, promotional, or out of scope: `2094404750229836066`,
  `2093409043834339589`, `2090070014938304806`. These 15 IDs are review decisions, not uncited
  sources, and therefore are intentionally absent from `updater/posts.txt`.

## [1.2.1] — 2026-09-02

- Source-fidelity fixes to 1.2.0 entries after re-reading all 34 source posts: the "Test hero
  comprehension" move restored to the post's own order (headline = what the product does,
  subheadline = ICP + result); the pricing sliding scale corrected (~10% of value generated is
  the hard-to-prove case, not the easy one); checkout move (6) is "avoid dropdowns"; the
  2025-11-04 dashboards entry now carries its own post's content (cognitive-load mechanism,
  per-vertical KPI shortlists) instead of material from the 2025-12-16 post; the "Building is
  the comfort zone" move grounded in its cited post; the 2026 LP checklist credited to
  @namyakhann, whose post Richard translated.
- Added an **Evidence** note on the Highrise test (37signals' own writeup contradicts the
  stock-model comparison), Christoph Janz's five-paths framework, and four **Visual** lines with
  bundled assets (annotated checkout, Duolingo DAU/CURR chart, Highrise A/B, annotated dashboard).
- Translation: "oficina" → auto (repair) shop, "jiu-jitsu" restored, "blood panel", PMF step-8
  wording, commodity-feature list in English.
- "Map the whole journey to value" moved from Churn & Retention to Onboarding & Activation
  (14 → 13, 19 → 20); the eight touched theme files re-sorted newest-first; `refresh_meta.py`
  now actually validates the per-theme README table (its regex matched none of the padded rows).

## [1.2.0] — 2026-08-31

- **+32 principles** distilled from 34 [@richardrx](https://x.com/richardrx) posts (101 → 133).
- **Coverage** extended to **2025-11-03 → 2026-08-12**, including 13 posts backfilled before
  the previous 2026-01-14 floor.
- **2 new themes:** Checkout & Forms (5), Dashboards & Data Visualization (3).
- Expanded: Conversion & Landing Pages (+8), Pricing & Monetization (+3), Churn & Retention (+5),
  Product Strategy & Features (+6), Metrics & Experimentation (+2).
- SKILL.md description + reference index updated for checkout/dashboards keywords.

## [1.1.1] — 2026-08-30

- Corrected 6 `**Visual.**` lines whose descriptions or asset citations did not match the
  bundled images (GBB tables now cite `__2`/`__3`; DevNoodles annotation is "Default effect";
  RepareCar, dashboard, "13" hierarchy, and waterproofing-LP wording). Reported in #2.

## [1.1.0] — 2026-07-01

- **+10 principles** distilled from [@richardrx](https://x.com/richardrx) (91 → 101), across
  Onboarding & Activation, Pricing & Monetization, Churn & Retention, Conversion & Landing
  Pages, Revenue-Centric Design, and Positioning/ICP/GTM.
- **Coverage** extended to **2026-01-14 → 2026-07-01**.
- 2 new diagrams bundled (TAM/SAM/SOM funnel, onboarding welcome modal).

## [1.0.0] — 2026-06-11

Initial release.

- **91 principles** distilled from [@richardrx](https://x.com/richardrx), organized into 10 themes.
- **Coverage:** source posts from **2026-01-14 through 2026-06-11**.
- 33 informational diagrams transcribed into text; 66 source images bundled in `assets/`.
- `SKILL.md` entry point with the Revenue-Centric Design 9-principle spine, a theme
  index, and a hard **gambling / betting / casino** usage exclusion.
- Each principle links back to its original source post.
