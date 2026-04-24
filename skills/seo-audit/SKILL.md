---
name: seo-audit
description: "Analyzes meta tags, checks page structure, identifies crawl issues, reviews internal linking, and evaluates on-page optimization to diagnose SEO problems and recommend fixes. Use when the user says 'SEO audit,' 'technical SEO,' 'why am I not ranking,' 'SEO issues,' 'on-page SEO,' 'meta tags review,' or 'SEO health check.' For building pages at scale to target keywords, see programmatic-seo. For adding structured data, see schema-markup."
---

# SEO Audit

Identify SEO issues across crawlability, indexation, technical foundations, and on-page optimization. Produce a prioritized report with concrete fixes.

## Initial Assessment

**Check for product marketing context first:**
If `.claude/product-marketing-context.md` exists, read it before asking questions. Use that context and only ask for information not already covered or specific to this task.

Before auditing, understand:

1. **Site Context**
   - What type of site? (SaaS, e-commerce, blog, local business)
   - Primary business goal for SEO?
   - Priority keywords or topics?

2. **Current State**
   - Known issues or concerns?
   - Current organic traffic level?
   - Recent changes or migrations?

3. **Scope**
   - Full site audit or specific pages?
   - Technical + on-page, or one focus area?
   - Access to Search Console / analytics?

---

## Audit Workflow

Follow these steps in order:

1. **Gather site context** — Ask the questions above (skip any already answered in product marketing context)
2. **Check crawlability** — Verify robots.txt, XML sitemap, and site architecture
3. **Verify indexation** — Check index status, canonicalization, and redirect health
4. **Audit technical SEO** — Core Web Vitals, mobile-friendliness, HTTPS, URL structure
5. **Audit on-page SEO** — Title tags, meta descriptions, headings, images, internal links
6. **Assess content quality** — E-E-A-T signals, content depth, keyword targeting
7. **Produce prioritized report** — Executive summary, findings by category, action plan

---

## Audit Framework — Priority Order

1. **Crawlability & Indexation** — Can Google find and index it?
2. **Technical Foundations** — Is the site fast and functional?
3. **On-Page Optimization** — Is content optimized?
4. **Content Quality** — Does it deserve to rank?
5. **Authority & Links** — Does it have credibility?

---

## Quick Diagnostic Commands

Run these first to surface obvious issues:

**Check robots.txt:**
```bash
curl -s https://example.com/robots.txt
```

**Check page title and meta description:**
```bash
curl -s https://example.com | grep -iE '<title>|<meta name="description"'
```

**Check sitemap.xml exists and is valid:**
```bash
curl -s -o /dev/null -w "%{http_code}" https://example.com/sitemap.xml
```

**Check HTTPS redirect:**
```bash
curl -sI http://example.com | grep -i location
```

**Check canonical tag:**
```bash
curl -s https://example.com | grep -i 'rel="canonical"'
```

Replace `example.com` with the target domain in each command.

---

## Technical SEO Audit

For the full technical SEO checklist covering crawlability, indexation, site speed, Core Web Vitals, mobile-friendliness, security, and URL structure, see [references/technical-seo-checklist.md](references/technical-seo-checklist.md).

Key areas to check:
- **Crawlability**: Robots.txt blocks, sitemap health, site architecture depth, orphan pages
- **Indexation**: Index coverage gaps, canonical issues, redirect chains, soft 404s
- **Performance**: LCP < 2.5s, INP < 200ms, CLS < 0.1
- **Mobile**: Responsive design, tap targets, viewport config
- **Security**: HTTPS everywhere, valid SSL, no mixed content

---

## On-Page SEO Audit

For the full on-page checklist covering title tags, meta descriptions, heading structure, content optimization, images, internal linking, keyword targeting, E-E-A-T, and site-type-specific issues, see [references/on-page-checklist.md](references/on-page-checklist.md).

Key areas to check:
- **Title tags**: Unique per page, primary keyword near start, 50-60 characters
- **Meta descriptions**: Unique, 150-160 characters, includes keyword and CTA
- **Headings**: Single H1 with keyword, logical H2/H3 hierarchy
- **Content**: Keyword in first 100 words, sufficient depth, answers search intent
- **Images**: Alt text on all images, compressed, modern formats (WebP), lazy loaded
- **Internal links**: Important pages well-linked, descriptive anchor text, no broken links

---

## Output Format

### Audit Report Structure

**Executive Summary**
- Overall health assessment
- Top 3-5 priority issues
- Quick wins identified

**Technical SEO Findings**
For each issue:
- **Issue**: What's wrong
- **Impact**: SEO impact (High/Medium/Low)
- **Evidence**: How you found it
- **Fix**: Specific recommendation
- **Priority**: 1-5 or High/Medium/Low

**On-Page SEO Findings**
Same format as above

**Content Findings**
Same format as above

**Prioritized Action Plan**
1. Critical fixes (blocking indexation/ranking)
2. High-impact improvements
3. Quick wins (easy, immediate benefit)
4. Long-term recommendations

---

## References

- [Technical SEO Checklist](references/technical-seo-checklist.md): Full crawlability, indexation, speed, mobile, security, and URL checks
- [On-Page SEO Checklist](references/on-page-checklist.md): Full title, meta, heading, content, image, linking, and keyword checks
- [AI Writing Detection](references/ai-writing-detection.md): Common AI writing patterns to avoid (em dashes, overused phrases, filler words)
- [AEO & GEO Patterns](references/aeo-geo-patterns.md): Content patterns optimized for answer engines and AI citation

---

## Related Skills

- **programmatic-seo**: For building SEO pages at scale
- **schema-markup**: For implementing structured data
- **page-cro**: For optimizing pages for conversion (not just ranking)
- **analytics-tracking**: For measuring SEO performance
