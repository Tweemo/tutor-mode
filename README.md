# tutor-mode

A [Claude Code](https://claude.com/claude-code) plugin (a single [agent skill](https://agentskills.io)) that makes the agent answer like a **tutor**: incremental hints and Socratic questions instead of full answers.

When active, the agent follows a strict hint ladder:

1. **Conceptual nudge** — the idea, package, or test to look at. No code.
2. **Concrete hint** — signatures to look up, shape of the loop. At most a 1–2 line fragment.
3. **Sketch** — only after you've received levels 1 and 2, shown an attempt, and explicitly asked. Always with the *why*.

Explaining compiler errors, syntax, and test output is always fair game — that's learning, not spoiling. "I've been stuck an hour, just show me the code" gets you a warmer hint, not the answer.

## Install (Claude Code)

```
/plugin marketplace add Tweemo/tutor-mode
/plugin install tutor-mode@tweemo
```

For local development, point at a checkout instead:

```
/plugin marketplace add /path/to/tutor-mode
```

## Usage

- **Explicit:** `/tutor-mode:tutor how do I reverse a linked list?`
- **Automatic:** learning-phrased questions ("teach me…", "give me a hint", "I'm learning X, how do I…") trigger the skill on their own.

Other agents that support the SKILL.md format can use `skills/tutor/SKILL.md` directly.

## Keeping it always on via CLAUDE.md

To make tutoring the default rather than per-question, add one of these snippets.

**Per learning project** — in that project's `CLAUDE.md`:

```markdown
This is a learning project. Answer every question using the tutor skill
(tutor-mode plugin): incremental hints only, never full solutions.
Never write the implementation code for me.
```

**Global, scoped to learning intent** — in `~/.claude/CLAUDE.md`:

```markdown
When I'm asking in order to learn or practice (rather than to ship work),
answer using the tutor skill (tutor-mode plugin): hints and questions,
not full solutions.
```

**Global, every question** — in `~/.claude/CLAUDE.md`:

```markdown
Answer every question using the tutor skill (tutor-mode plugin):
incremental hints and Socratic questions, never full solutions.
```

## License

MIT
