# GMC Misrepresentation Compliance Audit
## Product: Fabunita Electric Toothbrush PDPs (Adult + Kids)
**Audit Date:** 2026-07-07  
**Auditor:** Discovery-only pass — no copy changes applied  
**Scope:** Active theme (OnlineStoreTheme/155497824396)  
— Adult: Product ID 8277145354380 (ACTIVE), handle `sonic-electric-toothbrush`, template suffix: `electric-toothpaste`  
— Kids: Product ID 8281379635340 (ACTIVE), handle `electric-toothbrush-for-kids`, template suffix: `the-brush-kida`  
**Sources examined:** `templates/product.electric-toothpaste.json`, `templates/product.the-brush-kida.json`, `sections/main-product`, `sections/scroll-text`, `sections/random-number`, `sections/shoppable-video-new`, `sections/lumin-hero`, `sections/lumin-grids`, `sections/image-with-text` (×2), `sections/multicolumn`, `sections/collapsible-content` (FAQ), `sections/apps` (Air Reviews — disabled), product metafields (Air Reviews), Shopify variant pricing and inventory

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

## PRODUCT DATA SUMMARY

### Adult Electric Toothbrush

| Field | Value |
|-------|-------|
| Product title | Fabunita Sonic Electric Toothbrush (adult) |
| Product handle | `sonic-electric-toothbrush` |
| Template | `product.electric-toothpaste` |
| Variants | White (−2 units) · Blue (0 units) · Pink (−1 unit) · Green (−1 unit) |
| Sale price | $49.00 |
| Compare-at price | **$70.00** (real Shopify variant field — live strikethrough on PDP) |
| Air Reviews review_count | 122 (all source: AliExpress, verified: false, published: 0) |
| Air Reviews review_avg | 5.0 |
| SEO meta description | "cleans 5× better than manual brushing with 360° coverage in 30 seconds. Available in White, Blue, Pink & Green. Free shipping." |

### Kids Electric Toothbrush

| Field | Value |
|-------|-------|
| Product title | Fabunita Electric Toothbrush for Kids |
| Product handle | `electric-toothbrush-for-kids` |
| Template | `product.the-brush-kida` |
| Variants | 9 variants across Pink / Blue / Green (all at exactly 0 units) |
| Sale price | $40.00 |
| Compare-at price | **$65.00** (real Shopify variant field — live strikethrough on PDP) |
| SEO meta description | "Available in Pink, Blue & Green. Free shipping." |

---

## ISSUE T-01 — Fabricated $70.00 Compare-At Price (Adult)

**Severity:** CRITICAL  
**Policy category:** MO  

**Exact quote:**
- Shopify variant `compareAtPrice: "$70.00"` vs `price: "$49.00"` — live strikethrough on PDP implying ~30% discount.

**Location:** Shopify Admin → Product 8277145354380 → Variants → `main-product` price block

**Why it's flagged:** A compareAtPrice creates a permanent "was / now" display. The implied saving is only legitimate if the product was genuinely offered at $70.00 for a meaningful period. No evidence of prior pricing history exists. GMC's Misleading Offers policy prohibits fictitious reference prices. FTC Price Guide §233.1 requires the "former price" was the prevailing price for a substantial period.

**Option A:** Set `compareAtPrice` to `null` on all variants. No strikethrough displayed.

**Option B:** If the product was genuinely sold at $70.00, provide dated sales records (≥28 days recommended) and set compareAtPrice only during a documented, time-limited promotional window.

---

## ISSUE T-02 — 122 Identical Fabricated AliExpress Reviews (Adult)

**Severity:** CRITICAL  
**Policy category:** UBP  

**Exact quote (representative sample):**
- Reviewer: `d***d` · Rating: 5 · Content: `"מעולה"` (Hebrew: "excellent") · `source: "AliExpress"` · `verified: false` · `published: 0` · `statusBeforeTrash: "disapproved"`
- All 122 records are **identical** — same reviewer handle, same single Hebrew word, same AliExpress source.
- Metafields: `review_count: 122`, `review_avg: 5.0`
- The Air Reviews global embed injects `aggregateRating` JSON-LD (`ratingValue: 5.0`, `reviewCount: 122`) on every page load regardless of whether the app block is enabled.

**Location:** `air_reviews_product` metafields · JSON-LD `aggregateRating` structured data (global theme embed)

**Why it's flagged:** 122 identical records is not a population of consumer opinions — it is fabricated social proof. FTC 16 CFR Part 255 prohibits testimonials that do not reflect honest opinion of an actual consumer. The JSON-LD aggregateRating is read by Google's Shopping crawler and constitutes a false signal even though the visible app block is disabled.

**Option A:** Delete all 122 imported review records. Set `review_count` and `review_avg` to null/0. Do not display star ratings until genuine post-purchase reviews are collected.

**Option B:** Purge all AliExpress-sourced records. Use Air Reviews' post-purchase email flow to collect verified Shopify purchase reviews.

---

## ISSUE T-03 — Hardcoded Fake Review Cards Including Wrong Brand Name and Undisclosed Professional Endorsement (Adult)

**Severity:** CRITICAL  
**Policy category:** UBP  

**Exact quotes (multicolumn section in `templates/product.electric-toothpaste.json`):**
- Emma Howard: *"LumoBrush actually works"* — review names a different product brand entirely
- Mark Williams: *"Dentist even said my teeth look better"* — third-party professional endorsement (dentist) presented as an organic customer review, not disclosed as a professional referral
- Additional cards: Aurelia Kyra, Monica Balacandra, Amanda Collins, Ivah O'Connell — unnamed source, no purchase verification

**Why it's flagged:**  
1. "LumoBrush actually works" names a competitor brand in a testimonial on the Fabunita PDP — either recycled copy or fabricated.  
2. A dentist recommendation presented as a casual customer review is an undisclosed professional endorsement. FTC 16 CFR Part 255.3 requires material connections to be clearly and conspicuously disclosed.  
3. All cards are static HTML with no date, no verified purchase badge, no real review platform reference.

**Option A:** Delete the `multicolumn` section from `templates/product.electric-toothpaste.json`. Replace with a genuine review widget.

**Option B:** Reframe as a "Key benefits" highlight section — remove all names, quotation marks, dentist reference, and the "LumoBrush" mention.

---

## ISSUE T-04 — "Eliminate 99.99% of Bacteria Inside the Oral Cavity" (Adult)

**Severity:** HIGH  
**Policy category:** MO + OI  

**Exact quote:**
- `"eliminate 99.99% of bacteria inside the oral cavity"` — `image-with-text` section (`image_with_text_gzHGKD`)
- `"99.9% of every tooth surface"` — product `descriptionHtml`

**Why it's flagged:** A specific quantitative bacteria-elimination percentage is a health efficacy claim requiring clinical substantiation. No study or certification is cited. "99.99%" implies laboratory-grade antimicrobial performance a mechanical brush cannot produce without an antimicrobial coating or UV-C component.

**Option A:** Replace → `"Reaches deep between teeth and along the gumline to help remove plaque and food buildup"` / `"360° brush head designed to clean all tooth surfaces"`

**Option B:** Cite a third-party lab test explicitly if one exists: `"Eliminates 99.99% of plaque-causing bacteria — third-party lab tested [Lab Name, Year]"`

---

## ISSUE T-05 — "5x Better Than Manual Brushing" and "Full-Mouth Clean in 30 Seconds" (Adult)

**Severity:** HIGH  
**Policy category:** MO + OI  

**Exact quotes:**
- `"5x better than manual brushing"` — product `descriptionHtml` and SEO meta description
- `"Achieve a full-mouth clean in just 30 seconds"` — product `descriptionHtml`
- `"cleans 5× better than manual brushing with 360° coverage in 30 seconds"` — `global.description_tag` metafield

**Why it's flagged:**  
1. "5× better" is a relative comparative claim with no cited baseline or methodology.  
2. "Full-mouth clean in 30 seconds" directly contradicts the American Dental Association's recommendation of 2 minutes brushing twice daily.

**Option A:** Replace `"5x better"` → `"Sonic vibrations dislodge more plaque than a standard manual brush"` / Replace `"30 seconds"` → `"Efficient 360° brush head — dentists still recommend brushing for 2 minutes, twice daily"` / SEO meta → `"Fabunita sonic electric toothbrush with 360° brush head. Available in White, Blue, Pink & Green."`

**Option B:** Keep "5× more plaque removed" only with a cited peer-reviewed study. Remove the 30-second full-mouth claim regardless.

---

## ISSUE T-06 — Active FOMO "Peoples Are Checking Out Right Now" Section While Inventory Is Zero or Negative (Adult)

**Severity:** HIGH  
**Policy category:** UBP + UV  

**Exact quote:**
- Section type `random-number` in `templates/product.electric-toothpaste.json` — **NOT marked disabled**. Displays a randomised number with copy pattern: `"Limited stock [X] Peoples are checking out right now"`

**Location:** `sections/random-number`, section key `ebd38537` — `"disabled"` key absent (section is active)

**Why it's flagged:**  
1. The random-number section generates a fictitious live-viewer count — no real purchase data underlies the number.  
2. All 4 variants have zero or negative inventory. Showing "Limited stock X Peoples are checking out right now" when the product cannot be fulfilled is compound deception.  
3. This is the only product in the store where this section is active (brush template has it disabled).

**Option A:** Add `"disabled": true` to the `ebd38537` section object in `templates/product.electric-toothpaste.json`.

**Option B:** Delete the `ebd38537` section entry and remove from the `order` array entirely.

---

## ISSUE T-07 — "Buy 1, Get the Second at 50% Off" Bundle Claim Not Reflected in Shopify Variant Data (Adult)

**Severity:** HIGH  
**Policy category:** MO  

**Exact quote:**
- `"Buy 1, get the second at 50% off"` — `collapsible-content` FAQ section

**Why it's flagged:** The product has 4 single-unit colour variants at $49.00 each. No bundle variant exists in Shopify Admin. Advertising a 50% bundle saving that cannot be completed at checkout is a Misleading Offer.

**Option A:** Delete the FAQ answer referencing "Buy 1, get the second at 50% off" until a functioning bundle discount is configured.

**Option B:** Create a 2-pack bundle variant or Shopify automatic discount, then update the FAQ copy to link to the specific mechanism.

---

## ISSUE T-08 — All 4 Variants Out of Stock / Negative Inventory (Adult)

**Severity:** HIGH  
**Policy category:** UV  

**Exact data:** White: −2 · Blue: 0 · Pink: −1 · Green: −1. Shopify "continue selling when out of stock" is enabled.

**Option A:** Exclude from Shopping destinations in Google channel settings until inventory is replenished.

**Option B:** Add a prominent back-order notice and set the Shopping feed `availability` attribute to `"backorder"` with an `availability_date`.

---

## ISSUE T-09 — "Food Grade Silicone Brush Head Not Allergic Safer to Use" — Concatenation Error and Unqualified Safety Claim (Adult)

**Severity:** MEDIUM  
**Policy category:** OI  

**Exact quote:**
- `"Food grade silicone brush headnot allergic safer to use"` — `image-with-text` section (key `image_with_text_UdKABF`)

**Why it's flagged:**  
1. "brush headnot allergic" is a word concatenation error (missing space).  
2. "Not allergic" is an absolute hypoallergenicity claim — silicone can cause reactions in individuals with silicone sensitivity.  
3. "Safer to use" is a comparative claim with no defined comparator.

**Option A:** Replace → `"Brush head made from food-grade silicone — latex-free and BPA-free"`

**Option B:** `"Food-grade silicone brush head — free from BPA, phthalates, and latex. Individuals with known silicone sensitivities should consult a healthcare professional."`

---

## ISSUE T-10 — SEO Meta Description Contains Unsubstantiated Performance Claims (Adult)

**Severity:** MEDIUM  
**Policy category:** MO + OI  

**Exact quote:**
- `"cleans 5× better than manual brushing with 360° coverage in 30 seconds. Available in White, Blue, Pink & Green. Free shipping."` — `global.description_tag` metafield

**Why it's flagged:** The SEO meta description auto-populates the Shopping feed's product description. All three performance claims (5×, 360°, 30 seconds) are unsubstantiated (see T-05). "Free shipping" is stated without conditions.

**Option A:** `"Fabunita sonic electric toothbrush with 360° brush head and multiple speed modes. Available in White, Blue, Pink & Green."`

**Option B:** `"Fabunita sonic electric toothbrush — 360° brush head removes more plaque than a standard manual brush. Available in White, Blue, Pink & Green. Free shipping on orders over [threshold]."`

---

## ISSUE K-01 — Fabricated $65.00 Compare-At Price (Kids)

**Severity:** CRITICAL  
**Policy category:** MO  

**Exact quote:**
- Shopify variant `compareAtPrice: "$65.00"` vs `price: "$40.00"` — live strikethrough implying ~38% discount.

**Why it's flagged:** Identical mechanism to T-01. No evidence the kids toothbrush was ever offered at $65.00.

**Option A:** Set `compareAtPrice` to `null` on all kids toothbrush variants.

**Option B:** Same condition as T-01 Option B — requires documented prior sales history at $65.00.

---

## ISSUE K-02 — All 9 Variants at Zero Inventory, Product Shown as Available (Kids)

**Severity:** HIGH  
**Policy category:** UV  

**Exact data:** All 9 variants (Pink/Blue/Green S/M/L) at exactly 0 units.

**Option A:** Exclude the kids toothbrush from Shopping destinations until inventory is replenished.

**Option B:** Add `"availability": "backorder"` to the Shopping feed with an expected ship date.

---

## ISSUE K-03 — "Cleans Every Tooth in 30 Seconds" and "Helps Prevent Cavities Before They Start" (Kids)

**Severity:** HIGH  
**Policy category:** MO + OI  

**Exact quotes:**
- `"Cleans every tooth in 30 seconds"` — product `descriptionHtml`
- `"Helps prevent cavities before they start"` — product `descriptionHtml`

**Why it's flagged:**  
1. "30 seconds" makes the same ADA-contradicting claim as T-05. ADA recommends 2 minutes twice daily.  
2. "Helps prevent cavities" is a health prevention claim on a children's product. Cavity prevention depends on diet, fluoride, genetics, and technique — not the toothbrush model alone.  
3. Children's products with health claims face heightened FTC and EU regulatory scrutiny.

**Option A:** Replace → `"Designed to reach every surface — dentists recommend 2 minutes of brushing twice daily"` / `"Encourages good brushing habits that support healthy teeth — always pair with fluoride toothpaste and regular dental check-ups"`

**Option B:** Remove the cavity prevention claim. Replace with: `"Gentle on baby teeth and gums — soft silicone bristles designed for ages [X]–[X]"`

---

## ISSUE SUMMARY TABLE

### Adult Electric Toothbrush

| ID | Issue | Severity | Policy | Location |
|----|-------|----------|--------|----------|
| T-01 | Fabricated $70.00 compare-at price on all variants | CRITICAL | MO | Shopify variant data / main-product price block |
| T-02 | 122 identical AliExpress reviews (same reviewer, same Hebrew word, all unverified) | CRITICAL | UBP | Air Reviews metafields / JSON-LD aggregateRating |
| T-03 | Hardcoded fake review cards — "LumoBrush" wrong brand + undisclosed dentist endorsement | CRITICAL | UBP | multicolumn section |
| T-04 | "Eliminate 99.99% of bacteria" — unsubstantiated health percentage | HIGH | MO + OI | image-with-text / descriptionHtml |
| T-05 | "5x better than manual brushing" + "full-mouth clean in 30 seconds" (contradicts ADA) | HIGH | MO + OI | descriptionHtml / global.description_tag |
| T-06 | Active FOMO random-number section while all inventory is zero/negative | HIGH | UBP + UV | random-number section (not disabled) |
| T-07 | "Buy 1, get the second at 50% off" with no bundle variant in Shopify | HIGH | MO | collapsible-content FAQ |
| T-08 | All 4 variants at zero or negative inventory, product appears purchasable | HIGH | UV | Shopify variant inventory |
| T-09 | "brush headnot allergic safer to use" — garbled copy + unqualified hypoallergenicity | MEDIUM | OI | image-with-text section |
| T-10 | SEO meta description carries all unsubstantiated performance claims + unqualified "Free shipping" | MEDIUM | MO + OI | global.description_tag metafield |

### Kids Electric Toothbrush

| ID | Issue | Severity | Policy | Location |
|----|-------|----------|--------|----------|
| K-01 | Fabricated $65.00 compare-at price on all variants | CRITICAL | MO | Shopify variant data / main-product price block |
| K-02 | All 9 variants at exactly 0 inventory, product shown as available | HIGH | UV | Shopify variant inventory |
| K-03 | "Cleans every tooth in 30 seconds" (contradicts ADA) + "Helps prevent cavities" (children's health claim) | HIGH | MO + OI | descriptionHtml |

---

## RECOMMENDED PRIORITISATION

**Fix immediately (account-suspension risk):**
1. T-01 / K-01 — Remove both compare-at prices
2. T-02 — Purge all 122 AliExpress reviews and zero out Air Reviews metafields
3. T-03 — Remove the multicolumn fake review section
4. T-06 — Add `"disabled": true` to the `ebd38537` random-number section

**Fix before next Shopping feed crawl:**
5. T-08 / K-02 — Suppress from Shopping feed or add back-order disclosure
6. T-04 — Remove or substantiate the 99.99% bacteria claim
7. T-05 / K-03 — Remove ADA-contradicting 30-second brushing claim from all copy
8. T-07 — Remove the "buy 1 get second at 50% off" FAQ claim until implemented

**Fix at next copy review cycle:**
9. T-09 — Correct the concatenation error and qualify the hypoallergenicity claim
10. T-10 — Rewrite SEO meta description
