# Superpowers — Framework Reference

**Repo:** [github.com/obra/superpowers](https://github.com/obra/superpowers)
**Author:** Jesse Vincent (creator of Request Tracker, former Perl 5 pumpking, Keyboardio co-founder)
**Stars:** 260k+ | **License:** MIT
**What it constrains:** The development *process*

---

## Core Concept

AI doesn't lack ability — it lacks structure. Superpowers imposes a strict seven-phase software development methodology so Claude doesn't skip tests, ignore specs, or build messy architecture.

## Installation (Claude Code)

```bash
# Official Anthropic marketplace (recommended)
/plugin install superpowers@claude-plugins-official

# Superpowers marketplace (includes related plugins)
/plugin marketplace add obra/superpowers-marketplace
/plugin install superpowers@superpowers-marketplace
```

Also works with: Cursor, Codex, OpenCode, Gemini CLI, Kimi Code, GitHub Copilot CLI, Antigravity, Pi.

## The Seven-Phase Pipeline

| Phase | What Happens |
|-------|-------------|
| **1. Brainstorming** | Agent asks clarifying questions before writing code. Refines rough ideas, explores alternatives, presents design in digestible sections. Saves design document. |
| **2. Git Worktrees** | Creates isolated workspace on a new branch. Runs project setup, verifies clean test baseline. |
| **3. Writing Plans** | Breaks work into 2–5 minute tasks. Each task has exact file paths, complete code snippets, verification steps. |
| **4. Subagent-Driven Development** | Dispatches fresh subagent per task. Two-stage review: spec compliance first, then code quality. |
| **5. Test-Driven Development** | Enforces RED-GREEN-REFACTOR. Write failing test → watch it fail → write minimal code → watch it pass → commit. **Deletes code written before tests exist.** |
| **6. Code Review** | Reviews against plan between tasks. Reports issues by severity. Critical issues block progress. |
| **7. Finishing** | Verifies all tests pass. Presents options: merge, PR, keep branch, or discard. Cleans up worktree. |

## Key Skills Library

**Testing:** `test-driven-development` (RED-GREEN-REFACTOR with anti-patterns reference)

**Debugging:** `systematic-debugging` (4-phase root cause process), `verification-before-completion`

**Collaboration:** `brainstorming`, `writing-plans`, `executing-plans`, `dispatching-parallel-agents`, `subagent-driven-development`, `requesting-code-review`, `receiving-code-review`, `using-git-worktrees`, `finishing-a-development-branch`

**Meta:** `writing-skills` (create new skills), `using-superpowers` (intro to the system)

## When to Use

- Solo developer needing engineering discipline
- Projects that need mandatory TDD and structured reviews
- Long autonomous coding sessions (2+ hours without deviation)
- When code quality and test coverage are non-negotiable

## Design Philosophy

- Test-Driven Development — always
- Systematic over ad-hoc
- Complexity reduction — simplicity as primary goal
- Evidence over claims — verify before declaring success
- YAGNI (You Aren't Gonna Need It)
- DRY (Don't Repeat Yourself)

## Real-World Results

The chardet library shipped v7.0.0 using Superpowers: 41x faster performance, accuracy from 94.5% → 96.8%.

## Trade-offs

- Build speed takes a hit (test-first workflows consume more tokens and time)
- Interactive Q&A prompts during build phase can block Claude Code's input stream
- Best for projects where quality > speed
