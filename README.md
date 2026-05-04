# botsdown-skills

A collection of installable agent skills — primarily for [Claude Code](https://claude.com/claude-code) and other Claude-based agents — that you can drop into your local agent setup.

Each skill in `skills/` is a self-contained directory with a `SKILL.md` (the instructions the agent loads) plus optional `references/` (deeper material the agent pulls in on demand) and `assets/` (templates and other static resources).

## Skills in this repo

| Skill | What it does |
|---|---|
| [`unfair-advantages-workshop`](skills/unfair-advantages-workshop/) | Facilitates a structured moat / defensibility workshop for a founder or leadership team across 12 dimensions of competitive edge. Produces per-section worksheets, a scoring spreadsheet, and a final scored readout. |

## Installing a skill

A skill is just a folder. To install one, copy it into a directory the agent scans for skills.

### Claude Code (per-project)

Drop the skill folder into your project's `.claude/skills/`:

```bash
mkdir -p .claude/skills
cp -R skills/unfair-advantages-workshop .claude/skills/
```

Restart Claude Code (or start a new session) and the skill becomes available. You can invoke it explicitly via `/unfair-advantages-workshop` or it will trigger automatically when you ask about your moat / unfair advantages / defensibility.

### Claude Code (user-wide)

To make a skill available across every project on your machine, copy it to `~/.claude/skills/` instead:

```bash
mkdir -p ~/.claude/skills
cp -R skills/unfair-advantages-workshop ~/.claude/skills/
```

### Claude.ai / desktop / mobile

Skills can also be loaded into Claude.ai's Skills system. Open Settings → Skills → "Add skill" and either:
- Upload the skill folder as a `.zip`, or
- Paste the contents of `SKILL.md` and attach the `references/` and `assets/` files.

## Anatomy of a skill

```
skills/<skill-name>/
├── SKILL.md          ← required. YAML frontmatter (name, description) + body
├── references/       ← optional. Files the agent reads on demand for deeper context
└── assets/           ← optional. Templates, sample data, static resources
```

The frontmatter `description` is what the agent uses to decide whether to invoke the skill, so it should be specific about both what the skill does and when it should trigger. See [`skills/unfair-advantages-workshop/SKILL.md`](skills/unfair-advantages-workshop/SKILL.md) for a working example.

## Contributing a new skill

1. Create a new directory under `skills/`.
2. Write a `SKILL.md` with frontmatter (`name`, `description`) and a body that tells the agent how to run the skill.
3. Add `references/` files for material the agent should only load when needed (long question banks, scoring rubrics, edge-case playbooks).
4. Add `assets/` for templates or other static resources the skill produces or references.
5. Add a row to the table above and open a PR.

## License

MIT. See [LICENSE](LICENSE).
