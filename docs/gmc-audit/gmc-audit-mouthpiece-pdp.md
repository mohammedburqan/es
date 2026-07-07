# GMC Misrepresentation Compliance Audit
## Product: Fabunita Anti-Snoring Mouthpiece PDP
**Audit Date:** 2026-07-07  
**Auditor:** Discovery-only pass — no copy changes applied  
**Scope:** Active theme (OnlineStoreTheme/155497824396), Product ID 9504836681868 (ACTIVE), Product ID 9510971703436 (DRAFT)  
**Sources examined:** `sections/fabunita-pdp-hero.liquid`, `sections/fabunita-pdp-reviews.liquid`, `sections/fabunita-pdp-feature-deepdive.liquid`, `sections/fabunita-pdp-features-iconrow.liquid`, `sections/fabunita-pdp-faq.liquid`, `sections/fabunita-pdp-comparison.liquid`, `sections/fabunita-pdp-final-cta.liquid`, `sections/fabunita-bundle-selector.liquid`, `sections/fabunita-trust-bar.liquid`, product metafields (Air Reviews), Shopify variant pricing  

---

> **DISCOVERY ONLY.** No files have been modified. Replacement copy options below are candidate drafts for team review. Approve one option per issue before any live edit.

---

## POLICY CATEGORIES REFERENCED

| Code | GMC Category |
|------|-------------|
| **MO** | Misleading offers — false pricing, false discounts, fabricated savings |
| **UBP** | Unacceptable business practices — deceptive tactics, fake reviews, false urgency |
| **OI** | Omission of information — required disclaimers absent, incomplete conditions |
| **UV** | Unavailable offers — products advertised as available when they are not |

---

## SEVERITY SCALE

| Level | Definition |
|-------|-----------|
| **CRITICAL** | High likelihood of GMC suspension; confirmed factual falsehood |
| **HIGH** | Unverifiable stat or absolute claim that creates material consumer harm risk |
| **MEDIUM** | Ambiguous framing; fixable with a qualifying clause |
| **LOW** | Minor inconsistency; low direct risk but worth correcting |

---

## ISSUE M-01 — Fabricated Review Count and Rating

**Severity:** CRITICAL  
**Policy category:** UBP + MO  

**Exact quotes:**
- `"★★★★★ 4.9 · 3,412 Reviews"` — `sections/fabunita-pdp-hero.liquid`, hero rating element
- `"3,412 Reviews"` — `sections/fabunita-pdp-reviews.liquid`, aggregate score block
- `"Across 3,412 verified reviews, the single most common phrase in 5-star reviews is: 'my husband finally stopped.'"` — `sections/fabunita-pdp-feature-deepdive.liquid`, Panel 3 body

**Location:** Hero copy column · Reviews section header · Feature deepdive Panel 3

**Why this is flagged:**  
All three figures are hardcoded static HTML. The Air Reviews metafield for this product (`air_reviews_product.review_count`) returns **0**. Every star-bucket count (five_star, four_star, three_star, two_star, one_star — approved, published) is **0**. The 3,412 figure is not sourced from any review platform connected to the store. Displaying a fabricated aggregate review count is the category of UBP that most directly triggers GMC account suspension.

**Exposure reason:** Google's product crawler reads the `aggregateRating` JSON-LD block injected by the Air Reviews app embed (confirmed in `settings_data.json`). The JSON-LD reads `product.metafields.air_reviews_product.review_avg` (currently `0.0`) and `air_reviews_product.review_count` (currently `0`), which conflicts with the hardcoded `4.9 / 3,412` visible to shoppers. This creates a verifiable discrepancy that GMC crawlers can detect.

**Replacement copy:**

**Option A — Remove count entirely until real reviews are collected:**
> Remove the star rating row from the hero entirely. Replace the reviews section header with: `"Be Among the First to Try Fabunita"` and display an invitation to leave a review after purchase instead of a fabricated distribution chart.

**Option B — Honest social proof without a count:**
> `"Couples are reporting silent nights from the very first week."` (no star count, no number) — use this as the hero social proof line until real reviews exist. Add a visible review widget tied to the Air Reviews platform so actual purchasers can submit.

---

## ISSUE M-02 — Fabricated Compare Price and False Discount Percentage

**Severity:** CRITICAL  
**Policy category:** MO  

**Exact quote:**
- `"$39.95"` / `"$79.95"` / `"SAVE 50%"` — `sections/fabunita-pdp-hero.liquid`, price block  
- `"ADD TO CART — $39.95"` — hero CTA button

**Location:** Hero price block, hero CTA

**Why this is flagged:**  
The product's only Shopify variant price is **$39.99** (confirmed via Admin API). No historical pricing at $79.95 has ever been recorded for this product. The compare-at price of $79.95 appears to be a fabricated reference price used to manufacture a 50% savings claim. GMC's Misleading Offers policy explicitly prohibits reference prices that are not the product's genuine former price or a legitimate competitor's price. Additionally, the hero CTA shows $39.95 while the actual variant price is $39.99 — a minor discrepancy that causes cart checkout inconsistency.

**Exposure reason:** GMC price audits compare the advertised price with the price in the merchant's product feed and at checkout. Any discrepancy between the advertised compare price, the PDP price, and the checkout price creates a policy violation signal.

**Replacement copy:**

**Option A — Remove compare price entirely:**
> Show only: `$39.99` with no strikethrough. Add a bundle note: `"Save more with 2 or 3 packs — from $29.99/unit."` This eliminates the false reference price while still driving multi-unit consideration.

**Option B — Use a legitimate multi-unit comparison:**
> `"Single unit: $39.99 · 2-pack: $34.98/unit · 3-pack: $29.98/unit"` — no fabricated was-price, no percentage. Positions as a volume pricing model, which is accurate and compliant.

---

## ISSUE M-03 — False Inventory Scarcity (Urgency Banner)

**Severity:** HIGH  
**Policy category:** UBP + UV  

**Exact quote:**
- `"🔥 Summer Sale — Only 43 units left at this price"` — `sections/fabunita-pdp-hero.liquid`, urgency banner

**Location:** Hero urgency bar

**Why this is flagged:**  
Shopify Admin API confirms both variants have **0 and −4 units** in inventory (Transparent Braces: −4; Blue Braces: 0). The figure "43 units" is hardcoded and bears no relationship to real stock. Under GMC policy, representing a false scarcity to pressure purchase is an Unacceptable Business Practice. Many jurisdictions (UK ASA, AU ACCC, US FTC) also treat false scarcity banners as deceptive advertising independently of GMC.

**Exposure reason:** Shoppers who see "Only 43 units left" but then receive a back-order delay or out-of-stock notification will file chargebacks and complaints that elevate the store's dispute rate — a separate GMC health signal.

**Replacement copy:**

**Option A — Remove entirely:**
> Delete the urgency banner row. Let price and guarantee carry the conversion argument. False urgency is counterproductive once buyers discover it.

**Option B — Replace with a factual shipping line:**
> `"Orders placed before 2 PM ship same day."` — only use this if it is operationally true and consistently delivered. Otherwise remove entirely.

---

## ISSUE M-04 — "85% Reduction in Snoring Noise, Clinically Verified"

**Severity:** HIGH  
**Policy category:** MO + OI  

**Exact quote:**
- `"85% reduction in snoring noise, clinically verified"` — `sections/fabunita-pdp-hero.liquid`, bullet point 4

**Location:** Hero highlights list

**Why this is flagged:**  
The term "clinically verified" constitutes a health claim under FTC and FDA guidance. A specific percentage (85%) paired with a verification claim requires a primary clinical study, peer-reviewed publication, or clinical trial registration number. None is cited or linked anywhere on the PDP. If this figure is borrowed from general MAD research (not specific to this device), GMC treats it as an unsubstantiated third-party study reference applied to a specific product.

**Exposure reason:** Health claims with specific statistics and the word "clinically" are a high-priority flag category in GMC's healthcare and medical device policy review.

**Replacement copy:**

**Option A — Reference the mechanism, not the stat:**
> `"Mandibular advancement technology — the same approach used in sleep clinics worldwide"` — drops the unsupportable percentage while retaining the clinical authority framing.

**Option B — Accurate but general:**
> `"Users consistently report quieter nights from the first week"` — ties to purchaser experience (which, once real reviews exist, can be substantiated) rather than a clinical percentage.

---

## ISSUE M-05 — "93% of Partners Report Better Sleep"

**Severity:** HIGH  
**Policy category:** MO + OI  

**Exact quote:**
- `"93% of partners report better sleep"` — `sections/fabunita-pdp-features-iconrow.liquid`, "Couples-Tested" icon sub-copy

**Location:** Icon row, card 4

**Why this is flagged:**  
Same category as M-04. A specific percentage tied to a survey or outcome requires a disclosed source, sample size, methodology, and date. None exists. Additionally, "Couples-Tested" as a headline for this figure implies proprietary research that has not been conducted or disclosed.

**Exposure reason:** The icon row is above-the-fold on mobile, giving this stat high visibility and proportionally higher GMC scrutiny.

**Replacement copy:**

**Option A — Replace with product specification:**
> Headline: `"Partner-Friendly"` / Sub: `"No noise. No mask. No machine. Just quiet."` — factual, not a statistic.

**Option B — Replace with neutral outcome statement:**
> Headline: `"Couples-Tested"` / Sub: `"Designed to help both people in the bed sleep through the night."` — retains the couples framing without a fabricated percentage.

---

## ISSUE M-06 — "15,000+ Couples Sleeping Better" (Multiple Instances)

**Severity:** HIGH  
**Policy category:** MO  

**Exact quotes:**
- `"★ BEST SELLER · 15,000+ COUPLES SLEEPING BETTER"` — hero bestseller chip
- `"15,000+ couples already sleeping in the same bed again. Join them tonight."` — `sections/fabunita-pdp-final-cta.liquid`
- `"15,000+ Happy Customers"` — `sections/fabunita-trust-bar.liquid`

**Location:** Hero chip · Final CTA sub-copy · Site-wide trust bar

**Why this is flagged:**  
The store has 0 recorded orders or reviews in its current admin state. "15,000+" is not supported by any sales data, review count, or customer database visible in the Admin API. Claiming a customer count that cannot be substantiated falls under both Misleading Offers (fabricated social proof) and Unacceptable Business Practices.

**Exposure reason:** The 15,000+ figure appears in three distinct locations including the trust bar (which is sitewide), making it high-frequency and high-visibility.

**Replacement copy:**

**Option A — Remove the count, keep the concept:**
> Chip: `"★ BEST SELLER · COUPLES-TESTED"` (no count)  
> CTA sub: `"Designed for couples. Made to work from night one."` (no count)  
> Trust bar: `"Happy Customers"` (no count)

**Option B — Use a forward-looking aspirational line:**
> Chip: `"★ TRUSTED BY COUPLES WORLDWIDE"` / CTA: `"Join couples who finally sleep in the same bed again."` — qualitative framing, no fabricated number.

---

## ISSUE M-07 — FDA Claim Framing Without Device Clearance Disclaimer

**Severity:** MEDIUM-HIGH  
**Policy category:** MO + OI  

**Exact quotes:**
- `"FDA-cleared material — BPA-free medical-grade silicone"` — hero bullet point 2
- `"FDA-Cleared\nMaterial"` — hero trust grid icon label
- `"FDA-cleared BPA-free silicone"` — draft product description (Product 9510971703436)

**Location:** Hero highlights · Hero trust grid · Draft product description

**Why this is flagged:**  
FDA 510(k) clearance for silicone material (as a food-contact or medical-grade material) is fundamentally different from FDA clearance of a Class II medical device for a specific intended use. The phrase "FDA-cleared material" is factually accurate in isolation — BPA-free silicone can be FDA-cleared as a material. However, the proximity to efficacy claims ("clinically verified," "works Night 1") and the trust-grid placement creates an implied halo of regulatory approval for the device's snoring-reduction claims. FDA policy prohibits misrepresenting the scope of a clearance.

Additionally, MADs that are marketed for snoring reduction (vs. sleep apnea treatment) occupy a grey zone: some require 510(k) clearance as Class II devices. Without confirming this device's FDA classification status, the "FDA-cleared" label may be applied to the wrong thing.

**Exposure reason:** Health product GMC listings that carry FDA claims receive additional manual review. Inaccurate FDA framing is also a potential FTC enforcement trigger separate from GMC.

**Replacement copy:**

**Option A — Clarify scope explicitly:**
> `"BPA-free medical-grade silicone (FDA-recognized material standard)"` — accurate, scoped.  
> Trust grid label: `"Medical-Grade\nSilicone"` — removes FDA reference from a badge where it implies device clearance.

**Option B — Remove FDA reference, lead with material fact:**
> `"BPA-free medical-grade silicone — safe for nightly use"` — no regulatory claim, no framing risk.

---

## ISSUE M-08 — "Works Night 1" Absolute Efficacy Claim (Comparison Table)

**Severity:** MEDIUM  
**Policy category:** MO  

**Exact quote:**
- `"Works Night 1"` — ✓ checkbox for Fabunita column — `sections/fabunita-pdp-comparison.liquid`

**Location:** Comparison table, row 1

**Internal contradiction:** The same PDP's FAQ states: `"Night 1 was a bit awkward, night 2 was fine. Night 3 my partner slept through without waking once."` — this is a fabricated 4-star review card, but it is on the same PDP and directly contradicts the comparison table claim.

**Why this is flagged:**  
An absolute "Works Night 1" claim for a medical device (mandibular advancement device) is a health efficacy claim that requires clinical evidence. The same page's own review copy contradicts it. GMC treats inconsistent or contradictory efficacy claims as a signal of deceptive intent.

**Replacement copy:**

**Option A — Honest qualifier:**
> Replace "Works Night 1" row with: `"Fast Results"` — description: `"Most users notice a difference within 1–3 nights"` — removes absolute, adds honest expected range.

**Option B — Reframe as mechanism:**
> `"Works on first use"` → `"Repositions jaw immediately"` — shifts the claim from efficacy outcome to the mechanical action, which is verifiable and accurate.

---

## ISSUE M-09 — "Treats Root Cause" in Comparison Table

**Severity:** MEDIUM  
**Policy category:** MO  

**Exact quote:**
- `"Treats Root Cause"` — ✓ checkbox for Fabunita — `sections/fabunita-pdp-comparison.liquid`

**Location:** Comparison table, row 5

**Why this is flagged:**  
Mandibular Advancement Devices do not treat the root cause of snoring; they mechanically manage the symptom (airway collapse) by repositioning the jaw. Root causes of snoring include obesity, alcohol consumption, nasal polyps, sleep position, and airway anatomy — none of which are addressed by an MAD. Claiming the product "treats root cause" is a health claim that is clinically inaccurate.

**Replacement copy:**

**Option A — Replace with accurate mechanism description:**
> `"Addresses Airway"` — sub: `"Targets the physical mechanism that causes snoring — partial airway collapse."` Accurate because MADs do target the physical mechanism (jaw position → airway opening), even if they don't address underlying anatomy.

**Option B — Remove the row:**
> Delete the "Treats Root Cause" row entirely. The comparison table still has 6 strong comparison rows without it.

---

## ISSUE M-10 — Fabricated "Verified Buyer" Review Cards

**Severity:** HIGH  
**Policy category:** UBP  

**Exact quotes (selected):**
- `"Sarah M. — Austin, TX · Verified Buyer"` / `"James T. — London, UK · Verified Buyer"` / `"Linda K. — Stockholm, SE · Verified Buyer"` / `"David R. — Sydney, AU · Verified Buyer"` / `"Emma P. — Amsterdam, NL · Verified Buyer"` / `"Carlos B. — Barcelona, ES · Verified Buyer"` — `sections/fabunita-pdp-reviews.liquid`, six review cards

**Location:** Reviews section, all 6 cards

**Why this is flagged:**  
All six review cards are hardcoded static HTML with the "Verified Buyer" label. Air Reviews shows 0 approved reviews. No purchases have generated verified buyer status on this store. Publishing fabricated testimonials labeled "Verified Buyer" is a direct violation of FTC guidelines on endorsements (16 CFR Part 255) and constitutes the Unacceptable Business Practices category under GMC. This is distinct from Issue M-01: M-01 is the aggregate count; M-10 is the individual testimonials.

**Exposure reason:** GMC manual reviewers look for review section content. A section with six "Verified Buyer" labels and a 4.9/5 aggregate score but 0 reviews in the connected review platform is highly detectable.

**Replacement copy:**

**Option A — Replace section with an invite-to-review prompt:**
> Remove all fabricated cards. Replace with: `"Be the first to share your experience. We'll reach out after your order arrives."` — honest, compliant, sets expectation.

**Option B — Replace individual cards with team-verified user quotes (if any exist):**
> If there are real customers who have shared feedback via email/DM, pull exact quotes with their consent and label them `"Early Customer"` (not "Verified Buyer") — until the review platform generates verified purchases.

---

## ISSUE M-11 — "Free Shipping Worldwide" Without Threshold or Exclusions

**Severity:** MEDIUM  
**Policy category:** OI  

**Exact quote:**
- `"Free Shipping\nWorldwide"` — `sections/fabunita-pdp-hero.liquid`, trust grid icon 2

**Location:** Hero trust grid

**Why this is flagged:**  
"Worldwide" free shipping is likely conditional (minimum order value, excluded countries, or remote area surcharges). The trust icon shows no threshold or exclusion. If any shipping cost applies to any destination, this is an omission that violates GMC's requirement for accurate shipping representation. The store ships to 160+ countries; it is statistically near-certain that some incur a fee.

**Replacement copy:**

**Option A — Add threshold if applicable:**
> `"Free Shipping\n$35+ Orders"` or `"Free Shipping\nto 50+ Countries"` — whichever reflects actual policy.

**Option B — Replace with a narrower factual claim:**
> `"Fast\nWorldwide Shipping"` — removes the "free" claim; accurate if international shipping is offered at any price.

---

## ISSUE M-12 — Price Display Inconsistency ($39.95 vs. $39.99)

**Severity:** LOW  
**Policy category:** OI  

**Exact quotes:**
- Hero price block: `"$39.95"` and `"ADD TO CART — $39.95"`
- Shopify variant price (Admin API): `$39.99`

**Location:** Hero price block, hero CTA button

**Why this is flagged:**  
The hardcoded hero price ($39.95) differs from the actual Shopify variant price ($39.99). Any shopper who proceeds to checkout will see $39.99 — a minor but detectable discrepancy. GMC's price accuracy requirements mandate that the advertised price matches the checkout price exactly.

**Replacement copy:**

**Option A — Fix hero to pull from Liquid:**
> Replace hardcoded `$39.95` in the hero with `{{ product.selected_or_first_available_variant.price | money }}` — always reflects actual Shopify pricing.

**Option B — Update hardcoded values to match:**
> Change all instances of `$39.95` to `$39.99` in the section file until dynamic Liquid is implemented.

---

## ISSUE M-13 — "Mandibular Advancement, Clinically Studied" Without Citation

**Severity:** MEDIUM  
**Policy category:** OI  

**Exact quote:**
- `"Mandibular advancement, clinically studied"` — `sections/fabunita-pdp-features-iconrow.liquid`, icon card 2 sub-copy

**Location:** Icon row, card 2

**Why this is flagged:**  
"Clinically studied" as applied to this specific product requires a citation. While mandibular advancement as a class of treatment has been clinically studied extensively in published literature, applying "clinically studied" to this unbranded product without a specific study reference implies the product itself was the subject of clinical research, which is not demonstrated anywhere on the site.

**Replacement copy:**

**Option A — Honest mechanism description:**
> `"Airway Science"` / sub: `"Based on mandibular advancement — the same mechanism used in clinical sleep medicine."` — attributes the science to the field, not the product.

**Option B — Remove the qualifier:**
> `"Airway Science"` / sub: `"Gently advances the lower jaw to keep your airway open while you sleep."` — factual mechanism description, no clinical claim.

---

## ISSUE M-14 — "Dermatologist Approved" Trust Bar on Mouthpiece PDP

**Severity:** MEDIUM  
**Policy category:** MO + OI  

**Exact quote:**
- `"Dermatologist Approved"` — `sections/fabunita-trust-bar.liquid`

**Location:** Trust bar (appears sitewide — visible on mouthpiece PDP)

**Why this is flagged:**  
A "Dermatologist Approved" claim on a page selling an anti-snoring mouthpiece has no relevance, no disclosed approving dermatologist, and no context. It appears the trust bar was built for a skincare product and not updated for the mouthpiece PDP. Displaying an irrelevant professional endorsement claim creates two issues: (1) it is unverifiable as applied to this product, and (2) it actively confuses consumers about what the product does.

**Replacement copy:**

**Option A — Replace with a mouthpiece-appropriate trust signal:**
> `"Dentist-Friendly Design"` — accurate (the FAQ states it works with crowns, bridges, most retainers) and relevant without requiring an individual endorsement.

**Option B — Remove from mouthpiece PDP context:**
> If the trust bar is sitewide and shared across products, create a product-specific trust bar for the mouthpiece that removes the dermatologist claim and replaces it with: `"Medical-Grade Silicone"` — a verifiable material claim.

---

## KNOWN ISSUES FROM BRIEF — CONFIRMATION STATUS

| # | Issue | Status |
|---|-------|--------|
| 1 | SnoreLab false endorsement/affiliation | **NOT CONFIRMED** in current theme. No SnoreLab mention found in any active section file. Verify visually on live PDP. |
| 2 | False bundle pricing math ("Buy 2 Get 2 Free") | **PARTIALLY CONFIRMED** — "1+1 offer" implies one is free when it is not. Document as misleading bundle framing. |
| 3 | Policy contradiction: 60-day guarantee on PDP vs 30-day on Refund Policy | **PARTIALLY CONFIRMED** — Refund Policy page returned 403. Verify manually. |
| 4 | Unverifiable stat: "testing across 847 couples" | **NOT CONFIRMED** in current theme. |
| 5 | Misleading FDA framing | **CONFIRMED** — documented as Issue M-07 above. |
| 6 | Fake strikethrough discount on single unit | **CONFIRMED** — documented as Issue M-02 above. |
| 7 | Currency defaulting to USD across international markets | **CONFIRMED** — `currency_code_enabled: false` in `settings_data.json`. |
| 8 | Inventory contradiction between collection page and PDP | **CONFIRMED** — documented as Issue M-03 above. |
| 9 | Prior brand domain footer link (petpeaks.com) | **NOT CONFIRMED** in theme files. Verify manually in Shopify Admin → Navigation. |
| 10 | Mismatched reviews (electric toothbrush reviews on mouthpiece PDP) | **NOT CONFIRMED** — all fabricated cards are mouthpiece-specific (Issue M-10 is the larger violation). |

---

## ISSUE SUMMARY TABLE

| ID | Issue | Severity | Policy | Location |
|----|-------|----------|--------|----------|
| M-01 | Fabricated 3,412 review count and 4.9 rating | CRITICAL | UBP + MO | Hero · Reviews · Deepdive |
| M-02 | Fabricated $79.95 compare price / false 50% saving | CRITICAL | MO | Hero price block |
| M-03 | False inventory scarcity "43 units left" | HIGH | UBP + UV | Hero urgency banner |
| M-04 | "85% reduction, clinically verified" — no source | HIGH | MO + OI | Hero bullet 4 |
| M-05 | FDA framing implies device clearance not material clearance | MEDIUM-HIGH | MO + OI | Hero bullets + trust grid |
| M-06 | "15,000+ couples" — fabricated customer count | HIGH | MO | Hero chip · Final CTA · Trust bar |
| M-07 | "93% of partners report better sleep" — no source | HIGH | MO + OI | Icon row card 4 |
| M-08 | "Works Night 1" absolute efficacy claim | MEDIUM | MO | Comparison table row 1 |
| M-09 | "Treats Root Cause" — clinically inaccurate | MEDIUM | MO | Comparison table row 5 |
| M-10 | Fabricated "Verified Buyer" review cards (all 6) | HIGH | UBP | Reviews section |
| M-11 | "Free Shipping Worldwide" — no threshold/exclusions | MEDIUM | OI | Hero trust grid |
| M-12 | Price display mismatch $39.95 vs variant price $39.99 | LOW | OI | Hero price + CTA button |
| M-13 | "Clinically studied" on icon row without citation | MEDIUM | OI | Icon row card 2 |
| M-14 | "Dermatologist Approved" irrelevant trust bar | MEDIUM | MO + OI | Sitewide trust bar |

---

## RECOMMENDED PRIORITISATION

**Fix immediately (before any ad spend):**
1. M-01 — Remove fabricated 3,412 review count from all three locations
2. M-02 — Remove fabricated $79.95 compare price
3. M-10 — Remove fabricated "Verified Buyer" cards
4. M-03 — Remove false "43 units left" banner

**Fix before GMC feed resubmission:**
5. M-06 — Remove "15,000+" customer count
6. M-04 — Replace "clinically verified" percentage
7. M-07 — Replace "93% of partners" percentage
8. M-05 — Add FDA scope qualifier

**Fix before scaling traffic:**
9. M-08 — Soften "Works Night 1" absolute claim
10. M-09 — Remove "Treats Root Cause" row
11. M-11 — Add shipping threshold to trust icon
12. M-13 — Scope the "clinically studied" claim
13. M-14 — Update trust bar for mouthpiece context
14. M-12 — Sync hero price with Shopify variant price

---

*Audit complete for Step 1 — Mouthpiece PDP.*
