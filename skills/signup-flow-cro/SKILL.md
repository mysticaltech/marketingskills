---
name: signup-flow-cro
description: "Analyzes signup funnels, recommends field reduction, suggests social login options, identifies dropoff points, and optimizes registration flows to increase completion rates. Use when the user wants to optimize signup, registration, account creation, or trial activation flows. Also use when the user mentions 'signup conversions,' 'registration friction,' 'signup form optimization,' 'free trial signup,' 'reduce signup dropoff,' or 'account creation flow.' For post-signup onboarding, see onboarding-cro. For lead capture forms (not account creation), see form-cro."
---

# Signup Flow CRO

Optimize signup and registration flows by reducing friction, increasing completion rates, and setting users up for successful activation.

## Workflow

Follow these steps for every signup flow optimization:

1. **Check product context** — Read `.claude/product-marketing-context.md` if it exists. Use that context and only ask for information not already covered.
2. **Identify flow type** — Free trial, freemium, paid, waitlist/early access, B2B vs B2C.
3. **Map current steps and fields** — Document every screen, field, and required action in the current flow.
4. **Identify dropoff points** — Determine where users abandon, which fields cause errors, and where time-to-complete spikes.
5. **Recommend changes** — Prioritize by impact: field removal first, then social auth, then copy/trust, then layout.
6. **Draft optimized copy** — Write specific labels, placeholders, CTAs, error messages, and microcopy.
7. **Define measurement plan** — Specify metrics, events to track, and success criteria for each change.

## Initial Assessment

Before providing recommendations, gather:

1. **Flow Type** — Free trial, freemium, paid, waitlist/early access, B2B vs B2C
2. **Current State** — Number of steps/screens, required fields, current completion rate, known dropoff points
3. **Business Constraints** — Data genuinely needed at signup, compliance requirements, immediate post-signup experience

## Core Principles

- **Minimize required fields** — Every field reduces conversion. For each one, ask: do we need this before they can use the product? Can we collect it later via progressive profiling? Can we infer it?
- **Show value before commitment** — Let users experience the product before requiring signup when possible. Reverse the order: value first, signup second.
- **Reduce perceived effort** — Show progress in multi-step flows, group related fields, use smart defaults and pre-fill.
- **Remove uncertainty** — Set clear expectations ("Takes 30 seconds"), show what happens after signup, avoid hidden requirements.

## Social Auth Placement

Social auth options often convert higher than email forms. Place them prominently:
- **B2C**: Google, Apple, Facebook
- **B2B**: Google, Microsoft, SSO
- Clear visual separation from email signup
- Consider "Sign up with Google" as the primary CTA

## Single-Step vs Multi-Step

Use **single-step** for 3 or fewer fields, simple B2C products, and high-intent visitors. Use **multi-step** when 4+ fields are needed or you require different types of information (e.g., B2B segmentation).

For multi-step, lead with the easiest question (email), put harder questions later, and save progress across steps.

See `references/flow-patterns.md` for detailed guidance on multi-step best practices, field-by-field optimization, and trust/friction reduction techniques.

## Post-Submit Experience

- **Success state**: Clear confirmation with an immediate next step
- **Email verification**: Explain what to do, offer easy resend, remind about spam, option to change email
- **Verification timing**: Consider delaying verification until necessary; let users explore while awaiting it
- **Magic links**: Offer as an alternative to passwords for reduced friction

## Measurement

### Key Metrics
- Form start rate (landed → started filling)
- Form completion rate (started → submitted)
- Field-level dropoff (which fields lose people)
- Time to complete
- Error rate by field
- Mobile vs desktop completion

### What to Track
- Each field interaction (focus, blur, error)
- Step progression in multi-step flows
- Social auth vs email signup ratio
- Time between steps

## Worked Example

**Scenario**: B2B SaaS trial signup with 38% completion rate

**Current flow** (single page): First name, Last name, Email, Password, Company, Job title, Company size dropdown, Phone number, "How did you hear about us?" → Submit

**Audit finding**:

| Issue | Impact | Fix | Priority |
|-------|--------|-----|----------|
| 9 fields on one page | High — each field past 3 drops completion ~5-10% | Remove phone, company size, "how did you hear about us"; defer job title to onboarding | High |
| No social auth | High — 20-40% of B2B users prefer Google/Microsoft SSO | Add Google and Microsoft sign-in above the form | High |
| Single "Name" vs First/Last | Medium — two fields feel heavier than one | Combine into single "Full name" field | Medium |
| No trust signals | Medium — users hesitate without reassurance | Add "No credit card required" and "14-day free trial" near CTA | Medium |

**Recommended flow**: Google/Microsoft SSO (primary) → OR email + password + full name → onboarding collects company details.

**Expected impact**: Reducing from 9 fields to 3 + adding social auth typically lifts completion 15-30%.

## Output Format

### Audit Findings
For each issue found:
- **Issue**: What is wrong
- **Impact**: Why it matters (with estimated impact when possible)
- **Fix**: Specific recommendation
- **Priority**: High / Medium / Low

### Recommended Changes
Organized by:
1. **Quick wins** — same-day fixes
2. **High-impact changes** — week-level effort
3. **Test hypotheses** — things to A/B test

### Form Redesign (if requested)
- Recommended field set with rationale
- Field order
- Copy for labels, placeholders, buttons, and error messages
- Visual layout suggestions

## Experiment Ideas

See `references/experiments.md` for a comprehensive list of signup flow experiments organized by form design, copy and messaging, trial and commitment, and post-submit.

## Common Flow Patterns

See `references/flow-patterns.md` for standard patterns including B2B SaaS trial, B2C app, waitlist/early access, and e-commerce account flows.

## Related Skills

- **onboarding-cro**: For optimizing what happens after signup
- **form-cro**: For non-signup forms (lead capture, contact)
- **page-cro**: For the landing page leading to signup
- **ab-test-setup**: For testing signup flow changes
