# GSD (Get Shit Done) — Framework Reference

**Repo:** [github.com/open-gsd/gsd-core](https://github.com/open-gsd/gsd-core) (moved from gsd-build/get-shit-done)
**Author:** Lex Christopherson (TÂCHES)
**Stars:** 64.8k | **License:** MIT
**What it constrains:** The execution *environment*

---

## Core Concept

Context rot — Claude's output quality degrades as the context window fills. Past 50% usage, quality drops. Past 70%, hallucinations spike. GSD solves this through total context isolation: each task gets a fresh Claude instance with a clean 200K token context window.

## Architecture

GSD v2 is a **TypeScript application** (not Markdown prompts). It controls the agent session at the TypeScript level:

- Clears context between tasks
- Injects relevant files per task
- Manages git branches
- Tracks costs and token usage
- Detects stuck loops
- Recovers from crashes

The main conversation only dispatches work — its context load stays at 30–40%.

## Installation

```bash
# GSD has moved to open-gsd/gsd-core
# Check the new repo for current installation instructions:
# https://github.com/open-gsd/gsd-core
```

**Note:** The original gsd-build/get-shit-done repo was archived on June 26, 2026.

## How It Works

1. **Spec-driven planning** — breaks features into atomic tasks
2. **Context isolation** — each task dispatches to a fresh Claude instance
3. **State persistence** — all project state persisted to disk as text files
4. **Atomic commits** — every commit is independently revertable
5. **Quality gates** — built-in detection for:
   - Schema drift (ORM changes without matching migrations)
   - Scope reduction (planner quietly dropping requirements)
   - Stuck loops (agent going in circles)

## When to Use

- Projects with 50+ files where context window pressure is real
- Long multi-hour development sessions
- When you need Claude to maintain first-hour quality into the third hour
- Large codebases where context management is the primary bottleneck

## Key Differentiator vs Superpowers

Superpowers constrains **how** AI writes code (process discipline).
GSD constrains the **conditions under which** AI writes code (environment quality).
They are theoretically stackable.

## Trade-offs

- v2 is a TypeScript application, not just prompts — adds integration complexity
- Requires understanding of context management concepts
- More operational overhead than prompt-only frameworks
- Original repo archived; now maintained under open-gsd organization
