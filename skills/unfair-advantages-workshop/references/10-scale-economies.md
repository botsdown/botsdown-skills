# Section 10 — Scale economies and process power

Scale economies are moats where unit costs drop as volume grows. Process power is Helmer's name for operational capability that's hard to copy — the way Toyota built the production system, the way Amazon built logistics. In AI, process power often shows up as evals, model routing, implementation playbooks, and quality systems that take years to build and that compound with every customer served.

## Questions

1. Which unit costs materially improve with volume?
2. Can scale lower CAC, implementation cost, support cost, or inference cost in a defensible way?
3. What internal process could make us systematically faster, cheaper, or better?
4. Could evals, model routing, implementation playbooks, or quality systems become hard-to-copy process power?
5. What operational capability would take a competitor years to reproduce?
6. Which part of our business gets stronger simply because we run it more often?

## What good answers sound like

- A specific unit cost that drops with volume, with a mechanism: *"Implementation cost drops from N hours per customer at customer 10 to M hours at customer 100 because we've productized the playbook"*.
- Evals and quality systems described as genuine process power — *"Our eval suite has 2,400 graded examples accumulated over 18 months, runs in 6 minutes, and catches regressions that competitors ship and discover in production."*
- Model routing / inference cost strategies described with specifics.
- An honest acknowledgment of which scale economies exist today vs. which require more volume to kick in.

## What weak answers sound like

- "We get better at sales as we do more sales." (True of everyone. Not a moat.)
- "Our costs go down with scale." (Which costs? By how much? Why is that hard to copy?)
- "We have playbooks." (Do they measurably reduce cost? Are they differentiated from competitor playbooks?)
- "Our team is efficient." (Efficient at what? Measured against what baseline?)

## Pushback prompts

- "Which cost, specifically, drops as we grow? What's the cost curve?"
- "What do we do faster or better at the 100th customer than at the 1st? Not generically — name the specific operational improvement."
- "Our eval suite — how many examples, how often run, what fraction of releases catches real bugs? Is this actually process power, or just a test folder?"
- "If a competitor hired 20 of our ex-employees, how much of our process advantage transfers? That fraction is what's in the people vs. the system."
- "What takes us 3 days that would take a brand-new competitor 3 months? That's process power."

## Validation checkpoint

- Quantify one unit cost's improvement with scale. *"CAC dropped from $X to $Y over the last 6 quarters as we doubled volume, because of Z."* If you can't quantify, it's a hypothesis.
- For claimed process power (evals, playbooks, quality systems), describe the asset specifically: how big, how old, how often used, what it catches.
- Identify at least one operational capability where we've been doing something for 12+ months that a fresh competitor couldn't match in 3 months even with our source code.

## Moat hypothesis format for this section

Scale economies: *"Our [specific unit cost] decreases by [measured %] per doubling of [volume variable]. This drives durable gross margin advantage over sub-scale competitors and raises the capital required for any would-be challenger to reach parity."*

Process power: *"We've accumulated [specific operational asset — eval suite, playbook library, quality system] over [duration], with [measured usage/impact]. A competitor could only match this with sustained investment over [years], not months, because [reason it can't be compressed]."*

## Research checkpoint prompts

- **Claude:** Review public writeups or engineering blogs from the category. Which companies talk about their eval infrastructure, quality systems, or process? Those are competitors to benchmark against.
- **User:** Pull CAC, implementation hours per customer, and support cost per customer over the last 4–6 quarters. Plot against customer count. Are unit costs actually dropping?
- **User:** Audit the eval suite specifically: count examples, age, coverage, false-positive rate on recent releases. If it's small or new, it's not yet process power — but it could be.
- **User:** For implementation especially, interview the implementation team: *"What do we do in week 1 with a new customer now that we didn't do six months ago? What made that possible?"*

## Tie-ins

- Process power around evals/quality is the operational layer that makes Section 6 data moats actually durable.
- Low implementation cost often unlocks Section 8 counter-positioning (incumbents can't match low CAC because of channel/services commitments).
- Scale economies in inference cost directly affect long-run pricing power and gross margin.
- Process power rarely forms a standalone moat — it reinforces other moats. Look for it as a *multiplier* in the scoring, not a standalone claim.
