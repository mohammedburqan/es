# GMC Misrepresentation Compliance Audit
## Site-Wide Issues — Fabunita Store
**Audit Date:** 2026-07-07  
**Auditor:** Discovery-only pass — no copy changes applied  
**Scope:** Active theme (OnlineStoreTheme/155497824396) — cross-product and global elements  
**Sources examined:** `settings_data.json`, `sections/fabunita-trust-bar.liquid`, `templates/product.electric-toothpaste.json` (`scroll-text` section), Air Reviews global app embed configuration, Shopify Admin API (currency settings, product metafields), Shopify product meta descriptions across all four active products

---

> **DISCOVERY ONLY.** No files have been modified. Replacement copy options below are candidate drafts for team review. Approve one option per issue before any live edit.

---

## POLICY CATEGORIES REFERENCED

| Code | GMC Category |
|------|-------------|
| **MO** | Misleading offers — false pricing, false discounts, unverifiable statistics |
| **UBP** | Unacceptable business practices — deceptive tactics, review manipulation, identity misrepresentation |
| **OI** | Omission of information — required disclaimers absent, incomplete conditions |
| **UV** | Unavailable offers — products advertised as available when inventory is depleted |

---

## SCOPE NOTE

This file covers issues that span multiple PDPs or affect global theme elements. Product-specific issues are documented in:
- `gmc-audit-mouthpiece-pdp.md` — Anti-Snoring Mouthpiece (14 issues, M-01 to M-14)
- `gmc-audit-hairbrush-pdp.md` — Curl Detangling Brush (11 issues, B-01 to B-11)
- `gmc-audit-electrictoothbrush-pdp.md` — Adult + Kids Electric Toothbrush (13 issues, T-01 to T-10, K-01 to K-03)

Site-wide issues prefix: **SW-**

---

## ISSUE SW-01 — Air Reviews Global JSON-LD Embed Injects Fabricated aggregateRating Across All Product Pages

**Severity:** CRITICAL  
**Policy category:** UBP  

**Exact data (confirmed in `settings_data.json`):**
- The Air Reviews global app embed is active store-wide. It injects `aggregateRating` JSON-LD into every product page using `air_reviews_product.review_count` and `air_reviews_product.review_avg` metafields.
- This injection occurs regardless of whether the Air Reviews app block is enabled or disabled on individual templates.

**Per-product impact:**

| Product | review_count | review_avg | Review source | App block on template | JSON-LD signal to Google |
|---------|-------------|-----------|--------------|----------------------|-------------------------|
| Mouthpiece | 0 | 0.0 | None | Not present | 0 stars / 0 reviews — conflicts with hardcoded 4.9/3,412 HTML |
| Curl Brush | 101 | 5.0 | AliExpress (all unverified) | Disabled | 5.0 stars / 101 reviews — fabricated |
| Adult Toothbrush | 122 | 5.0 | AliExpress (122 identical records) | Disabled | 5.0 stars / 122 reviews — fabricated |
| Kids Toothbrush | Not set | Not set | None | Not present | No signal |

**Why it's flagged:**  
1. **Mouthpiece:** aggregateRating of 0/0 in JSON-LD while the visible page claims 4.9/3,412 — directly contradictory, detectable by GMC crawlers.  
2. **Curl Brush:** 5.0/101 in JSON-LD from AliExpress reviews. App block disabled — no reviews visible to shoppers — but Google's crawler reads 101 reviews at 5.0.  
3. **Adult Toothbrush:** 5.0/122 in JSON-LD from 122 identical AliExpress records.

Google's Shopping review policies require that `aggregateRating` values represent genuine, verified consumer reviews.

**Option A:** Set `air_reviews_product.review_count` to `0` and `review_avg` to `null` on all products with AliExpress-sourced values. The embed will inject `aggregateRating: 0` or omit the block.

**Option B:** In `settings_data.json`, disable the Air Reviews global app embed entirely. Re-enable only after verified post-purchase reviews are collected.

---

## ISSUE SW-02 — "15,000+ Happy Customers" — Fabricated Customer Count in Sitewide Trust Bar

**Severity:** CRITICAL  
**Policy category:** UBP + MO  

**Exact quote:**
- `"15,000+ Happy Customers"` — `sections/fabunita-trust-bar.liquid`, trust bar item

**Also appears as:**
- `"★ BEST SELLER · 15,000+ COUPLES SLEEPING BETTER"` — mouthpiece PDP hero chip (M-06)
- `"15,000+ couples already sleeping in the same bed again."` — mouthpiece PDP final CTA (M-06)

**Why it's flagged:**  
The trust bar appears across the entire store. The store's current review and order signals show 0 verified purchases. A sitewide false customer count means every page — PDP, homepage, collection pages, cart — carries this false social proof signal.

**Option A:** Replace `"15,000+ Happy Customers"` → `"Customer Happiness Guaranteed"`

**Option B:** Replace with `"30-Day Money-Back Guarantee"` — accurate, verifiable, more useful to the consumer.

---

## ISSUE SW-03 — "Dermatologist Approved" in Sitewide Trust Bar

**Severity:** HIGH  
**Policy category:** MO + OI  

**Exact quote:**
- `"Dermatologist Approved"` — `sections/fabunita-trust-bar.liquid`, trust bar item (sitewide)

**Why it's flagged:**  
This claim appears on all four Fabunita products:
- Anti-Snoring Mouthpiece — dental/sleep device; dermatology is irrelevant
- Curl Detangling Brush — hair tool; dermatology is tangential
- Adult Electric Toothbrush — dental device; dermatology is irrelevant
- Kids Electric Toothbrush — dental device for children; dermatology is irrelevant

Under FTC 16 CFR Part 255.3, an expert endorsement must be from a genuine expert acting within their area of expertise. No dermatologist is identified, no approval process is described.

**Option A:** Replace with `"Safe Materials"` or `"BPA-Free Materials"` — applies accurately to all four products without implying professional endorsement.

**Option B:** Create product-specific trust bars per template. For the mouthpiece: `"Dentist-Friendly Design"`. For the toothbrush: `"Food-Grade Silicone"`. For the brush: `"Dermatologist Tested"` only if an actual test has been performed.

---

## ISSUE SW-04 — Currency Display Without ISO Code — All Prices Show as "$" Regardless of Visitor Market

**Severity:** HIGH  
**Policy category:** OI  

**Exact data:**
- `currency_code_enabled: false` — confirmed in `settings_data.json`
- Store ships to 160+ countries
- All prices display as `$` with no ISO currency code
- Affected: Mouthpiece ($39.99), Curl Brush ($29.00), Adult Toothbrush ($49.00 / compare $70.00), Kids Toothbrush ($40.00 / compare $65.00), Mouthpiece hardcoded compare ($79.95)

**Why it's flagged:**  
When `currency_code_enabled` is false, Shopify renders prices using only `$` without specifying USD/AUD/CAD/etc. UK visitors see `$39.99` and may interpret as GBP (£39.99 ≈ $51 USD). Australian visitors may assume AUD (AUD 39.99 ≈ $26 USD). GMC requires prices in Shopping ads to match the currency of the targeted market.

**Option A:** Set `currency_code_enabled: true` in `settings_data.json`. All prices display as `$39.99 USD` — unambiguous for international visitors.

**Option B:** Use Shopify Markets to serve GBP to UK, AUD to AU, EUR to EU. Each market's Shopping feed shows correct local currency.

---

## ISSUE SW-05 — "Free Shipping" Claimed Across All Four Products Without Threshold or Geographic Qualifier

**Severity:** MEDIUM  
**Policy category:** OI  

**Exact quotes (across all products):**
- `"Free Shipping\nWorldwide"` — mouthpiece hero trust grid (M-11)
- `"FREE SHIPPING GLOBLY"` — brush PDP trust icon row (B-04)
- `"Free shipping."` — adult toothbrush SEO meta description (T-10)
- `"Free shipping."` — kids toothbrush SEO meta description

**Why it's flagged:**  
A consistent "Free shipping" claim across all four products and their SEO meta descriptions — which feed directly into GMC Shopping ad copy — creates a blanket representation that all orders ship for free to all destinations. The store ships to 160+countries; it is near-certain that some destinations incur a fee. The meta description instances are particularly high-exposure as direct Shopping feed inputs.

**Option A:** Replace all unqualified "Free shipping" → `"Free shipping on orders over $[threshold]"` or `"Free shipping to [X] countries"`. Update all four meta descriptions and trust elements consistently.

**Option B:** Remove "Free shipping" from all four `global.description_tag` metafields. On PDPs, retain a qualified claim only: `"Free shipping on orders $[threshold]+"`.

---

## ISSUE SW-06 — Refund Policy Page — Content Unverifiable; Potential Conflict with PDP Claims

**Severity:** MEDIUM  
**Policy category:** OI  

**Known claims on PDPs:**
- Mouthpiece: `"30-night silent guarantee"` / meta description: `"30-day money-back guarantee"`
- Brush FAQ: `"30-day return policy, item must be in original condition, unworn or unused, with tags, and in its original packaging"`
- Brush trust icon: `"30 DAY RETURNS"` (unconditional framing)

**Known gap:** The actual Refund Policy page at `/policies/refund-policy` returned 403 during the audit.

**Action required (cannot be resolved without manual access):**  
Read the actual `/policies/refund-policy` page and verify:
- Does the window match "30 days" on all products?
- Are conditions (original packaging, unused) consistent with PDP claims?
- Is the mouthpiece "30-night" framing addressed?

Update PDP copy and policy page to be consistent. The more restrictive statement (original packaging required, unused) should be displayed prominently — not buried in FAQ while the trust icon implies unconditional returns.

---

## ISSUE SW-07 — Disabled Scroll-Text Section Contains Active False Offer Claims (Adult Toothbrush Template)

**Severity:** MEDIUM  
**Policy category:** MO  

**Exact quotes (from `scroll_text_9NmJy7` in `templates/product.electric-toothpaste.json`):**
- `"Buy Now and Get 30% Off on the Kids Brush"`
- `"Buy Now and Get Free Toothpaste"`

**Location:** `sections/scroll-text`, section key `scroll_text_9NmJy7` — currently `"disabled": true`

**Why it's flagged:**  
Both claims are currently inactive. However:
1. No 30% Kids Brush discount is active in Shopify Admin.
2. No free toothpaste product, bundle variant, or gift-with-purchase exists.
3. The disabled state is a single JSON key — it can be toggled in the Shopify theme editor without any code change, making accidental re-activation a realistic risk.

**Option A:** Update both claims to reflect actual configured offers before re-enabling.

**Option B:** Delete `scroll_text_9NmJy7` from `templates/product.electric-toothpaste.json` and from the `order` array. Add a fresh section when a real offer is ready.

---

## ISSUE SW-08 — Footer Navigation Link to Prior Brand Domain (petpeaks.com) — Unconfirmed, Requires Manual Verification

**Severity:** MEDIUM (if confirmed)  
**Policy category:** UBP  

**Status:** NOT CONFIRMED during this audit. Footer.liquid uses dynamic Shopify navigation menus rendered via the `linklists` Liquid object — link content is stored in Shopify Admin → Navigation, not in theme files.

**Why it would be flagged if confirmed:**  
A footer link to petpeaks.com on every Fabunita page creates identity confusion, implies affiliation with a different business, and is flagged during GMC manual review if the target domain does not appear to be owned by the same merchant.

**Action required:** Navigate to Shopify Admin → Online Store → Navigation → Footer menu. Verify whether a link to petpeaks.com (or any non-Fabunita domain) exists.

**Option A:** Delete the petpeaks.com link from footer navigation.

**Option B:** If petpeaks.com is a separate brand operated by the same entity, add a footer disclosure: `"petpeaks.com is also operated by [Business Legal Name]."`

---

## CROSS-PRODUCT PATTERNS — RISK AGGREGATION NOTE

| Pattern | Products affected | Systemic fix |
|---------|-----------------|-------------|
| AliExpress review imports in Air Reviews | Curl Brush (101), Adult Toothbrush (122) | Purge AliExpress records, zero metafields, collect genuine reviews |
| Fabricated compare-at prices | Adult Toothbrush ($70.00), Kids Toothbrush ($65.00), Mouthpiece (hardcoded $79.95) | Remove all compare-at prices or document legitimate prior price periods |
| All inventory zero or negative, products appear purchasable | All four products | Disable overselling or add back-order disclosure; suppress from Shopping feed until restocked |
| Unqualified "Free shipping" in meta descriptions and trust elements | All four products | Standardise shipping claim with threshold or qualifier across all products and meta descriptions |
| Hardcoded or unverifiable customer counts / statistics | All four products | Remove all specific numbers (3,412 reviews, 15,000+ customers, 93% partners, 85% reduction) until verifiable |

---

## ISSUE SUMMARY TABLE

| ID | Issue | Severity | Policy | Scope |
|----|-------|----------|--------|-------|
| SW-01 | Air Reviews global embed injects false aggregateRating JSON-LD sitewide | CRITICAL | UBP | All product pages |
| SW-02 | "15,000+ Happy Customers" fabricated count in sitewide trust bar | CRITICAL | UBP + MO | Sitewide trust bar |
| SW-03 | "Dermatologist Approved" irrelevant professional endorsement in sitewide trust bar | HIGH | MO + OI | Sitewide trust bar |
| SW-04 | `currency_code_enabled: false` — all prices display as "$" without ISO code for 160+ country audience | HIGH | OI | All price displays sitewide |
| SW-05 | "Free shipping" claimed across all four products with no threshold or qualifier | MEDIUM | OI | All four products + meta descriptions |
| SW-06 | Refund Policy page unverifiable — potential conflict between PDP claims and actual policy | MEDIUM | OI | Policy page (manual verification required) |
| SW-07 | Disabled scroll-text contains "30% Off on the Kids Brush" + "Free Toothpaste" — false offers that activate on toggle | MEDIUM | MO | Adult toothbrush template |
| SW-08 | Footer link to petpeaks.com (prior brand) — unconfirmed, requires manual verification | MEDIUM (if confirmed) | UBP | Footer navigation |

---

## RECOMMENDED PRIORITISATION

**Fix immediately (sitewide suspension risk):**
1. SW-01 — Disable Air Reviews global embed or zero out AliExpress-sourced metafields
2. SW-02 — Remove "15,000+ Happy Customers" from the trust bar
3. SW-04 — Enable `currency_code_enabled: true` in `settings_data.json`

**Fix before next Shopping feed crawl:**
4. SW-03 — Replace "Dermatologist Approved" with a relevant cross-product trust signal
5. SW-05 — Add shipping threshold or qualifier to all four meta descriptions and trust icons

**Verify manually and fix:**
6. SW-06 — Read actual Refund Policy page; reconcile with PDP claims
7. SW-08 — Check footer navigation for petpeaks.com; remove if confirmed

**Fix at next copy review cycle:**
8. SW-07 — Update or delete the disabled scroll-text section

---

*Site-Wide audit complete. All four audit files:*
- *`gmc-audit-mouthpiece-pdp.md` — 14 issues (M-01 to M-14)*
- *`gmc-audit-hairbrush-pdp.md` — 11 issues (B-01 to B-11)*
- *`gmc-audit-electrictoothbrush-pdp.md` — 13 issues (T-01 to T-10, K-01 to K-03)*
- *`gmc-audit-sitewide.md` — 8 issues (SW-01 to SW-08)*

*Total: 46 issues identified across 4 products + sitewide scope.*
*Critical issues requiring immediate action: 8 (M-01, M-02, M-10, B-01, B-02, T-01, T-02, T-03 + SW-01, SW-02).*
