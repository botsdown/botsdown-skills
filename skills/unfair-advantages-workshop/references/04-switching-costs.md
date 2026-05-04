# Section 4 — Switching costs

Switching costs aren't about how annoying replacement is — they're about what the customer would *lose* if they left. Features are cheap to switch away from. Accumulated state, trust, and embedded workflows aren't.

## Questions

1. If a customer stopped using us tomorrow, what would they lose besides the feature set?
2. Would they lose team memory, workflows, audit trails, automations, tuned policies, or trusted outputs?
3. How much time would it take them to rebuild what we have already internalized?
4. Do switching costs rise when more teammates adopt the product?
5. What artifacts, records, or approvals could live in our product in a way that is painful to move?
6. What would make replacement feel risky, not just inconvenient?

## What good answers sound like

- A list of things the customer would genuinely *lose*, not just tasks they'd have to re-do. Team memory, policy configuration, approval history, audit trail, tuned evals, trained automations.
- A concrete estimate of rebuild time that's credible (we've heard customers say this, or we've seen it in churn interviews).
- Multiplicative effects when more teammates onboard — answer should include *why* it gets harder, not just that it does.
- "Risky, not just inconvenient" — the user can name what *could go wrong* during a switch (compliance break, audit gap, approval chain collapse).

## What weak answers sound like

- "They'd have to learn a new tool." (That's inconvenience, not switching cost.)
- "They'd lose their data." (Which data, specifically? Would they actually need it?)
- "It's integrated into their stack." (Replaceable integration is not switching cost.)
- "They love the UX." (UX preference is not a moat.)

## Pushback prompts

- "If a competitor offered migration assistance for free, what would the customer still fear losing?"
- "What's the 'uh oh' moment the customer would hit three weeks after switching, when something they forgot about breaks?"
- "Does the cost of switching go up more than linearly as they use us more?"
- "What artifact — a document, record, or approval — lives in our product in a shape that's not portable?"
- "Is the cost technical (data to move) or organizational (people to retrain, processes to rebuild, trust to re-establish)?"

## Validation checkpoint

- Name one specific customer who considered switching and didn't. What specifically made them stay?
- If a customer churned recently, what did they actually lose? (If the answer is "nothing, really," the switching costs are lower than the team thinks.)
- Quantify rebuild time for a mid-size customer: "It would take [N weeks/months] of [specific role] to rebuild what they have today." If you can't quantify, the hypothesis is `aspirational`.

## Moat hypothesis format for this section

*"Customers who use us for [N months/years] accumulate [specific embedded assets]. Moving off us would cost them [quantified rebuild effort] and risk [specific failure mode]. This cost grows as more of their team adopts us."*

## Research checkpoint prompts

- **Claude:** Review churn logs and churn-interview notes if provided. What did customers cite? Did they cite loss, or just preference?
- **User:** Interview 2–3 churned customers. Ask: *"What did you lose by leaving? What did you have to rebuild?"* The gap between what they said when churning and what they say 6 months later is enormous.
- **User:** Identify 2–3 customers who considered a competitor and stayed. Ask them what specifically stopped them.
- **User:** Pull expansion data. Do customers with 5+ users have higher NRR than 1-user accounts? By how much? Multi-user NRR lift is a direct switching-cost signal.

## Tie-ins

- Switching costs are often built on accumulated context → Section 3 is the prerequisite.
- Multi-user switching cost escalation overlaps with Section 5 (network effects inside the team).
- System-of-record claims in Section 11 typically create the strongest switching costs.
- Trust and audit artifacts connect to Section 7.
