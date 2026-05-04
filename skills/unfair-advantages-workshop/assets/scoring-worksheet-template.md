# Scoring worksheet template (.xlsx)

Produced at the start of Session 2. Use the `xlsx` skill. Name it `<prefix>_scoring.xlsx`.

## Workbook structure

### Sheet 1: "Scoring"

Columns (left to right):

| Column | Header | Type | Notes |
|---|---|---|---|
| A | # | integer | Auto-incrementing 1..N |
| B | Hypothesis | text (wrap) | One sentence in the section's hypothesis format |
| C | Source section | text | e.g., "§3 Context" |
| D | Mechanism (why hard to copy) | text (wrap) | One sentence |
| E | Evidence status | dropdown: `real`, `aspirational`, `unknown`, `dead` | From the section worksheet; updated after research |
| F | Customer value (1–5) | integer | See scoring rubric |
| G | Hard-to-copy (1–5) | integer | |
| H | Compounding (1–5) | integer | |
| I | Speed to prove (1–5) | integer | |
| J | Mean score | formula `=AVERAGE(F:I)` per row | Composite |
| K | Passes final filter? | dropdown: `yes`, `no`, `rewrite` | Filled during Session 2 final filter pass |
| L | Notes | text (wrap) | Optional — why scored this way, disagreement in group mode, etc. |

Apply conditional formatting to columns F–I so scores of 5 are green, 1 are red, 2–4 a gradient in between. Conditional-format column J to highlight composites ≥4.0.

Sort order: default by column J descending (highest composite at top), but preserve ability to sort by hard-to-copy (G) or compounding (H) alone — those dimensions matter more than the mean for picking the final 2–3.

Freeze pane at row 2, column C, so the hypothesis and mechanism stay visible while scrolling through scores.

### Sheet 2: "Rubric"

Static reference — paste the content of `references/scoring-rubric.md` into this sheet formatted as a readable table (dimension, score, meaning). This lets the user reference the rubric without leaving the workbook.

### Sheet 3: "Final picks"

A small tab with the top 2–3 hypotheses and room for extended reasoning. Columns:

- Rank (1, 2, 3)
- Hypothesis (text, wrap)
- Composite score
- Why this one (2–3 sentences)
- What we'll invest in next quarter to deepen it
- What would kill it (failure modes)

This sheet becomes the direct input to the final readout doc.

### Sheet 4 (optional, group mode): "Individual scores"

If running in group mode with multiple team members scoring independently, create one column block per person (4 columns each: their customer value, hard-to-copy, compounding, speed-to-prove). Compute spread (max − min) per dimension per hypothesis in a summary. High-spread scores indicate team disagreement worth digging into.

## Formatting notes

- Use readable column widths — hypothesis column should be wide enough to show a full sentence without wrapping excessively.
- Header row: bold, mid-gray background.
- Number formatting: whole integers for scores, one decimal for the mean.
- Keep the workbook simple. Over-styling slows load and clutters the signal.

## When to produce

Start of Session 2. Pre-fill sheet 1 from the moat hypothesis log (consolidated from section worksheets). User and Claude fill in scores together during the session. Sheet 3 gets filled at the end of Session 2 after the final filter pass.

Share the computer:// link at the start of Session 2 so the user can open it and score in real time.
