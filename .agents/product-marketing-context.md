# Product Marketing Context

*Last updated: 2026-03-29*

## Product Overview
**One-liner:** Free WooCommerce analytics that shows exactly where you're losing customers — with paid modules to fix it.

**What it does:** GreenBox Sales is a WordPress plugin that tracks the full customer journey inside WooCommerce — from first visit to purchase. It visualizes the sales funnel, identifies drop-off points, and calculates the revenue lost to cart abandonment. Store owners get actionable diagnostics without needing Google Analytics or any external tracking tool.

**Product category:** WooCommerce analytics / cart abandonment / conversion optimization plugin

**Product type:** Freemium WordPress plugin with modular paid add-ons

**Business model:** Free core plugin distributed via WordPress.org. Paid add-on modules activated with a license key at ~$20/month each:
- **Recover Carts** — automated 2-stage abandoned cart email + SMS recovery with coupon incentives
- **GreenBox Leads Pro** — advanced profit analytics, diagnosis engine, extended date ranges (30/60/90 days)
- **GreenBox SEO** — SEO audits, keyword tracking, baseline snapshots
- **Tracking Links** — URL parameter-based campaign attribution (gb_tid)
- **GreenBox Conf Orders** — Twilio + ElevenLabs voice AI for COD order confirmation (Romanian market)

---

## Target Audience
**Target companies:** Small to mid-size WooCommerce stores. Romanian market first, then broader international. Stores with 50–5,000 orders/month that are flying blind on why customers don't convert.

**Decision-makers:** Store owner (typically the same person managing the WordPress site), e-commerce manager, or the WordPress freelancer/agency managing the store on behalf of a client.

**Primary use case:** Understanding why customers abandon carts and drop off at checkout — without needing a developer or complex analytics setup.

**Jobs to be done:**
- "Show me where I'm losing money in my funnel so I know what to fix first"
- "Help me recover revenue from abandoned carts automatically"
- "Give me a weekly snapshot of my store's performance without logging into GA4"

**Use cases:**
- Store owner notices conversion rate dropped, wants to diagnose the funnel step causing it
- Marketing manager wants to set up abandoned cart recovery emails without a separate tool like Klaviyo
- WooCommerce freelancer installs the plugin for clients to demonstrate proactive value
- Store owner running COD (cash on delivery) in Romania wants to auto-confirm orders by phone

---

## Personas

| Persona | Cares about | Challenge | Value we promise |
|---------|-------------|-----------|------------------|
| Romanian store owner (bootstrapped) | Revenue, simplicity, cost | No budget for paid analytics tools, doesn't trust data in Google's hands, finds GA4 too complex | Free, local, dead-simple funnel view in wp-admin |
| WooCommerce freelancer / agency | Client retention, looking competent | Needs to show clients value without recommending expensive tools | Install for clients in 5 min, look proactive, earn referral commission |
| E-commerce manager (mid-size store) | Conversion rates, AOV, cart recovery | Cart abandonment is tracked but recovery is manual or missing | Automated recovery emails + coupon logic, no separate platform needed |

---

## Problems & Pain Points
**Core problem:** WooCommerce store owners don't know where in the funnel they're losing customers. They see overall revenue but can't tell if the problem is traffic quality, product pages, cart friction, or checkout abandonment.

**Why alternatives fall short:**
- **Google Analytics 4** — complex, intimidating, not WooCommerce-native, sends data to Google (GDPR anxiety), requires developer setup
- **Hotjar / Microsoft Clarity** — useful for UX but doesn't show funnel metrics or cart abandonment value in RON/EUR
- **Klaviyo / Mailchimp for WooCommerce** — solves email recovery but expensive ($20-$150+/month just for emails), not an analytics tool
- **WooCommerce default reports** — show sales data but no funnel view, no abandonment tracking, no diagnosis
- **Nothing (flying blind)** — the most common "competitor" — store owners just don't track this at all

**What it costs them:**
- Lost revenue from unrecovered abandoned carts (typically 70%+ abandonment rate = thousands of RON/month left on the table)
- Wasted ad spend driving traffic to a leaky funnel without knowing where it leaks
- Time spent guessing instead of fixing the right problem

**Emotional tension:** "I know I'm losing customers but I don't know why. I feel like I'm throwing money at ads and watching it disappear. I don't want to deal with complicated tools — I just want to know what's broken."

---

## Competitive Landscape
**Direct:** WooCommerce-native analytics plugins (Metorik, Putler) — expensive ($50-$100+/month), data stored externally, overkill for small stores, not free tier available

**Secondary:** Google Analytics 4 + WooCommerce integration — free but steep learning curve, GDPR complexity, data leaves the server, no actionable WooCommerce-specific diagnostics

**Indirect:** Doing nothing / checking WooCommerce's built-in reports — zero setup but zero insight; stores stay stuck because they don't know what's wrong

---

## Differentiation
**Key differentiators:**
- 100% free core analytics — no credit card, no trial expiration
- Data stays on your server — no external tracking, no third-party data sharing (critical for GDPR)
- Built specifically for WooCommerce — no generic analytics setup, funnel view is WooCommerce-native
- Diagnosis engine — doesn't just show data, tells you what's wrong and why (with benchmark comparison)
- Modular paid add-ons — pay only for what you need ($20/m per module, not $100/m for everything)
- Installs in 2 minutes — no developer, no Google Tag Manager, no configuration

**How we do it differently:** Store all data locally in WordPress. Show the funnel as a visual step-by-step (Visit → Add to Cart → Checkout → Purchase) with drop-off percentages and a revenue impact estimate. Provide automated diagnosis comparing the store's rates to industry benchmarks.

**Why that's better:** No GDPR headache, no monthly bill for basic insights, no complexity. The diagnosis tells you "your checkout completion rate is 28% vs 40% benchmark — you're losing RON 3,200/month here."

**Why customers choose us:** It's free, it's simple, it's private, and it tells them exactly what to fix. The Recover Carts add-on then lets them act on the insight immediately.

---

## Objections

| Objection | Response |
|-----------|----------|
| "I already have Google Analytics" | GA4 doesn't show you WooCommerce-specific funnel steps or calculate abandoned cart revenue. GreenBox shows the exact steps between visit and purchase — in your wp-admin, in plain language. |
| "Is this GDPR compliant?" | Yes — all data is stored on your own server. GreenBox doesn't send customer data anywhere. The only optional external service is our telemetry (opt-in, anonymized, can be declined). |
| "Will it slow down my store?" | No. GreenBox tracks events asynchronously and stores data locally. It adds no external scripts or third-party requests to your storefront. |
| "$20/month for cart recovery seems expensive" | If Recover Carts helps you recover just one cart of RON 200/month, it pays for itself. Most stores recover 5–15% of abandoned carts — at average Romanian AOV of RON 250-400, that's RON 500–2,000+ recovered per month from a RON 99 investment. |

**Anti-persona:** Stores running on platforms other than WooCommerce (Shopify, Magento, PrestaShop). Stores with <20 visitors/month (insufficient data for meaningful diagnosis). Enterprise stores needing advanced BI integrations or multi-store dashboards.

---

## Switching Dynamics
**Push (away from current situation):**
- Frustrated that GA4 is too complex and doesn't show WooCommerce-specific funnel data
- Worried about GDPR compliance with existing tracking tools
- Tired of not knowing why conversion rate dropped after a site change
- Losing revenue to cart abandonment with no recovery system in place

**Pull (toward GreenBox):**
- Free — no cost to try, no credit card
- Privacy-first — data stays on their server, one less GDPR worry
- Instant insight — funnel visible within 24 hours of install
- Romanian-friendly — support in Romanian, terms/privacy policy in Romanian
- Modular — start free, add paid modules only when needed

**Habit (what keeps them stuck):**
- Already have GA4 set up (even if they don't use it properly)
- Don't want to add another plugin
- "We'll deal with analytics later" mentality
- Freelancer/agency hasn't recommended anything yet

**Anxiety (about switching/installing):**
- "Will it conflict with my existing plugins?"
- "Will it slow down my store?"
- "What happens to my data if I uninstall it?"
- "Is it really free or will I be charged later?"

---

## Customer Language
**How they describe the problem:**
- "Nu stiu de ce nu cumpara lumea desi au vizitatori multi" (I don't know why people don't buy even though I have many visitors)
- "Abandoneaza cosul si nu stiu de ce" (They abandon the cart and I don't know why)
- "Am pierdut multe comenzi dar nu stiu unde" (I lost many orders but I don't know where)
- "GA4 e prea complicat pentru mine" (GA4 is too complicated for me)
- "Vreau sa stiu unde pierd clienti" (I want to know where I lose customers)

**How they describe the solution:**
- "Vad exact unde se pierd clientii" (I see exactly where customers are lost)
- "Mi-a aratat ca 60% abandoneaza la checkout" (It showed me that 60% abandon at checkout)
- "Am recuperat cateva comenzi cu emailul automat" (I recovered a few orders with the automatic email)

**Words to use:** abandon, cos, checkout, clienti, vanzari, recupera, gratuit, simplu, server, GDPR, conversie, funnel, pierdut, revenue

**Words to avoid:** "analytics platform", "enterprise", "SaaS", "dashboard suite", "business intelligence", "KPI tracking" (too corporate/complex for the audience)

**Glossary:**
| Term | Meaning |
|------|---------|
| Abandon cos | Cart abandonment — visitor adds items but doesn't complete purchase |
| Funnel | The step-by-step path from visitor to buyer (Vizita → Cos → Checkout → Comanda) |
| Recover Carts | The paid GreenBox module that automatically sends recovery emails to abandoners |
| Diagnostic | GreenBox's automated analysis comparing your funnel rates to benchmarks |
| Modul | A paid add-on that extends GreenBox's free features |

---

## Brand Voice
**Tone:** Direct and honest. Not corporate. Not salesy. Like a knowledgeable friend who builds WooCommerce stores and wants to give you straight advice.

**Style:** Short sentences. Plain language. Romanian-friendly (informal "tu" form, not formal "dumneavoastră"). Technical when needed but never showing off. Always leads with the benefit, not the feature.

**Personality:** Practical, transparent, privacy-conscious, no-nonsense, builder-friendly

---

## Proof Points
**Metrics:**
- Industry average cart abandonment rate: 70–75% (Baymard Institute)
- Typical cart recovery rate via email: 5–15% of abandoned carts
- Industry conversion rate benchmark used in diagnosis: 3% (visit → purchase)
- Add-to-cart rate benchmark: 8%
- Cart-to-checkout benchmark: 50%
- Checkout completion benchmark: 50%

**Customers:** Early Romanian WooCommerce stores (testimonials to be collected in Month 1–2)

**Testimonials:** To be populated after first 30-day user cohort

**Value themes:**
| Theme | Proof |
|-------|-------|
| Free & no-risk | Core plugin is 100% free, no credit card, no trial expiration |
| Privacy-first | All data stored locally on your server, opt-in telemetry only |
| Instant clarity | Funnel data visible within 24 hours of install |
| Pay only for what you need | Modular add-ons at $20/m each, not all-or-nothing pricing |

---

## Goals
**Business goal:** Reach 300 active WordPress.org installs and RON 900 MRR within 90 days, starting with the Romanian WooCommerce market.

**Conversion action:** Install free GreenBox Sales plugin → upgrade to Recover Carts module ($20/m)

**Current metrics:**
- WordPress.org installs: 0 (pre-launch)
- MRR: $0
- Active partners: 0
- Email list: 0
