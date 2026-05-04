# Section 6 — Data moats and feedback loops

Data moats are the most-claimed and least-verified moat in AI. This section holds the line: data is only a moat if it *measurably improves decisions* in a way a competitor can't replicate quickly. Collected-but-unused data is not a moat.

## Questions

1. Which usage signals actually improve decision quality over time?
2. Can we learn across customers in a way a single customer cannot replicate alone?
3. What rare edge cases do we see repeatedly that become a training advantage?
4. What feedback loop gets faster as volume grows?
5. Are we collecting data at rest, or improving judgment from live interactions?
6. What data sources or signals would a clone struggle to recreate quickly?

## What good answers sound like

- A specific feedback loop: *"When users do X, we capture Y, which feeds Z, which measurably improves output W."*
- Evidence that the loop is *used*. Data that's collected but never affects the product is not a moat.
- Cross-customer aggregation named explicitly — "we see edge cases from 400 customers simultaneously, no single customer sees that variety."
- Signal rarity: *"These specific exception cases only occur 0.5% of the time, but we see 2000/year across our base and can tune for them."*

## What weak answers sound like

- "We have lots of data." (Already heard this in Section 3. Specificity, please.)
- "We capture user clicks/usage." (Does it affect output? Show me.)
- "We fine-tune on customer feedback." (Fine-tune what? On what signal? Measured how?)
- "Our data improves the model over time." (Which part of which model? By what metric?)

## Pushback prompts

- "Walk me from usage signal to improved output. What's the chain?"
- "What would a clone of our product, running from day one with zero users, get wrong that we get right?"
- "Is the loop actually active — i.e., is new data changing outputs this month — or is it theoretical infrastructure?"
- "What rare edge case have we handled correctly because of accumulated data that a fresh competitor would miss?"
- "If another company with the same model bought all our usage logs tomorrow, how much of our advantage would transfer? If the answer is 'most of it,' the data isn't actually the moat — the *loop* is."

## Validation checkpoint

- Name one specific output that has measurably improved over the last 6 months because of data we've collected. Not "we think it's better" — measured, ideally with a version-over-version eval score or human-preference win rate.
- Identify one rare edge case we now handle correctly that we didn't at launch. Trace it back to the user data that caused the improvement.
- Answer: would a clone of our codebase with zero usage data reach parity in 3 months, 12 months, or never? Honest answer determines the score.

## Moat hypothesis format for this section

*"Our feedback loop — [usage signal] → [captured dataset] → [model/prompt/eval update] → [improved output Z] — runs on [cadence] and has produced [measured improvement]. A competitor would need [scale + time estimate] to reach parity because [specific reason].*

## Research checkpoint prompts

- **Claude:** Look for public evals, benchmarks, or comparison studies in the category. If incumbents have been at this longer and aren't materially better, the data-moat thesis for the category may be weaker than assumed.
- **User:** Pull eval scores over time for the last 6–12 months. If they're flat, the data loop isn't working — and that's the story the moat hypothesis has to grapple with.
- **User:** Ask the eval/ML team: "What class of errors do we now handle correctly that we got wrong a year ago? What caused the fix — new data, new model, or new engineering?" The honest breakdown is the moat breakdown.

## Tie-ins

- Data moats require Section 3 (captured context) to exist first.
- Cross-customer data moats are an ingredient of Section 11 (becoming a system of record for the industry, not just the account).
- Section 10 (process power / evals) is often what actually makes data moats durable — the systems around the data, not the data itself.
- This is the second-most-stress-tested dimension in Section 12 (after Section 3).
