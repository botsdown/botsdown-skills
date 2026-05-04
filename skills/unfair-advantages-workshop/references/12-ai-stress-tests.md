# Section 12 — AI-specific stress tests

The closing section. Every moat hypothesis so far has to survive the question: *would this still matter if the foundation model got dramatically better next quarter, or if every competitor had the same model access?* This section is the final filter.

Always at least skim this section, even if triage said skip it. The clone test is the most important question in the whole exercise.

## Questions

1. If the foundation model got dramatically better next quarter, what part of our advantage would remain?
2. If every competitor had access to the same models, why would we still win?
3. What part of the product depends on gritty implementation, evaluation, and workflow fit rather than raw model power?
4. Where do humans still need to review, and how does that review create future product advantage?
5. Are we collecting proprietary context that improves outcomes, or just wrapping a general model?
6. Could we pass the clone test: same codebase, same models, new entrant today, still hard to catch us?

## What good answers sound like

- A clear acknowledgment of which parts of the advantage *are* model-dependent (and therefore not durable) vs. which parts are structural.
- An inventory of gritty non-model work: evals, prompts, workflow integration, quality systems, customer-specific context, trust artifacts. These survive model improvements.
- Human-review loops described as both *trust features* and *feedback loops* — the review creates data that improves future outputs.
- A confident answer to the clone test that names 2–3 things a clone couldn't catch up on in 12 months, explaining why — not just "we'd be further ahead."

## What weak answers sound like

- "If models got better, we'd be better too." (True but doesn't answer the question — what's *uniquely* yours?)
- "We're best-in-class on the benchmarks." (Benchmarks move every quarter. What else?)
- "Our prompts are really good." (Prompts are copyable in minutes once any employee leaves.)
- "We're building the category." (Which specific structural asset is being built? Category leadership is an outcome, not a moat.)

## Pushback prompts

- "Quarter by quarter, models are going to get better and cheaper. Which of our claims is just 'we're better at using models'? Because that claim decays."
- "Every competitor will have the same model access. What's our actual answer to 'why us' in that world?"
- "Where is the human review creating data we couldn't generate synthetically? That's a real feedback loop."
- "Pass the clone test aloud: If a brand-new team started today with our code and the same models, what's the first thing they'd notice they're missing? What's the second? What's the third?"
- "Separate 'model-gets-better-helps-us' (commodity upside) from 'model-gets-better-but-can't-replace-X' (our moat)."

## Validation checkpoint

- Inventory the advantages claimed in prior sections and tag each as:
  - **Model-dependent** (loses value as frontier improves) — e.g., prompt engineering, basic RAG, wrapper polish.
  - **Model-independent** (survives frontier improvement) — e.g., captured corrections, workflow ownership, trust/compliance, cornered resources, distribution, switching costs, accumulated context.
- Pass the clone test explicitly. Write the 2–3 things a clone couldn't match in 12 months, with reasoning.
- Name the human-review mechanism and describe what proprietary signal it generates.

## Moat hypothesis format for this section

*"Our advantage survives [specific AI-era stress test] because [structural reason, not feature reason]. Specifically, if models improve by 2x tomorrow, [X] becomes cheaper but [Y] — which is where our moat lives — doesn't change, because [Y] depends on [captured context / workflow position / trust / cornered resource / switching cost], not on model quality.*

## Research checkpoint prompts

- **Claude:** Review recent frontier model benchmark progress and pricing trends. What capabilities that were premium 12 months ago are now table stakes? That's the rate at which the "we use AI better" claim decays.
- **Claude:** Look up AI-native competitors in adjacent categories that have been disrupted by model improvements. What did the survivors have that the others didn't?
- **User:** Honestly mark which of the team's current engineering work is "wrapper engineering" (could be obviated by a better base model) vs. "moat engineering" (builds something structural). The ratio of the two is a strategic signal.

## Tie-ins

- This is the final filter for every hypothesis from every other section. Before scoring, every hypothesis gets run through here.
- Section 3 (context) and Section 6 (data moats) are the dimensions most often *proven* by Section 12 stress tests — the ones where accumulated learning stays valuable regardless of model progress.
- Trust and compliance (Section 7), cornered resources (Section 9), and scale/process power (Section 10) are also typically model-independent.
- Network effects (Section 5) and switching costs (Section 4) are structurally model-independent — they live in the customer relationship, not the model.
- Counter-positioning (Section 8) is often *strengthened* by AI progress — incumbents' structural constraints get worse, not better, as AI disrupts their bundled pricing.
