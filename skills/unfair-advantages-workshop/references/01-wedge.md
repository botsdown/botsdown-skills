# Section 1 — Wedge and problem selection

The wedge is the specific painful job you're solving that changes behavior fast. This section is always deep-dive because every other section's answers hinge on this one. If the wedge is vague, everything downstream will be vague.

## Questions

1. Which painful job do customers do often enough, urgently enough, and expensively enough that solving it changes behavior fast?
2. Which part of the job is language-heavy, multimodal, exception-filled, or judgment-heavy?
3. Where are old software products clearly weak because the work is messy or unstructured?
4. Which narrow ICP has the sharpest pain and the fewest acceptable alternatives?
5. Are we attacking a software budget, or are we attacking labor spend and time-to-outcome?
6. What part of the workflow feels miraculous if we improve it 10x?

## What good answers sound like

- A specific job with a specific ICP. *"Claims adjusters at mid-size auto insurers processing total-loss claims"* is good. *"Enterprise teams doing operations"* is not.
- A named pain with units. Hours per week, dollars per incident, error rate, cycle time. If you can't put a number on it, the pain isn't well understood yet.
- Budget clarity. The user knows whose line item this shows up in and whether it's software, labor, or opex.
- The "miraculous" question produces something the user genuinely lights up about — not a feature.

## What weak answers sound like

- *"We help companies be more productive."* (No job, no ICP.)
- *"Enterprises in financial services."* (That's not an ICP.)
- *"It saves time."* (Compared to what, by how much, for whom?)
- *"It's a platform for X."* Platforms are the end state, not the wedge.

## Pushback prompts

- "Who specifically would have their day change if we did this 10x better?"
- "If we only got to serve one role at one size of company, which one, and why?"
- "Are they currently spending money on this, or time? If time, whose time, and how much?"
- "What does the before-and-after actually look like — not the marketing version, the operational version?"

## Validation checkpoint

For the leading wedge hypothesis, name:

- One specific customer where this pain was the reason they bought.
- The quantified pain (hours, dollars, errors) from at least one real customer.
- The alternative they were using before us (not "spreadsheets" — the actual tool or process).

If any of those three are missing, the wedge hypothesis is `aspirational`, not `real`.

## Moat hypothesis format for this section

The wedge itself isn't a moat — but the wedge choice *enables* moats. Capture hypotheses in the form:

*"Because we've chosen [wedge / ICP], we have access to [specific advantage] that broader or different competitors can't easily match."*

Examples:

- "Because we've chosen total-loss claims at mid-size auto insurers, we see enough of the same edge cases (specific vehicle/damage combinations) to build evals and tuned prompts no generalist competitor can match."
- "Because our ICP is RIAs under $500M AUM, we can ignore compliance surface area that slows enterprise-focused competitors."

## Research checkpoint prompts

- **Claude:** Pull public reviews and testimonials for the user's product and for 2–3 competitors. Do customers describe the same job, or different jobs? Where do they diverge?
- **User:** Call 3 customers and ask them to describe, in their own words, the job they hired us for. Compare to the product marketing. Gaps here are useful.

## Tie-ins to other sections

- If the wedge is language-heavy, multimodal, or judgment-heavy → Section 3 (context) likely matters.
- If the wedge owns a decision point → Section 2 (workflow ownership) likely matters.
- If the wedge is labor-spend replacement → Section 8 (counter-positioning against incumbents who sell software) likely matters.
- If the wedge requires trust (healthcare, legal, finance) → Section 7 matters.

Make these connections explicit in the worksheet so Session 2 can pattern-match.
