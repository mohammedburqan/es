# GMC Misrepresentation Compliance Audit
## Product: Fabunita Curl Detangling Brush PDP
**Audit Date:** 2026-07-07  
**Auditor:** Discovery-only pass — no copy changes applied  
**Scope:** Active theme (OnlineStoreTheme/155497824396), Product ID 8298234380428 (ACTIVE), template suffix: `brush`  
**Sources examined:** `templates/product.brush.json`, `main-product` section, `sections/shoppable-video-new`, `sections/image-with-text` (×2), `sections/rich-text` ("30-Day Happiness Guarantee"), `sections/lumin-hero`, `sections/collapsible-content` (FAQ), `sections/apps` (Air Reviews app block — disabled), product metafields (Air Reviews), Shopify variant pricing and inventory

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

## SEVERITY SCALE

| Level | Definition |
|-------|-----------|
| **CRITICAL** | High likelihood of GMC suspension; confirmed factual falsehood or identity misrepresentation |
| **HIGH** | Unverifiable stat or absolute claim that creates material consumer harm risk |
| **MEDIUM** | Ambiguous framing; fixable with a qualifying clause |
| **LOW** | Minor inconsistency; low direct risk but worth correcting |

---

## PRODUCT DATA SUMMARY

| Field | Value |
|-------|-------|
| Product title | Fabunita Curl Detangling Brush |
| Product handle | `curl-brush-for-curly-hair` |
| Template | `product.brush` |
| Variants (all $29.00) | Green (−8 units) · Pink (0 units) · Biege (−3 units) · Purple (−1 unit) |
| Compare-at price | None set (no fabricated strikethrough) |
| Air Reviews review_count | 101 (source: AliExpress, verified: false, published: 0) |
| Air Reviews review_avg | 5.0 |
| SEO meta description | "The Fabunita curl detangling brush defines curls and eliminates frizz without breakage. Gentle on natural hair, kid-safe, and tear-free. Available in 4 colours. Free shipping." |

---

## ISSUE B-01 — Wrong Brand Name ("grabora") in 30-Day Guarantee Section

**Severity:** CRITICAL  
**Policy category:** UBP  

**Exact quote:**
- `"At grabora, we're all about making you feel spectacular. That's why we offer a 30-day risk-free guarantee. Not absolutely in love with your purchase? No problem! Just return it within 30 days for a full refund, no questions asked. Your delight is our top priority!"` — `rich-text` section in `templates/product.brush.json`, "30-Day Happiness Guarantee" block

**Location:** Product page body — 30-Day Happiness Guarantee rich-text section

**Why this is flagged:**  
The product page is for a **Fabunita**-branded product (`vendor: "Fabunita"`), sold through a Fabunita-branded Shopify store. The rich-text section identifies the seller as **"grabora"** — a different business name. This appears to be legacy copy left over from a template or a previous brand iteration.

Displaying a different business name on a product page is a direct violation of GMC's Unacceptable Business Practices policy, which requires merchants to accurately represent their business identity. If the merchant's GMC account is registered as Fabunita but a PDP explicitly names a different company, this is a material misrepresentation that triggers manual review and can result in account suspension. FTC guidelines similarly require businesses to accurately identify themselves to consumers.

**Exposure reason:** The rich-text section is a prominent, above-the-fold-equivalent trust section. The business name ("grabora") appears in italics in the body copy, making it clearly visible as a named entity.

**Replacement copy:**

**Option A — Replace brand name, keep guarantee structure:**
> `"At Fabunita, we're all about making you feel spectacular. That's why we offer a 30-day risk-free guarantee. Not absolutely in love with your purchase? Return it within 30 days for a full refund — no questions asked. Your satisfaction is everything to us."`

**Option B — Rewrite as a plain guarantee statement:**
> `"30-Day Satisfaction Guarantee. Try the Fabunita Curl Brush risk-free. If it's not right for you, return it within 30 days for a full refund. No forms. No friction. Just email info@fabunita.com."` — removes narrative brand-name framing, keeps the commitment.

---

## ISSUE B-02 — AliExpress-Imported Reviews Populating Air Reviews Metafields

**Severity:** CRITICAL  
**Policy category:** UBP  

**Exact data:**
- `air_reviews_product.review_count`: **101** (type: number_integer)
- `air_reviews_product.review_avg`: **5.0** (type: string)
- All 101 reviews: `"source": "AliExpress"`, `"verified": false`, `"published": 0`
- Review languages: Spanish (CO, CL, ES), Portuguese (BR), French (FR), Ukrainian (UA), Hebrew (IL)
- `statusBeforeTrash`: `"disapproved"` on all reviewed records — all were previously disapproved and then re-approved

**Location:** Air Reviews app metafields; Air Reviews app block is **disabled** on the brush PDP (`"disabled": true` in `templates/product.brush.json`), but metafield values remain active and globally readable.

**Why this is flagged:**  
The 101 reviews in Air Reviews are not from verified Shopify purchasers. They are imported from AliExpress and re-attributed to the Fabunita Shopify product page. All records show `"verified": false` and `"source": "AliExpress"`.

Two distinct GMC exposure vectors exist:

1. **JSON-LD aggregateRating:** The Air Reviews global app embed injects `aggregateRating` JSON-LD using the metafields. Because these are non-zero (101 / 5.0), Google's crawler reads **101 reviews at 5.0 stars** — even though no reviews are displayed to shoppers. This creates a verified-data discrepancy.

2. **FTC disclosure violation:** Presenting AliExpress reviews as product reviews for a Fabunita Shopify product violates FTC endorsement guidelines (16 CFR Part 255). Reviews must reflect genuine purchaser experience with the specific product being sold.

Additionally, `statusBeforeTrash: "disapproved"` across all records indicates these reviews were rejected then manually re-approved — a pattern consistent with active review dataset manipulation.

**Replacement copy:**

**Option A — Disable the global Air Reviews JSON-LD embed for this product:**
> Set the `air_reviews_product.review_count` metafield to `0` until real verified-purchase reviews are collected. Do NOT display or structured-data-expose AliExpress-sourced reviews.

**Option B — Collect genuine reviews from actual Shopify purchasers:**
> Keep the Air Reviews app block disabled. Remove or zero out the metafield values. Set up post-purchase email flows to request genuine reviews from real buyers.

---

## ISSUE B-03 — All Variants Out of Stock / Negative Inventory, Product Shown as Available

**Severity:** HIGH  
**Policy category:** UV  

**Exact data (Admin API):**
- Green: −8 units · Pink: 0 units · Biege: −3 units · Purple: −1 unit

**Location:** Product page (all colour variants via the standard `main-product` variant picker)

**Why this is flagged:**  
All four variants have zero or negative inventory. The Shopify `main-product` section renders an "Add to Cart" button if overselling is enabled, regardless of actual stock. GMC's Unavailable Offers policy requires that products listed in the feed be genuinely in stock and shippable within the stated timeframe.

**Replacement copy:**

**Option A — Pause Shopping ads until stock is replenished.**

**Option B — Enable out-of-stock messaging on the PDP:**
> Disable "Continue selling when out of stock" for these variants. The product page will display "Sold out" per variant, which is GMC-compliant.

---

## ISSUE B-04 — "FREE SHIPPING GLOBLY" — Typo + Unqualified Shipping Claim

**Severity:** MEDIUM  
**Policy category:** OI  

**Exact quote:**
- `"FREE SHIPPING GLOBLY"` — `main-product` section, `icon-with-text` block, icon 1 heading

**Location:** Product page trust icon row

**Why this is flagged:**  
"GLOBLY" is a misspelling of "GLOBALLY". Beyond the typo, unconditional global free shipping on a $29 item is extremely unlikely to be literally true across all 160+ shipping destinations. If any destination incurs a shipping charge, the omission is an OI violation.

**Replacement copy:**

**Option A:** `"FREE SHIPPING"` with sub-line: `"On orders $29+ · Most countries"`

**Option B:** `"FAST WORLDWIDE SHIPPING"` — removes the "free" claim while retaining global scope.

---

## ISSUE B-05 — "30 DAY RETURNS" in Trust Block Omits Conditions

**Severity:** MEDIUM  
**Policy category:** OI  

**Exact quote:**
- `"30 DAY RETURNS"` — `main-product` section, `icon-with-text` block, icon 2 heading

**Actual return policy (from FAQ):**
> `"item must be in the same condition that you received it, unworn or unused, with tags, and in its original packaging"`

**Why this is flagged:**  
The trust icon communicates unconditional 30-day returns. The actual policy requires original unused condition with original packaging — significant conditions a shopper reading only the trust icon would not know.

**Replacement copy:**

**Option A:** `"30-DAY RETURNS"` with sub-line: `"Unused, in original packaging"`

**Option B:** `"30-Day Satisfaction Guarantee"` — softer framing that implies conditions without overpromising.

---

## ISSUE B-06 — "Cuts Your Styling Time in Half" — Unverifiable Quantitative Claim

**Severity:** HIGH  
**Policy category:** MO + OI  

**Exact quote:**
- `"Cuts your styling time in half"` — `lumin-hero` section, feature panel 3 heading

**Why this is flagged:**  
"In half" is a specific quantitative claim — a 50% reduction — requiring a consumer study or timing data to substantiate. No source is cited. GMC's Misleading Offers policy flags unsubstantiated performance statistics.

**Replacement copy:**

**Option A:** `"Spend less time styling, more time living"` — benefit framing, no percentage.

**Option B:** `"Most styles done in under 10 minutes"` — matches existing sub-copy and is more defensible.

---

## ISSUE B-07 — "No More Frizz" + "Seals the Cuticle" + "even in Humidity"

**Severity:** MEDIUM  
**Policy category:** MO  

**Exact quotes:**
- `"No more frizz or fluff"` — `lumin-hero` section, feature panel 4 heading
- `"Seals the cuticle for a silky, frizz-free finish—even in humidity."` — feature panel 4 sub-copy

**Why this is flagged:**  
"No more frizz" is an absolute claim. "Seals the cuticle" is technically inaccurate — a detangling brush does not seal cuticles (requires heat, steam, or chemical conditioning). "Even in humidity" amplifies the absolute claim into the highest-frizz-risk condition.

**Replacement copy:**

**Option A:** Heading: `"Frizz Under Control"` / Sub: `"Smooths the hair shaft as you brush, locking in moisture and reducing the look of frizz — even in humid conditions."`

**Option B:** Heading: `"Silky, Smooth Finish"` / Sub: `"Glides through curls and helps lock in shine, so you spend less time fighting frizz."`

---

## ISSUE B-08 — "Instantly Pop into Smooth, Shiny Clumps"

**Severity:** MEDIUM  
**Policy category:** MO  

**Exact quote:**
- `"Brush downward slowly, and you'll see your curls instantly pop into smooth, shiny clumps."` — `image-with-text` section

**Why this is flagged:**  
"Instantly" is an absolute performance qualifier. Results depend on hair type, moisture level, product load, and technique.

**Replacement copy:**

**Option A:** `"Brush downward slowly, and watch your curls pop into smooth, shiny clumps — most users see visible definition on the first pass."`

**Option B:** `"Brush downward slowly through damp curls. Each stroke smooths and defines — no fighting, no re-dos."`

---

## ISSUE B-09 — FAQ: "Right Away. Most People See Visible Definition on Their First Try."

**Severity:** MEDIUM  
**Policy category:** MO  

**Exact quote:**
- `"Right away. Most people see visible definition and smoother curls on their first try — especially if you use it on wet, product-coated hair."` — FAQ item 3

**Why this is flagged:**  
"Right away" is an absolute temporal claim. "Most people" implies a majority without a supporting consumer study. The prerequisite ("wet, product-coated hair") is significant and partially contradicts the "right away" framing.

**Replacement copy:**

**Option A:** `"On wet hair with a styling product? Many users see a difference immediately. On dry or product-free hair, results vary — prep matters."`

**Option B:** `"Results depend on your hair prep. Start with damp, product-coated hair for the best first-use experience."`

---

## ISSUE B-10 — Meta Description: "Free Shipping" Without Conditions

**Severity:** MEDIUM  
**Policy category:** OI  

**Exact quote:**
- `"The Fabunita curl detangling brush defines curls and eliminates frizz without breakage. Gentle on natural hair, kid-safe, and tear-free. Available in 4 colours. Free shipping."` — `global.description_tag` metafield

**Why this is flagged:**  
The meta description feeds directly into GMC product data. "Free shipping" without a threshold creates OI exposure. "Eliminates frizz" is an absolute claim (same category as B-07).

**Replacement copy:**

**Option A:** `"The Fabunita curl detangling brush defines curls and reduces frizz without breakage. Gentle on natural hair, kid-safe, and tear-free. Available in 4 colours."`

**Option B:** `"...reduces frizz without breakage... Available in 4 colours. Free shipping on qualifying orders."`

---

## ISSUE B-11 — FAQ: "Most Dupes Only Look the Part" — Unsupported Comparative Claim

**Severity:** LOW  
**Policy category:** MO  

**Exact quote:**
- `"Most dupes only look the part — they don't glide, define, or hold curls the same way."` — FAQ item 2

**Why this is flagged:**  
Direct comparative performance claim against a class of competitors without a third-party comparative test. LOW severity — FAQ body copy, qualitative language.

**Replacement copy:**

**Option A:** `"Most curl brushes are built for detangling, not defining. This one is engineered to clump curls as it glides — so you get definition and detangling in one pass."`

**Option B:** Remove the question; replace with a question about material or curl type compatibility.

---

## ISSUE SUMMARY TABLE

| ID | Issue | Severity | Policy | Location |
|----|-------|----------|--------|----------|
| B-01 | Wrong brand name "grabora" in guarantee section | CRITICAL | UBP | Rich-text guarantee section |
| B-02 | 101 AliExpress-imported reviews — all unverified, populating JSON-LD aggregateRating | CRITICAL | UBP | Air Reviews metafields / global embed |
| B-03 | All 4 variants out of stock / negative inventory, product shown as available | HIGH | UV | All variant Add-to-Cart buttons |
| B-04 | "FREE SHIPPING GLOBLY" — typo + unqualified shipping claim | MEDIUM | OI | Trust icon row |
| B-05 | "30 DAY RETURNS" omits conditions (unused, original packaging required) | MEDIUM | OI | Trust icon row |
| B-06 | "Cuts your styling time in half" — unverifiable 50% quantitative claim | HIGH | MO + OI | Lumin-hero feature panel 3 |
| B-07 | "No more frizz" + "Seals the cuticle" + "even in humidity" — absolute claims | MEDIUM | MO | Lumin-hero feature panel 4 |
| B-08 | "Instantly pop into smooth, shiny clumps" — absolute speed claim | MEDIUM | MO | How-to image-with-text section |
| B-09 | FAQ: "Right away. Most people see visible definition" — no source | MEDIUM | MO | FAQ item 3 |
| B-10 | Meta description: "Free shipping" + "eliminates frizz" — unqualified claims in feed copy | MEDIUM | OI + MO | Product meta description |
| B-11 | FAQ: "Most dupes only look the part" — unsupported comparative claim | LOW | MO | FAQ item 2 |

---

## RECOMMENDED PRIORITISATION

**Fix immediately (before any ad spend):**
1. B-01 — Replace "grabora" with "Fabunita" in guarantee section
2. B-02 — Zero out Air Reviews metafields or disable global JSON-LD embed until genuine reviews exist
3. B-03 — Disable overselling / show out-of-stock on all variants until restocked

**Fix before GMC feed resubmission:**
4. B-06 — Replace "Cuts your styling time in half"
5. B-10 — Update meta description: soften "eliminates frizz," qualify "free shipping"
6. B-04 — Fix "GLOBLY" typo; add shipping qualifier

**Fix before scaling traffic:**
7. B-07 — Replace "Seals the cuticle" + "No more frizz"
8. B-05 — Add return conditions to trust icon
9. B-08 — Replace "instantly"
10. B-09 — Qualify FAQ efficacy claim
11. B-11 — Reframe comparative FAQ answer

---

*Audit complete for Step 2 — Curl Detangling Brush PDP.*
