# Field Optimization Reference

Detailed tactical guidance for optimizing individual form fields, layout, error handling, and form-type-specific patterns. Load this reference when you need granular recommendations beyond the core workflow in `SKILL.md`.

---

## Field-by-Field Optimization

### Email Field
- Single field, no confirmation field
- Inline validation on blur (not while typing)
- Typo detection (e.g., "Did you mean gmail.com?")
- Proper mobile keyboard (`inputmode="email"`)

### Name Fields
- Single "Name" vs. First/Last — test this
- Single field reduces friction by one interaction
- Split only needed if personalization requires separate first name
- If split, keep on the same row to reduce perceived length

### Phone Number
- Make optional if possible — required phone fields reduce completion 15-25%
- If required, explain why ("We'll text you a confirmation")
- Auto-format as they type
- Country code handling with auto-detect from locale

### Company / Organization
- Auto-suggest for faster entry (reduces keystrokes)
- Consider enrichment after submission (Clearbit, Apollo, etc.) instead of asking
- Infer from email domain when possible (skip the field entirely for known domains)

### Job Title / Role
- Dropdown if you need structured categories for routing
- Free text if wide variation expected
- Consider making optional — enrichment tools can often fill this

### Message / Comments (Free Text)
- Make optional (required message fields deter users who aren't sure what to write)
- Provide reasonable character guidance or a prompt ("Tell us about your project")
- Auto-expand textarea on focus

### Dropdown Selects
- "Select one..." placeholder (not a valid option)
- Searchable if more than 7-8 options
- Use radio buttons instead if fewer than 5 options (visible choices convert better)
- Include "Other" option with a text field

### Checkboxes (Multi-select)
- Clear, parallel label phrasing
- Reasonable number of options (5-7 max visible)
- "Select all that apply" instruction
- Consider a "None of the above" option if applicable

---

## Form Layout Optimization

### Field Order
1. Start with easiest fields (name, email) — builds commitment
2. Escalate to more personal/effort-heavy fields gradually
3. Sensitive fields last (phone, company size, budget)
4. Group logically if many fields (personal info, then project details)

### Labels and Placeholders
- **Labels**: Always visible above the field (not placeholder-only)
- **Placeholders**: Use for examples, not as labels — they disappear on focus
- **Help text**: Only when genuinely helpful; hide behind an icon or show on focus

**Good:**
```
Email
[name@company.com]
```

**Bad:**
```
[Enter your email address]  ← Disappears on focus, user forgets what field this is
```

### Visual Design
- Sufficient spacing between fields (12-16px minimum)
- Clear visual hierarchy — labels bold or darker than help text
- CTA button visually dominant (color contrast, size)
- Mobile-friendly tap targets (44px+ height)

### Single Column vs. Multi-Column
- **Single column**: Higher completion rates, mobile-friendly, easier to scan
- **Multi-column**: Only for short related fields on the same row (First / Last name, City / State)
- **When in doubt**: Single column wins

---

## Multi-Step Forms

### When to Use Multi-Step
- More than 5-6 fields
- Logically distinct sections (personal info, project details, preferences)
- Conditional paths based on earlier answers
- Complex forms (applications, quotes, onboarding)

### Multi-Step Best Practices
- Progress indicator (step X of Y) — reduces anxiety
- Start with easy questions, end with sensitive ones
- One topic per step
- Allow back navigation without losing data
- Save progress (don't lose data on refresh or accidental navigation)
- Clear indication of required vs. optional at each step

### Progressive Commitment Pattern
1. **Low-friction start**: Just email (or email + name)
2. **More detail**: Company, role
3. **Qualifying questions**: Use case, timeline, budget
4. **Contact preferences**: Phone, best time to reach

---

## Error Handling

### Inline Validation
- Validate on blur (when user moves to next field), not while typing
- Don't validate too aggressively — wait for the user to finish the field
- Clear visual indicators: green check for valid, red border + message for invalid

### Error Messages
- **Specific** to the problem: "Please enter a valid email address (e.g., name@company.com)"
- **Not generic**: Avoid "Invalid input" or "Error in field"
- **Suggest how to fix**: Tell them what's expected
- **Positioned near the field**: Directly below, not in a banner at the top
- **Don't clear their input**: Preserve what they typed so they can correct it

### On Submit Errors
- Auto-focus on the first field with an error
- Summarize errors if multiple fields failed
- Preserve all entered data across the form
- Never clear the form on error

---

## Submit Button Optimization

### Button Copy
**Weak**: "Submit" | "Send" — generic, no value signaling

**Strong**: [Action] + [What they get]
- "Get My Free Quote"
- "Download the Guide"
- "Request a Demo"
- "Send Message"
- "Start Free Trial"

### Button Placement
- Immediately after the last field (no large gap)
- Left-aligned with fields (matches reading flow)
- Sufficient size and color contrast
- Mobile: Consider sticky button or ensure it's visible without scrolling

### Post-Submit States
- **Loading**: Disable button, show spinner or "Sending..." text (prevent double-submit)
- **Success**: Clear confirmation with next steps ("Check your inbox" / "We'll call within 24 hours")
- **Error**: Clear message, auto-focus on the issue, preserve all data

---

## Trust and Friction Reduction

### Near the Form
- Privacy statement: "We'll never share your info"
- Security badges if collecting sensitive data (payment, SSN)
- Testimonial or social proof snippet
- Expected response time ("We reply within 2 hours")

### Reducing Perceived Effort
- "Takes 30 seconds" or "Just 3 questions"
- Show field count if low
- Remove visual clutter around the form
- Generous white space

### Addressing Common Objections
- "No spam, unsubscribe anytime" (near email field)
- "We won't call without your permission" (near phone field)
- "No credit card required" (near trial/signup CTAs)

---

## Mobile Optimization

- Larger touch targets: 44px minimum height for all interactive elements
- Appropriate keyboard types: `inputmode="email"` for email, `inputmode="tel"` for phone, `inputmode="numeric"` for numbers
- Autofill support: Use proper `autocomplete` attributes (`name`, `email`, `tel`, `organization`)
- Single column only — no multi-column layouts on mobile
- Sticky submit button or ensure it's always reachable
- Minimize free-text typing — prefer dropdowns, toggles, and button selectors

---

## Form Types: Specific Guidance

### Lead Capture (Gated Content)
- Minimum viable fields — often just email is enough
- Clear value proposition for what they receive
- Consider asking enrichment questions on the thank-you page (post-download)
- Test email-only vs. email + name

### Contact Form
- Essential: Email or Name + Message
- Phone: Optional
- Set response time expectations prominently ("We respond within 24 hours")
- Offer alternatives (live chat, phone number)

### Demo Request
- Required: Name, Email, Company
- Phone: Optional, with "preferred contact method" choice
- Use case / goal question helps personalize the demo
- Calendar embed (Calendly, etc.) can increase show rates

### Quote / Estimate Request
- Multi-step form often works well (reduces perceived complexity)
- Start with easy questions (what do you need?)
- Technical details in later steps
- Save progress for complex forms

### Survey Forms
- Progress bar is essential for completion
- One question per screen for higher engagement
- Skip logic to keep questions relevant
- Consider an incentive for completion (results summary, discount)
