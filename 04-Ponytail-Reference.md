# Ponytail — Framework Reference

**Repo:** [github.com/DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)
**Author:** Dietrich Gebert
**Stars:** 595 | **License:** MIT
**What it constrains:** Code *volume* — radical minimalism

---

## Core Concept

"The best code is the code you never wrote." Ponytail makes your AI agent think like the laziest senior developer in the room. Before writing code, the agent stops at the first rung of a decision ladder that holds.

## The Decision Ladder

```
1. Does this need to exist?   → no: skip it (YAGNI)
2. Stdlib does it?            → use it
3. Native platform feature?   → use it
4. Installed dependency?      → use it
5. One line?                  → one line
6. Only then: the minimum that works
```

**Not negligent:** Trust-boundary validation, data-loss handling, security, and accessibility are never cut.

## Installation (Claude Code)

```bash
/plugin marketplace add DietrichGebert/ponytail
/plugin install ponytail@ponytail
```

Also supports: Cursor, Windsurf, Cline, Copilot, Aider, Kiro (copy matching rules file from repo).

## Commands

| Command | What It Does |
|---------|-------------|
| `/ponytail-review` | Finds what to delete in your diff |
| `/ponytail ultra` | Maximum minimalism — for when the codebase has wronged you personally |
| `/ponytail-help` | Explains available commands |

## Before/After Example

**Without Ponytail:** Agent installs flatpickr, writes a wrapper component, adds a stylesheet, starts a timezone discussion.

**With Ponytail:**
```html
<!-- ponytail: browser has one -->
<input type="date">
```

## Benchmark Results

Six tasks tested against no-skill baseline and Caveman:

| Metric | No Skill | Caveman | Ponytail |
|--------|----------|---------|----------|
| Total lines of code | 3,629 | 1,440 | 490 |
| Token usage | baseline | -47% | -47% |
| Speed | baseline | 2x | 3x |

All three pass the same adversarial security and concurrency probes.

When a surprise feature request hit: Ponytail extended in 96 changed lines. Caveman needed 413. No-skill agent needed 1,115.

Every shortcut Ponytail takes is marked in code with a `ponytail:` comment naming its upgrade path.

## When to Use

- When you want minimal, maintainable code
- When fighting code bloat and unnecessary dependencies
- When "the simplest thing that works" is the goal
- Pairs well with any other framework — it's a code philosophy, not a workflow

## Design Philosophy

- Zero configuration
- Lazy, not negligent
- Security/accessibility are never shortcuts
- Every deletion is an upgrade path documented in code
