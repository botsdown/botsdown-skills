# Research playbook

This skill runs in **hybrid research mode**: Claude does everything it can pull from the web, public sources, and user-provided documents; the user runs the human-only half (customer interviews, internal data, team knowledge). Both halves happen in parallel during the research interlude between Sessions 1 and 2.

## Split the work

At the end of Session 1, for every moat hypothesis marked `aspirational` or `unknown`, sort the research needed into two columns.

### Claude-can-do

Claude should actually execute these during the interlude — not just list them.

- **Competitor scan.** Web-search each named competitor. Capture their positioning, pricing, funding/headcount signals, public claims about moats, recent product updates. Contrast against the user's hypotheses — what would a competitor say about *their* moat in the same space?
- **Compliance and regulatory landscape.** If the user's category has compliance (healthcare, finance, legal, education, public sector), pull the specific certifications that matter (SOC 2 Type II, HIPAA, FedRAMP, etc.) and typical timelines for achieving them. This informs Section 7.
- **Category pattern-matching.** Look up public writeups, investor memos, and analyst reports on similar companies in adjacent or analogous categories. What moats have historically formed? How long did they take?
- **Public customer data.** Review G2/Capterra/Gartner reviews, social media mentions, Reddit/HN threads, and public case studies for both the user's product and competitors. Customer language reveals what people actually value versus what vendors claim.
- **User-provided document review.** If the user shares internal docs (call transcripts, survey results, implementation notes, churn logs, pricing pages, sales decks, churn interview notes), read them all and pattern-match against the hypotheses. This is often the highest-signal research Claude can do.
- **Clone-test research.** For each top hypothesis, search for companies that tried something similar and succeeded or failed. What made the difference?
- **Draft interview guides.** Produce specific question lists the user can take into customer calls. See "Interview guide templates" below.

### Human-only

Assemble these into a short, crisp assignment list. Be specific — vague research asks ("talk to customers") don't get done.

- **Customer interviews.** Name the customer segments that matter for each hypothesis. For each, draft 3–5 specific questions. Typically 4–8 customer conversations is enough to move several hypotheses from `aspirational` to `real`.
- **Churn interviews.** Specifically, the last 3–5 churned accounts. Ask what they moved to and what they missed about the product. Churn reasons often reveal what the real switching costs were (or weren't).
- **Internal data pulls.** Be specific about the metric and the cut. For example: *"NRR by ICP segment last 4 quarters,"* *"support ticket categories ranked by volume,"* *"implementation hours per customer by segment,"* *"% of customers who have invited a teammate within 30 days."* The user's ops/analytics team can usually pull these same-day if the ask is concrete.
- **Team knowledge questions.** Things only the founder or team can answer. *"What corrections do our users make most often?"* *"What would break on day one if we removed X?"* *"Which customer relationships would we lose if the founder stepped out?"* These often surface non-obvious moats (or lack of them).
- **Integration / workflow audits.** If a hypothesis depends on workflow depth, actually shadow a real user doing the job for a day. Read-alongs and ride-alongs produce better evidence than surveys.

## Interview guide templates

Different sections benefit from different interview styles. Use these as starting points and customize.

### For Section 1–2 (wedge, workflow ownership)

- Walk me through the last time you [did the job we help with]. What was the trigger? What did you do first, second, third?
- Before you tried us, how were you solving this? What made that solution inadequate?
- If we disappeared tomorrow, what would you do? How long would it take you to adjust?
- Which step in that workflow is most valuable to us handling? Which step do you wish we handled that we don't?

### For Section 3–4 (context/memory, switching costs)

- What does the product know about your team now that it didn't know when you started?
- If a brand-new tool claimed to do the same thing, what would you want to port over before switching?
- What have you customized, corrected, or tuned over time? Where would you lose that?
- How many people on your team use this? Would the answer change if it were just you?

### For Section 5 (network effects)

- Who else on your team / in your organization uses this, and how do they use it together?
- Does anyone outside your company touch this (customers, partners, vendors)?
- Has anything you've done in the product helped someone else, or vice versa?

### For Section 6 (data moats)

- In what cases does the product get it wrong? What do you do when that happens?
- Are there patterns you'd expect us to learn over time? Have you noticed us getting better?
- Do you have data we don't that would make us more useful if we had it?

### For Section 7 (trust, compliance)

- What made you comfortable trusting the product with [high-stakes thing]?
- What would you need to see to trust us with [adjacent high-stakes thing]?
- Who had to approve buying us, and what did they ask about?

### For Section 8 (counter-positioning)

- Before us, were you using [incumbent]? Why did you leave or supplement them?
- If [incumbent] launched a version of us, would you switch back? What would it take?
- What do we do that [incumbent] structurally can't?

### For churn interviews (any section)

- Walk me through the last month before you stopped using us. What changed?
- What did you move to, and what made it a better fit?
- What do you miss, if anything?
- If we'd done one thing differently, would you still be using us?

## Format of the research assignment

The assignment list handed back to the user at the end of Session 1 should be a Word doc (see `assets/research-assignment-template.md`) with:

1. **Summary of hypotheses to validate** — 3–6 top hypotheses, each with the evidence still needed.
2. **Customer interview plan** — who to call, why they're the right person, 3–5 questions per call, space for notes.
3. **Internal data asks** — specific metrics and cuts, named owner, deadline.
4. **Team knowledge questions** — questions that can be answered in the team's heads, space for written answers.
5. **What Claude is doing in parallel** — so the user knows what's being handled without their effort.

Keep the list short. More than 10 items and the user won't do any of them. Pick the 5–8 highest-leverage.

## Returning with findings

When the user comes back with findings, integrate them into:

- The relevant section worksheet's "Evidence gathered" section — update the `real / aspirational / unknown` tag and summarize what changed.
- The running moat hypothesis log — reorder or rewrite hypotheses based on new evidence.

Don't skip this integration step. The whole point of the hybrid model is that evidence actually lands in the product before scoring. If the user comes back with findings and you just move to Session 2, you've wasted the interlude.
