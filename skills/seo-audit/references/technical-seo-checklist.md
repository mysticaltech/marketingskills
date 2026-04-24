# Technical SEO Checklist

Detailed checklist for the technical SEO portion of an audit. Use alongside the main [seo-audit skill](../SKILL.md).

---

## Crawlability

### Robots.txt
- Check for unintentional blocks on important pages
- Verify important pages and directories are allowed
- Confirm sitemap reference is present
- Look for overly broad `Disallow` rules

### XML Sitemap
- Exists and is accessible (200 status)
- Submitted to Google Search Console
- Contains only canonical, indexable URLs (no noindex, no redirects)
- Updated regularly (check `<lastmod>` dates)
- Proper XML formatting and no errors
- Large sites: sitemap index with sub-sitemaps under 50K URLs each

### Site Architecture
- Important pages reachable within 3 clicks of homepage
- Logical hierarchy reflecting content relationships
- Internal linking structure supports crawl paths
- No orphan pages (pages with zero internal links pointing to them)
- Breadcrumb navigation present and accurate

### Crawl Budget (Large Sites 10K+ Pages)
- Parameterized URLs under control (use robots.txt or canonical tags)
- Faceted navigation handled with noindex, canonical, or robots
- Infinite scroll pages have pagination fallback with `<a href>` links
- Session IDs not appended to URLs
- No large blocks of low-value pages consuming crawl budget

---

## Indexation

### Index Status
- Run `site:domain.com` in Google to estimate indexed pages
- Check Search Console → Pages report for coverage
- Compare indexed count vs. expected number of pages
- Investigate large gaps between indexed and expected

### Indexation Issues
- No `noindex` tags on pages that should be indexed
- Canonical tags not pointing important pages away to other URLs
- No redirect chains (more than one hop) or redirect loops
- No soft 404s (pages returning 200 but showing error content)
- Duplicate content pages have proper canonical tags

### Canonicalization
- All pages have a `<link rel="canonical">` tag
- Unique pages use self-referencing canonicals
- HTTP pages canonical to their HTTPS version
- www and non-www resolve consistently (one redirects to the other)
- Trailing slash usage is consistent site-wide
- Pagination pages use correct canonical strategy (self-referencing, not all pointing to page 1)

---

## Site Speed & Core Web Vitals

### Core Web Vitals Thresholds
- **LCP** (Largest Contentful Paint): < 2.5s (good), 2.5-4.0s (needs improvement), > 4.0s (poor)
- **INP** (Interaction to Next Paint): < 200ms (good), 200-500ms (needs improvement), > 500ms (poor)
- **CLS** (Cumulative Layout Shift): < 0.1 (good), 0.1-0.25 (needs improvement), > 0.25 (poor)

### Speed Factors to Check
- Server response time (TTFB < 800ms)
- Image optimization (compressed, correctly sized, modern formats)
- JavaScript execution time and bundle size
- CSS delivery (critical CSS inlined, non-critical deferred)
- Browser caching headers (`Cache-Control`, `ETag`)
- CDN usage for static assets
- Font loading strategy (`font-display: swap` or optional)
- Third-party script impact (tag managers, analytics, ads)

### Where to Check
- Google PageSpeed Insights (field + lab data)
- Search Console → Core Web Vitals report (field data by URL group)
- WebPageTest (detailed waterfall analysis)
- Chrome DevTools → Performance and Lighthouse tabs

---

## Mobile-Friendliness

- Responsive design (single URL, not separate `m.` subdomain)
- Tap targets at least 48x48 CSS pixels with adequate spacing
- Viewport meta tag configured: `<meta name="viewport" content="width=device-width, initial-scale=1">`
- No horizontal scrolling at any breakpoint
- Same content available on mobile as desktop (Google uses mobile-first indexing)
- Text readable without zooming (16px+ base font size)
- Forms usable on mobile (appropriate input types, no tiny fields)

---

## Security & HTTPS

- HTTPS served across entire site (all pages, assets, resources)
- SSL/TLS certificate is valid and not expired
- No mixed content warnings (HTTP resources loaded on HTTPS pages)
- HTTP requests 301 redirect to HTTPS equivalents
- HSTS header present (`Strict-Transport-Security`) for additional security
- Certificate covers all subdomains in use (or wildcard)

---

## URL Structure

- URLs are readable and descriptive (humans can understand the page topic from the URL)
- Keywords included in URLs where natural (not forced)
- Consistent URL structure across the site
- No unnecessary query parameters on canonical pages
- Lowercase letters and hyphens as separators (no underscores, spaces, or mixed case)
- Reasonable URL length (under ~100 characters for the path)
- No URL fragments (`#`) used for unique content (not crawlable)
