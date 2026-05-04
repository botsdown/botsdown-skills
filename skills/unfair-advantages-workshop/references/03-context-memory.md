# Section 3 — Context, memory, and proprietary learning

This section asks whether the product accumulates customer-specific knowledge that a new entrant with the same models wouldn't have. In the AI era, this is often the single most important moat dimension.

## Questions

1. What customer-specific context do we learn over time that a new entrant would not have on day one?
2. What corrections, approvals, edits, exceptions, or preferences can we capture and reuse?
3. What knowledge becomes embedded in the product after 30, 90, or 365 days of usage?
4. Does the product get better from real task execution, or only from model improvements outside our control?
5. What data would still matter even if frontier models improve a lot next year?
6. Which pieces of context are portable commodities, and which are genuinely proprietary to our workflow?

## What good answers sound like

- Specific kinds of context named by type: user preferences, policy exceptions, corrected outputs, approval chains, entity disambiguations, customer-specific terminology, prior decisions.
- A clear answer to *"does the product get better by being used?"* with examples.
- A distinction between commodity context (public data, general prompts) and proprietary context (customer's specific history with us).
- An honest answer to *"if we were rebuilt from scratch using the latest model tomorrow, what would we lose?"* If the answer is "nothing, actually," this isn't a moat.

## What weak answers sound like

- "We have a lot of data." (About what? Used how? By whom? For what?)
- "We fine-tune on customer data." (Fine-tuning alone isn't proprietary context; the question is whether the captured signals would still matter with better base models.)
- "We learn user preferences." (What preferences? How do they change output? How long before a competitor could capture the same?)
- "We have a vector store of documents." (Retrieval is table stakes; the moat is in what's been curated, corrected, or tagged.)

## Pushback prompts

- "If every competitor had the same base model tomorrow, what would we still have that they wouldn't?"
- "What corrections have our users made that the product now handles correctly? Name three."
- "Walk me through what a customer's instance knows after 90 days that a brand-new customer's doesn't."
- "Is the accumulating thing happening inside the product (captured as state), or just in the customer's head (unstructured tribal knowledge)?"
- "If a clone started fresh today with the same codebase and models, how many days of usage would it take to catch up? Weeks? Months? Years?"

## Validation checkpoint

- Name three specific categories of context captured per customer (not generic like "preferences" — specific like "approved vendor overrides," "preferred phrasing for customer communications," "routing rules for exceptions").
- For each, name where that context lives in the product (table, field, config, model).
- For each, estimate how long a new entrant would take to match that depth for a single customer of similar size. If the answer is "less than a week," that context category isn't really a moat.

## Moat hypothesis format for this section

*"We accumulate [specific type of context] per customer, which [improves X specific output/decision]. A new entrant starting today would need [N weeks/months] of the customer's active use to reach parity, even with the same models."*

## Research checkpoint prompts

- **Claude:** If user provides product documentation or system architecture, identify where customer-specific state is actually persisted. Map what's "learned" vs. what's "configured."
- **User:** Ask three long-time customers: *"Describe what this product knows about your team that it didn't when you started. What would you have to re-teach a replacement?"* Their answers are the real moat map.
- **User:** Pull a report of the most-corrected outputs by customer. Patterns in corrections are exactly the learning signal worth trumpeting.

## Tie-ins

- Captured corrections feed Section 6 (data moats / feedback loops).
- Customer-specific learned context drives Section 4 (switching costs) directly.
- This is the primary dimension stress-tested in Section 12 (AI-specific stress tests).
- If context compounds across customers, that's a Section 6 cross-customer data moat.
