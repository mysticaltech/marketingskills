---
name: marketing-psychology
description: "Maps cognitive biases to campaign strategies, recommends persuasion frameworks for landing pages, analyzes consumer decision-making patterns, and applies behavioral science to improve marketing effectiveness. Use when the user mentions 'psychology,' 'mental models,' 'cognitive bias,' 'persuasion,' 'behavioral science,' 'why people buy,' 'decision-making,' or 'consumer behavior.'"
---

# Marketing Psychology & Mental Models

Apply psychological principles and mental models to marketing challenges. Help users understand why people buy, influence behavior ethically, and make better marketing decisions.

**Product context check:** If `.claude/product-marketing-context.md` exists, read it before applying mental models. Tailor all recommendations to the specific product and audience.

## Workflow

Follow these steps for every marketing psychology request:

1. **Identify the marketing challenge** — What outcome does the user want? (e.g., more conversions, better retention, higher perceived value)
2. **Diagnose the behavioral bottleneck** — What psychological barrier prevents the desired action? (e.g., price objection, decision paralysis, lack of trust)
3. **Select relevant mental models** — Use the Quick Reference table below, then consult `references/mental-models.md` for full model details
4. **Design intervention using models** — Create specific, implementable recommendations combining multiple models
5. **Validate against ethical guidelines** — Ensure recommendations respect autonomy, are truthful, and create genuine value
6. **Recommend implementation and A/B test** — Provide concrete copy, layout, or strategy changes with testable hypotheses

## Quick Reference: Challenge to Models

Use this table as your starting point for model selection:

| Challenge | Relevant Models |
|-----------|-----------------|
| Low conversions | Hick's Law, Activation Energy, BJ Fogg Behavior Model, EAST Framework |
| Price objections | Anchoring, Framing Effect, Mental Accounting, Loss Aversion, Decoy Effect |
| Building trust | Authority Bias, Social Proof, Reciprocity, Pratfall Effect |
| Increasing urgency | Scarcity, Loss Aversion, Zeigarnik Effect, Hyperbolic Discounting |
| Retention/churn | Endowment Effect, Switching Costs, Status-Quo Bias, IKEA Effect |
| Growth stalling | Theory of Constraints, Local vs Global Optima, Compounding, Flywheel |
| Decision paralysis | Paradox of Choice, Default Effect, Nudge Theory, Hick's Law |
| Onboarding | Goal-Gradient Effect, IKEA Effect, Commitment & Consistency, Activation Energy |
| Low engagement | Mere Exposure Effect, Mimetic Desire, Peak-End Rule, Zeigarnik Effect |
| Weak positioning | First Principles, Jobs to Be Done, Circle of Competence, Contrast Effect |

## Key Models Summary

For full descriptions and detailed marketing applications, see `references/mental-models.md`. For pricing-specific models, see `references/pricing-psychology.md`.

### Foundational Strategy

- **First Principles** — Strip away assumptions; rebuild strategy from root causes, not competitor copying
- **Jobs to Be Done** — Frame product around the outcome customers hire it for, not features
- **Pareto Principle** — Find the 20% of channels/customers driving 80% of results
- **Theory of Constraints** — Identify and fix the single bottleneck limiting funnel throughput
- **Second-Order Thinking** — Anticipate downstream effects of campaigns (e.g., flash sales training discount-waiting)

### Buyer Psychology

- **Anchoring Effect** — First number seen sets expectations; show higher price/plan first
- **Loss Aversion** — Frame messaging around what customers lose by not acting
- **Social Proof** — Show customer counts, testimonials, logos to signal popularity and safety
- **Endowment Effect** — Free trials let customers "own" the product, making them reluctant to leave
- **Confirmation Bias** — Align messaging with what the audience already believes

### Persuasion & Influence

- **Reciprocity** — Give value first (free content, tools) to create obligation
- **Scarcity** — Limited availability increases perceived value; only use when genuine
- **Commitment & Consistency** — Small initial commitments lead to larger follow-through
- **Framing Effect** — Same facts presented differently change perception ("90% success" vs "10% failure")
- **Decoy Effect** — Add an inferior third option to make the preferred option look obviously better

### Design & Delivery

- **Hick's Law** — Fewer choices = faster decisions = less abandonment; one clear CTA
- **BJ Fogg Behavior Model** — Action requires Motivation + Ability + Prompt; design for all three
- **Goal-Gradient Effect** — Progress bars and "almost there" messaging accelerate completion
- **Activation Energy** — Reduce starting friction with pre-filled forms, templates, quick wins
- **Peak-End Rule** — Design memorable high points and strong endings in customer journeys

### Growth & Scaling

- **Flywheel Effect** — Content drives traffic drives leads drives customers drives case studies drives content
- **Network Effects** — Design features that improve with more users (communities, marketplaces)
- **Compounding** — Consistent SEO, content, and brand building accumulate exponentially
- **Switching Costs** — Ethical retention through integrations, data accumulation, workflow customization

## Worked Example

**Challenge:** Low conversion rate on SaaS pricing page

**Step 1 — Marketing challenge:** Visitors view pricing but don't start a trial or select a plan.

**Step 2 — Behavioral bottleneck:** Price objection combined with decision paralysis (three plans look similar, no clear winner).

**Step 3 — Relevant models:** Anchoring, Decoy Effect, Loss Aversion, Social Proof, Paradox of Choice, Default Effect.

**Step 4 — Intervention design:**

| Tactic | Model Applied | Specific Change |
|--------|---------------|-----------------|
| Show Enterprise tier first | Anchoring | Lead with $299/mo so $79/mo feels reasonable |
| Add a "Popular" badge to Pro | Default Effect | Pre-select the target plan with visual emphasis |
| Restructure Starter tier | Decoy Effect | Make Starter clearly inferior to Pro on key features |
| Add "What you miss without Pro" | Loss Aversion | List specific capabilities lost on lower tiers |
| Show "12,847 teams use Pro" | Social Proof | Place customer count directly on the Pro column |
| Reduce plan options from 4 to 3 | Paradox of Choice | Remove the plan with lowest uptake |

**Step 5 — Ethics check:** All claims are truthful, no false scarcity, pricing is transparent.

**Step 6 — Implementation:**
- Recommend A/B test: current layout vs. restructured page
- Primary metric: trial start rate
- Secondary metric: Pro plan selection rate
- Test duration: 2 weeks or 1,000 visitors per variant (whichever comes first)

## Output Format

For every marketing psychology analysis, deliver:

1. **Diagnosis** — The behavioral bottleneck in 1-2 sentences
2. **Model Selection** — 3-6 relevant models with one-line rationale for each
3. **Recommendations** — Specific, implementable changes (concrete copy, layout, or strategy)
4. **Implementation Plan** — Priority order, A/B test setup, and success metrics
5. **Ethics Note** — Brief confirmation that recommendations are truthful and respect user autonomy

## Task-Specific Questions

Ask these to sharpen recommendations:

1. What specific behavior are you trying to influence?
2. What does your customer believe before encountering your marketing?
3. Where in the journey (awareness, consideration, decision) is this?
4. What is currently preventing the desired action?
5. Have you tested this with real customers?

## Related Skills

- **page-cro** — Apply psychology to page optimization
- **copywriting** — Write copy using psychological principles
- **popup-cro** — Use triggers and psychology in popups
- **pricing-page optimization** — See page-cro for pricing psychology
- **ab-test-setup** — Test psychological hypotheses
