---
name: form-cro
description: "Audits form design, reduces unnecessary fields, improves field order, adds progressive disclosure, and optimizes copy to increase completion rates. Use when the user wants to optimize any form that is NOT signup/registration — including lead capture forms, contact forms, demo request forms, application forms, survey forms, or checkout forms. Also use when the user mentions 'form optimization,' 'lead form conversions,' 'form friction,' 'form fields,' 'form completion rate,' or 'contact form.' For signup/registration forms, see signup-flow-cro. For popups containing forms, see popup-cro."
---

# Form CRO

Maximize form completion rates while capturing the data that matters. This skill covers auditing existing forms, removing unnecessary fields, reordering for psychological commitment, optimizing copy, and designing measurement plans.

## Initial Assessment

**Check for product marketing context first:**
If `.claude/product-marketing-context.md` exists, read it before asking questions. Use that context and only ask for information not already covered or specific to this task.

Before providing recommendations, identify:

1. **Form Type** — Lead capture, contact, demo/sales request, application, survey/feedback, checkout, or quote request
2. **Current State** — Field count, completion rate, mobile vs. desktop split, abandonment points
3. **Business Context** — What happens with submissions, which fields are actually used in follow-up, compliance/legal requirements

---

## Core Principles

### Every Field Has a Cost
Each field reduces completion rate:
- **3 fields**: Baseline completion rate
- **4-6 fields**: 10-25% reduction
- **7+ fields**: 25-50%+ reduction

For each field, ask: (1) Is it necessary before we can help them? (2) Can we get this information another way (e.g., enrichment from email domain)? (3) Can we ask this later?

### Value Must Exceed Effort
- Clear value proposition above the form
- Make what the user gets obvious
- Reduce perceived effort through field count, label clarity, and layout

### Reduce Cognitive Load
- One question per field
- Logical grouping and order
- Smart defaults where possible

---

## Optimization Workflow

Follow these steps for every form audit:

1. **Gather context** — Read product marketing context if available; ask the assessment questions above for anything missing
2. **Identify form type** — Classify the form (lead capture, contact, demo request, etc.) to apply type-specific guidance from `references/field-optimization.md`
3. **Audit current fields** — List every field, mark each as required/optional, and flag fields that fail the three-question test (necessary? obtainable elsewhere? deferrable?)
4. **Recommend field removal and reordering** — Cut unnecessary fields, reorder remaining fields from easiest to most sensitive (commitment escalation pattern)
5. **Draft optimized copy** — Write specific labels, placeholders, button text, error messages, and trust copy
6. **Define measurement plan** — Specify which metrics to track and what analytics events to instrument
7. **Generate test hypotheses** — Propose 2-3 A/B tests with expected outcomes (see `references/experiments.md` for a full experiment library)

---

## Measurement

### Key Metrics
- **Form start rate**: Page views to first field interaction
- **Completion rate**: Started to submitted
- **Field drop-off**: Which specific fields lose people
- **Error rate**: By field
- **Time to complete**: Total and per field
- **Device split**: Completion rate by mobile vs. desktop

### What to Track (Analytics Events)
- Form views / impressions
- First field focus
- Each field completion
- Errors by field
- Submit attempts (including failed)
- Successful submissions

---

## Output Format

### Form Audit
For each issue found, provide:
- **Issue**: What is wrong
- **Impact**: Estimated effect on conversions (high/medium/low with reasoning)
- **Fix**: Specific recommendation
- **Priority**: High / Medium / Low

#### Worked Example

> **Issue**: Phone number field is required on a whitepaper download form
> **Impact**: High — phone fields on gated content forms typically reduce completion by 15-25%; field-level analytics show 34% of abandoners stop at this field
> **Fix**: Make phone optional with microcopy "Optional — only if you'd like a call." Alternatively, remove entirely and collect via post-download enrichment flow.
> **Priority**: High — single highest-impact change available

### Recommended Form Design
- **Required fields**: Justified list with why each is needed
- **Optional fields**: With rationale for keeping vs. removing
- **Field order**: Recommended sequence following commitment escalation
- **Copy**: Labels, placeholders, button text, error messages
- **Layout**: Single-column vs. multi-step recommendation with reasoning

### Test Hypotheses
2-3 A/B test ideas with expected outcomes. For a full library of experiment ideas, see `references/experiments.md`.

---

## Reference Material

Detailed optimization guidance is available in the `references/` directory:

- **`references/field-optimization.md`** — Field-by-field optimization (email, name, phone, company, etc.), form layout, multi-step forms, error handling, submit buttons, trust elements, mobile optimization, and form-type-specific guidance
- **`references/experiments.md`** — Comprehensive experiment library organized by form structure, copy and design, form type, and mobile/UX

Load these references when you need detailed tactical guidance beyond the core workflow above.

---

## Related Skills

- **signup-flow-cro**: For account creation and registration forms
- **popup-cro**: For forms inside popups/modals
- **page-cro**: For the page containing the form
- **ab-test-setup**: For testing form changes
