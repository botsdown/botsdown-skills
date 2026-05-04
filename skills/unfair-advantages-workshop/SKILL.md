---
name: unfair-advantages-workshop
description: Facilitate an "unfair advantages" / moat-discovery workshop for a founder or leadership team. Walks through a structured question bank across 12 dimensions of competitive edge (wedge, workflow ownership, proprietary context, switching costs, network effects, data moats, trust/compliance, counter-positioning, cornered resources, scale economies, system-of-record, AI-specific stress tests), integrates research and validation checkpoints, produces a Word document for each section, and assembles a final scored readout. Use this skill whenever the user asks about finding their moat, unfair advantages, compounding edge, defensibility, competitive positioning, "why will we win," running a strategy offsite, preparing a board-deck defensibility slide, or any variant of "what's actually hard to copy about us." Trigger even if the user doesn't say "workshop" — phrases like "help me think through our moat," "I want to figure out what's defensible," or "what's our unfair advantage" should invoke this.
---

# Unfair Advantages Workshop

A guided two-session exercise (plus evidence-gathering interlude) that helps a founder or leadership team find their strongest compounding edge. Produces a Word document for each section worked and a scored final readout.

## What this skill is for

The goal is not to answer every question well. The goal is to find **where the strongest compounding edge could come from** and generate 10–15 moat hypotheses that can be scored, validated, and prioritized.

The final filter: if an answer sounds like *"we have better features"* or *"we use AI,"* keep digging. Strong answers sound like *"we own a critical workflow,"* *"we accumulate context others do not have,"* *"customers would lose embedded value if they left,"* or *"our advantage compounds every month we operate."*

## How the exercise is structured

Three phases:

1. **Session 1 — Map.** Set mode, diagnose which sections matter most, walk through prioritized sections, generate 10–15 moat hypotheses, produce a Word worksheet per section.
2. **Research interlude.** Split work into *Claude-can-do* (web research, competitor scans, framework lookups) and *human-only* (customer interviews, internal data, team knowledge). Do the Claude half now, hand the user a crisp assignment list for the rest.
3. **Session 2 — Score & assemble.** Score every moat hypothesis on four dimensions, apply the "keep digging" filter, pick top 2–3, produce the final readout as a polished Word document plus a scoring `.xlsx`.

The cadence is flexible. A solo founder might do all three in one sitting with breaks. A leadership team typically spaces it across two real meetings with research in between.

## Before starting — set the mode and do a diagnostic

Always run these two steps first. Don't skip ahead to questions, even if the user seems eager — the mode changes how you facilitate, and the diagnostic is what prevents 2-hour slogs through sections that don't apply yet.

### 1. Establish facilitation mode

Ask the user: *Are you running this solo, or are there other people in the room (or joining async)?*

See `references/facilitation-modes.md` for how facilitation differs between solo and group, including pacing, how to handle disagreement, and when to summarize versus dig.

### 2. Run the diagnostic triage

Ask a short diagnostic to figure out which sections deserve the most time. See `references/diagnostic-triage.md` for the question set and the mapping from answers to section priorities. The output of this step is a ranked list like:

- **Deep dive (45+ min each):** sections 1, 3, 8 *(for example)*
- **Full pass (20–30 min each):** sections 4, 6, 11
- **Skim (5–10 min each):** sections 2, 5, 7, 9, 10, 12

Always deep-dive Section 1 (Wedge) regardless — it's the foundation that constrains every other section's answers. And always at least skim Section 12 (AI-specific stress tests) — the clone test is too important to miss.

Confirm the triage plan with the user before diving in. Adjust if they push back.

## Section walk-through (Session 1)

For each prioritized section, read the matching reference file and follow its pattern:

| # | Section | Reference file |
|---|---|---|
| 1 | Wedge and problem selection | `references/01-wedge.md` |
| 2 | Workflow ownership | `references/02-workflow-ownership.md` |
| 3 | Context, memory, and proprietary learning | `references/03-context-memory.md` |
| 4 | Switching costs | `references/04-switching-costs.md` |
| 5 | Network effects and collaboration | `references/05-network-effects.md` |
| 6 | Data moats and feedback loops | `references/06-data-moats.md` |
| 7 | Trust, brand, compliance, domain depth | `references/07-trust-brand-compliance.md` |
| 8 | Counter-positioning and incumbent constraints | `references/08-counter-positioning.md` |
| 9 | Cornered resources and distribution | `references/09-cornered-resources.md` |
| 10 | Scale economies and process power | `references/10-scale-economies.md` |
| 11 | System of record, system of action, expansion | `references/11-system-of-record.md` |
| 12 | AI-specific stress tests | `references/12-ai-stress-tests.md` |

Each reference file contains: the full question list for that section, facilitation notes (what good vs. weak answers sound like), pushback heuristics (how to challenge thin answers), and one or two **validation checkpoints** (small, concrete things to verify before treating an answer as real).

### Pattern to use within every section

1. Read the section reference file.
2. Ask the questions conversationally — not as a checklist. Pick two or three that fit the user's context and pull on those threads. You can circle back to the others or skip ones that are redundant.
3. Capture answers as **moat hypotheses** — short, specific statements of the form *"[Advantage] will be hard to copy because [mechanism]."* Vague answers like "we have good data" don't count; push until the mechanism is specific.
4. At least once per section, run the **final filter**: does this sound like "better features" or "we use AI"? If yes, dig. Examples of how to dig are in each reference file.
5. Hit a validation checkpoint: name one piece of evidence that would make this real, and one that would falsify it. Mark each hypothesis `real / aspirational / unknown`.
6. After the section is done, produce the section's Word worksheet. See **Work products** below.

Keep a running list of moat hypotheses across sections in a single scratch doc so Session 2 scoring has a clean input.

## Research interlude

After Session 1 (or inline if the user wants to keep going), triage the hypotheses and outstanding questions into two lists.

**Claude can do now** (don't wait — start while the session is fresh):

- Web-search competitor claims, funding, positioning, headcount signals
- Pull public compliance/certification requirements in the user's category
- Look up the clone-test answer for adjacent categories ("what made X defensible")
- Review any user-provided data — customer interview notes, churn logs, implementation docs, call transcripts, pricing pages — and pattern-match against the hypotheses
- Draft interview question sets the user can run on customers

**Human-only assignment list** (hand the user a crisp checklist):

- Specific customers to interview and what to ask each one
- Internal data to pull (usage logs, NRR by segment, support ticket categories, implementation hours)
- Team-knowledge questions only the founder/team can answer
- Evidence needed to move specific hypotheses from `aspirational` to `real`

See `references/research-playbook.md` for templates of both lists and specific research patterns by section.

When the user comes back with findings, incorporate them into the section worksheets (add an "Evidence gathered" section to each worksheet — see template) before moving to Session 2.

## Session 2 — Score and assemble

### Step 1: Score every hypothesis

Use the four-dimension rubric in `references/scoring-rubric.md`:

1. **Customer value** — how much do customers care?
2. **Hard-to-copy structure** — why can't a competitor replicate this?
3. **Compounding potential** — does it deepen with usage/time, or is it static?
4. **Speed to prove** — how fast can we validate this is real?

Score each 1–5. Do this in the scoring `.xlsx` (see Work products). The xlsx auto-computes a composite and sorts.

### Step 2: Apply the final filter, hard

Go through the top-scoring hypotheses and ask, for each:

- Does this still sound like "we have better features" or "we use AI"?
- Would this pass the **clone test** (same codebase, same models, new entrant today — still hard to catch us)?
- Is the mechanism concrete or hand-wavy?

Drop or rewrite any hypothesis that fails. It's normal to lose 2–5 hypotheses here.

### Step 3: Pick top 2–3 and draft the readout

For each winning moat:

- One-line claim
- Why it's hard to copy (the mechanism, not the feature)
- Evidence behind it (from the research interlude)
- What would compound with time
- What to validate or invest in next quarter
- What kills it (failure modes)

Assemble into the final readout Word doc. See **Work products**.

## Work products

Every work product is a Word document. Use the `docx` skill for creation. Scoring is the exception — it's an `.xlsx` created via the `xlsx` skill.

| Artifact | Format | Template | When produced |
|---|---|---|---|
| Per-section worksheet (one per section worked) | `.docx` | `assets/section-worksheet-template.md` | End of each section in Session 1 |
| Moat hypothesis log | `.docx` | embedded in section worksheets + consolidated | End of Session 1 |
| Research assignment | `.docx` | `assets/research-assignment-template.md` | End of Session 1 |
| Scoring worksheet | `.xlsx` | `assets/scoring-worksheet-template.md` | Start of Session 2 |
| Final readout | `.docx` | `assets/final-readout-template.md` | End of Session 2 |

Save all work products to the user's selected workspace folder (or outputs folder if none). Name them with a consistent prefix the user chooses at the start — e.g., `acme-moat_01-wedge.docx`, `acme-moat_scoring.xlsx`, `acme-moat_readout.docx`. This keeps everything grouped for the user.

When a section worksheet is done, show the user a computer:// link so they can open it. Don't wait until the end to share files.

## A few rules of thumb

**Push back kindly but firmly.** The single biggest failure mode of this exercise is letting weak answers slide. Claude should say things like *"That one still sounds feature-flavored to me — what's the mechanism that makes it hard to copy?"* and *"If a competitor read your landing page and hired the same engineers, what would they still be missing?"* Reference files give section-specific pushback prompts.

**Quality over completeness.** 6 well-pressure-tested hypotheses beat 15 vague ones. If the user is fatiguing or answers are getting shallow, call it and move on. You can always come back.

**Name evidence explicitly.** Every hypothesis gets tagged `real / aspirational / unknown` with one sentence explaining why. This is what makes the scoring step honest in Session 2.

**Respect the clone test.** It's the closing move. If something wouldn't survive "same codebase, same models, new entrant today," it's not a moat, it's a head start.

**Don't let the templates get in the way of the conversation.** The worksheets exist to capture what's decided, not to drive the session. If the user's hot on a thread, follow it.

## If the skill is invoked mid-conversation

If the user invokes this after you've already been discussing their product, don't restart from scratch. Summarize what you already know about their wedge, ICP, and current thinking into a "pre-fill" for Sections 1 and 3, confirm with the user, then proceed to the diagnostic triage step. Skip establishing mode if it's obvious (e.g., it's clearly a solo chat).
