# On-Page SEO Checklist

Detailed checklist for the on-page SEO portion of an audit. Use alongside the main [seo-audit skill](../SKILL.md).

---

## Title Tags

**Check for:**
- Unique title for every page (no duplicates site-wide)
- Primary keyword placed near the beginning
- Length 50-60 characters (fits in SERP without truncation)
- Compelling and click-worthy (not just keyword stuffed)
- Brand name at the end, separated by ` | ` or ` - `

**Common issues:**
- Duplicate titles across multiple pages
- Truncated titles (over 60 characters, key info cut off)
- Too short (under 30 characters, wasted SERP real estate)
- Keyword stuffing (same keyword repeated)
- Missing title tag entirely
- Auto-generated titles from CMS (e.g., "Page 1 - My Site")

---

## Meta Descriptions

**Check for:**
- Unique description for every important page
- Length 150-160 characters
- Includes primary keyword naturally
- Clear value proposition (why click this result?)
- Call to action where appropriate

**Common issues:**
- Duplicate descriptions across pages
- Auto-generated or CMS-default descriptions
- Too long (truncated, losing the CTA)
- Too short (under 70 characters, thin appearance in SERP)
- No compelling reason to click vs. competitors
- Missing entirely (Google will auto-generate, often poorly)

---

## Heading Structure

**Check for:**
- Exactly one H1 per page
- H1 contains or closely relates to primary keyword
- Logical hierarchy: H1 → H2 → H3 (no skipped levels)
- Headings accurately describe the content beneath them
- Headings used for structure, not visual styling

**Common issues:**
- Multiple H1 tags on a single page
- Skipped heading levels (H1 directly to H3)
- Headings used purely for font size/styling (no semantic meaning)
- No H1 tag on the page at all
- H1 is the site logo or navigation element instead of page title

---

## Content Optimization

### Primary Page Content
- Primary keyword appears in the first 100 words
- Related and secondary keywords used naturally throughout
- Sufficient depth and length for the topic (compare to ranking competitors)
- Content directly answers the search intent behind target keywords
- Provides more value than top-ranking competitors

### Thin Content Issues
- Pages with very little unique content (under 200 words with no other value)
- Tag and category pages that just list links with no added context
- Doorway pages created only for search engines
- Duplicate or near-duplicate content across multiple URLs
- Boilerplate-heavy pages where template content exceeds unique content

---

## Image Optimization

**Check for:**
- Descriptive, keyword-relevant file names (not `IMG_1234.jpg`)
- Alt text on all meaningful images (skip decorative images or use `alt=""`)
- Alt text describes the image content accurately
- Images compressed to reasonable file sizes
- Modern formats used where supported (WebP, AVIF)
- Lazy loading implemented for below-the-fold images
- Responsive images with `srcset` for different screen sizes
- Width and height attributes set (prevents CLS)

---

## Internal Linking

**Check for:**
- Important pages receive multiple internal links from relevant pages
- Descriptive anchor text (not "click here" or "read more")
- Logical link relationships (related content links to each other)
- No broken internal links (404s)
- Reasonable number of links per page (not hundreds)

**Common issues:**
- Orphan pages with zero internal links pointing to them
- Over-optimized anchor text (exact-match keyword on every link)
- Important revenue/conversion pages buried deep with few links
- Excessive footer or sidebar links diluting link value
- Navigation links using JavaScript that crawlers cannot follow

---

## Keyword Targeting

### Per Page
- Each page has a clear primary keyword target
- Title tag, H1, and URL are aligned around that keyword
- Content satisfies the search intent for that keyword
- Page does not compete with other pages on the same site for the same keyword (cannibalization)

### Site-Wide
- Keyword mapping exists (or can be inferred) — each keyword assigned to one page
- No major gaps in keyword coverage for important topics
- No keyword cannibalization (multiple pages targeting the same term)
- Content organized into logical topical clusters with pillar and supporting pages

---

## Content Quality Assessment

### E-E-A-T Signals

**Experience**
- First-hand experience demonstrated in the content
- Original insights, data, screenshots, or results
- Real examples and case studies (not generic)

**Expertise**
- Author credentials visible (bio, links to profile)
- Accurate, detailed, and technically correct information
- Claims backed by sources or data

**Authoritativeness**
- Site or author recognized in the space
- Content cited or referenced by other sites
- Industry credentials, awards, or affiliations displayed

**Trustworthiness**
- Information is accurate and up to date
- Business is transparent (about page, contact info)
- Privacy policy and terms of service present
- Site is secure (HTTPS)
- Reviews or testimonials where appropriate

### Content Depth
- Comprehensive coverage of the topic (no obvious gaps)
- Answers likely follow-up questions a reader would have
- More thorough or current than top-ranking competitors
- Content is updated and not stale (check dates, references)

---

## Common Issues by Site Type

### SaaS / Product Sites
- Product and feature pages lack content depth (just screenshots and bullet points)
- Blog content not connected to product pages via internal links
- Missing comparison pages (vs. competitors) and alternative pages
- Feature pages too thin to rank independently
- No glossary or educational content for top-of-funnel keywords

### E-commerce
- Thin category pages with only product grids and no descriptive content
- Duplicate product descriptions copied from manufacturers
- Missing product schema markup (price, availability, reviews)
- Faceted navigation creating thousands of duplicate or near-duplicate URLs
- Out-of-stock product pages returning 404 instead of handling gracefully

### Content / Blog Sites
- Outdated content not refreshed (old dates, dead links, stale stats)
- Keyword cannibalization across similar articles
- No topical clustering strategy (articles are isolated)
- Poor internal linking between related posts
- Missing or thin author pages (hurts E-E-A-T)

### Local Business
- Inconsistent NAP (Name, Address, Phone) across the web
- Missing LocalBusiness schema markup
- Google Business Profile not optimized or not linked from site
- No location-specific landing pages for service areas
- No local content (community involvement, local case studies)
