# Form CRO Experiment Ideas

A library of A/B test and experiment ideas for form optimization. Use these to generate test hypotheses in the output. Prioritize experiments based on the specific form audit findings — start with the highest-impact, lowest-effort changes.

---

## Form Structure Experiments

### Layout & Flow
- **Single-step vs. multi-step with progress bar** — Multi-step often wins for 5+ field forms; test completion rate and quality of submissions
- **1-column vs. 2-column field layout** — Single column is generally safer; 2-column may work for very short related field pairs
- **Form embedded on page vs. separate dedicated page** — Embedded reduces friction; dedicated page reduces distraction
- **Vertical vs. horizontal field alignment** — Vertical is standard; horizontal only for radio/checkbox groups
- **Form above fold vs. after content** — Above fold for high-intent traffic; after content when education is needed first

### Field Optimization
- **Reduce to minimum viable fields** — Remove one field at a time and measure completion rate vs. lead quality tradeoff
- **Add or remove phone number field** — Phone fields typically cost 15-25% completion; test optional vs. required vs. removed
- **Add or remove company/organization field** — Test whether enrichment tools can replace this field entirely
- **Required vs. optional field balance** — Mark more fields as optional and measure whether submission quality drops
- **Field enrichment to auto-fill known data** — Use IP/cookie/email-domain lookups to pre-fill fields for returning visitors
- **Hide fields for returning/known visitors** — Progressive profiling: don't re-ask what you already know

### Smart Forms
- **Real-time validation for emails and phone numbers** — Reduces submit-time errors and abandonment
- **Progressive profiling** — Ask 2-3 fields per visit, build the profile over multiple interactions
- **Conditional fields based on earlier answers** — Show relevant follow-up questions only (e.g., "Other" text field appears only when "Other" is selected)
- **Auto-suggest for company names** — Reduces typing effort and improves data quality

---

## Copy & Design Experiments

### Labels & Microcopy
- **Field label clarity and length** — Test "Email" vs. "Work Email" vs. "Your Email Address"
- **Placeholder text optimization** — Test example values ("jane@company.com") vs. instructions ("Enter your work email")
- **Help text visibility** — Always visible vs. on-hover tooltip vs. hidden until field focus
- **Error message tone** — Friendly ("Hmm, that doesn't look like an email") vs. direct ("Please enter a valid email address")

### CTAs & Buttons
- **Button text variations** — "Submit" vs. "Get My Quote" vs. action-specific copy; value-oriented copy typically wins
- **Button color and size** — High-contrast color vs. brand color; larger button vs. standard
- **Button placement relative to fields** — Immediately after last field vs. with spacing; left-aligned vs. centered

### Trust Elements
- **Privacy assurance near form** — "We'll never share your info" vs. no assurance vs. linked privacy policy
- **Trust badges next to submit** — Security badges, review scores, or certification logos near the CTA
- **Testimonial near form** — Short customer quote adjacent to the form vs. no testimonial
- **Expected response time** — "We reply within 2 hours" vs. "We'll be in touch" vs. no mention

---

## Form Type-Specific Experiments

### Demo Request Forms
- **With/without phone number requirement** — Test impact on completion rate vs. sales team preference
- **"Preferred contact method" choice** — Let prospects choose email/phone/video; may increase willingness to share phone
- **"What's your biggest challenge?" open question** — Qualifies leads and personalizes demo; test whether it reduces completion
- **Calendar embed vs. form submission** — Calendly/HubSpot meetings link vs. "we'll reach out" — test show rates, not just form fills

### Lead Capture Forms
- **Email-only vs. email + name** — Single-field forms maximize volume; adding name may improve personalization downstream
- **Value proposition messaging above form** — Test headline variations: benefit-focused vs. content-description vs. social proof
- **Gated vs. ungated content** — Full gate vs. partial preview with gate vs. fully ungated with optional email capture
- **Post-submission enrichment questions** — Ask 2-3 qualifying questions on the thank-you page (zero friction on the main form)

### Contact Forms
- **Department/topic routing dropdown** — Helps route submissions; test whether the extra field reduces completion
- **With/without message field requirement** — Required message creates friction; optional message may yield lower-quality submissions
- **Alternative contact methods** — Show chat widget and phone number alongside form; test if total contacts increase
- **Response time messaging** — "We respond within 2 hours" vs. "within 24 hours" vs. no mention — test expectation-setting impact on submission rate

---

## Mobile & UX Experiments

- **Larger touch targets on mobile** — 44px vs. 48px vs. 56px height for input fields; measure error rate and completion
- **Keyboard type optimization** — Ensure `inputmode="email"`, `inputmode="tel"`, etc. are set; measure time-to-complete per field
- **Sticky submit button on mobile** — Fixed-position CTA vs. standard placement; test completion rate on long forms
- **Auto-focus first field on page load** — Opens keyboard immediately on mobile; test whether this helps or annoys users
- **Form container styling** — Card with shadow vs. minimal/borderless vs. colored background; test perceived effort and completion
