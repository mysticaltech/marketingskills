---
name: programmatic-seo
description: "Generates page templates, defines URL structures, creates data-driven content at scale, and implements internal linking architecture for programmatic SEO. Use when the user mentions 'programmatic SEO,' 'template pages,' 'pages at scale,' 'directory pages,' 'location pages,' '[keyword] + [city] pages,' 'comparison pages,' 'integration pages,' or 'building many pages for SEO.' For auditing existing SEO issues, see seo-audit."
---

# Programmatic SEO

Build SEO-optimized pages at scale using templates and data. Create pages that rank, provide genuine value, and avoid thin content penalties.

## Workflow

Follow these steps for every programmatic SEO engagement:

1. **Assess opportunity** — Validate search patterns, volume, and competition
2. **Choose playbook** — Match business assets to one of the 12 playbooks
3. **Identify data sources** — Secure proprietary or defensible data
4. **Design template** — Build page structure with unique value per page
5. **Build internal linking** — Connect pages via hub-and-spoke architecture
6. **Launch and monitor** — Prioritize indexation, track performance

## Initial Assessment

**Check for product marketing context first:**
If `.claude/product-marketing-context.md` exists, read it before asking questions. Use that context and only ask for information not already covered.

Before designing a strategy, gather:

1. **Business Context** — Product/service, target audience, conversion goal
2. **Opportunity** — Search patterns, potential page count, volume distribution
3. **Competition** — Who ranks now, what their pages look like, can you realistically compete

## Core Principles

- **Unique value per page**: Every page must provide value specific to that page — not just swapped variables
- **Proprietary data wins**: Data defensibility hierarchy: Proprietary > Product-derived > User-generated > Licensed > Public
- **Subfolder URLs always**: Use `yoursite.com/templates/resume/` not `templates.yoursite.com/resume/`
- **Quality over quantity**: 100 great pages beat 10,000 thin ones

## The 12 Playbooks

| Playbook | Pattern | Example |
|----------|---------|---------|
| Templates | "[Type] template" | "resume template" |
| Curation | "best [category]" | "best website builders" |
| Conversions | "[X] to [Y]" | "$10 USD to GBP" |
| Comparisons | "[X] vs [Y]" | "webflow vs wordpress" |
| Examples | "[type] examples" | "landing page examples" |
| Locations | "[service] in [location]" | "dentists in austin" |
| Personas | "[product] for [audience]" | "crm for real estate" |
| Integrations | "[A] [B] integration" | "slack asana integration" |
| Glossary | "what is [term]" | "what is pSEO" |
| Translations | Content in multiple languages | Localized content |
| Directory | "[category] tools" | "ai copywriting tools" |
| Profiles | "[entity name]" | "stripe ceo" |

For detailed playbook implementation, see [references/playbooks.md](references/playbooks.md).

## Choosing Your Playbook

| If you have... | Consider... |
|----------------|-------------|
| Proprietary data | Directories, Profiles |
| Product with integrations | Integrations |
| Design/creative product | Templates, Examples |
| Multi-segment audience | Personas |
| Local presence | Locations |
| Tool or utility product | Conversions |
| Content/expertise | Glossary, Curation |
| Competitor landscape | Comparisons |

Layer multiple playbooks when relevant (e.g., "Best coworking spaces in San Diego" = Curation + Locations).

## Implementation Framework

### 1. URL Structure

Define a consistent pattern per playbook:

```
yoursite.com/{playbook}/{variable}/
yoursite.com/templates/{template-type}/
yoursite.com/integrations/{partner-name}/
yoursite.com/{service}/in/{city}/
```

### 2. Title and Meta Templates

```
{Variable} {Playbook-Type} | YourBrand

Examples:
  Resume Template - Free Download | YourBrand
  Slack + Asana Integration Guide | YourBrand
  Best Coworking Spaces in Austin (2025) | YourBrand
```

### 3. Page Template Structure

```markdown
# {Primary Keyword} — {Value Proposition}

[Unique intro: 2-3 sentences specific to THIS page's variable, not generic copy]

## Key Data / Overview
[Data-driven section populated from your dataset — stats, features, comparisons]

## {Contextual Section Based on Playbook}
[Conditional content that varies by page — e.g., local info for location pages,
 feature details for integration pages, usage examples for template pages]

## How to {Action Relevant to Intent}
[Step-by-step guidance specific to this page's topic]

## Related {Playbook Items}
[Internal links to 5-8 related pages in the same playbook]

## {CTA Matching Search Intent}
[Conversion element appropriate to where the user is in their journey]
```

### 4. Data Requirements

For each page, identify:
- What data populates each section (first-party, licensed, public)
- How the data stays updated
- What makes each page's data unique

### 5. Internal Linking Architecture

**Hub and spoke model:**
- **Hub**: Main category page (e.g., `/templates/`)
- **Spokes**: Individual programmatic pages (e.g., `/templates/resume/`)
- **Cross-links**: Related spokes link to each other

Ensure every page is reachable from main navigation, included in XML sitemap, and has breadcrumbs with structured data.

### 6. Indexation Strategy

- Prioritize high-volume patterns for initial indexation
- Noindex very thin or low-demand variations
- Use separate sitemaps per page type
- Manage crawl budget — submit pages in batches

## Quality Checklist

Before launch, verify:

- [ ] Each page provides unique value beyond variable swapping
- [ ] Title and meta description are unique per page
- [ ] Heading structure is correct (single H1, logical H2/H3)
- [ ] Schema markup is implemented
- [ ] All pages connected to site architecture (no orphans)
- [ ] Related pages are cross-linked
- [ ] Pages are in XML sitemap and crawlable
- [ ] Page speed is acceptable at scale

After launch, track: indexation rate, rankings, traffic, engagement, conversions.

## Output Format

When delivering programmatic SEO work, provide:

### Strategy Document
- Opportunity analysis with estimated search volume
- Selected playbook(s) with rationale
- Data source plan

### Page Template (example output)

```yaml
url_pattern: "yoursite.com/integrations/{partner-slug}/"
title_template: "{Partner Name} Integration - Connect {Partner} with YourProduct | YourBrand"
meta_template: "Learn how to integrate {Partner Name} with YourProduct. {Unique benefit}. Set up in minutes."

sections:
  - hero: "H1 with primary keyword + value prop"
  - overview: "What the integration does (unique per partner)"
  - features: "3-5 key capabilities (pulled from integration data)"
  - setup_guide: "Step-by-step with screenshots"
  - use_cases: "2-3 scenarios specific to this partner"
  - related: "Links to 5-8 related integration pages"
  - cta: "Start free trial / Connect now"

schema: "SoftwareApplication + HowTo"
```

### Internal Linking Map
- Hub page structure
- Cross-linking rules between spokes
- Breadcrumb hierarchy

## Related Skills

- **seo-audit**: For auditing programmatic pages after launch
- **schema-markup**: For adding structured data
- **competitor-alternatives**: For comparison page frameworks
