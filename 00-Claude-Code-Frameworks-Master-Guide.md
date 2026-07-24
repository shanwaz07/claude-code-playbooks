# Claude Code Frameworks — Master Guide

---

## What Problem Do These Frameworks Solve?

Raw Claude Code is fast but unreliable. It skips tests, builds messy architecture, and buries security issues. The model's capability isn't the bottleneck — **discipline is**. These six frameworks each constrain a different dimension of agent behavior to produce reliable, production-quality output.

## The Framework Landscape

| Framework | Stars | Constrains | Install Method |
|-----------|-------|-----------|----------------|
| **Superpowers** | 260k | Development process | `/plugin install superpowers@claude-plugins-official` |
| **GSD** | 64.8k | Execution environment | TypeScript app — see [open-gsd/gsd-core](https://github.com/open-gsd/gsd-core) |
| **GStack** | 50k+ | Decision-making perspective | `/plugin marketplace add garrytan/gstack` |
| **Caveman** | 90.5k | Token verbosity | `claude plugin marketplace add JuliusBrussee/caveman` |
| **Ponytail** | 595 | Code volume | `/plugin marketplace add DietrichGebert/ponytail` |
| **Everything Claude Code** | — | (Resource directory) | Browse at [github.com/affaan-m/everything-claude-code](https://github.com/affaan-m/everything-claude-code) |

## Quick-Start: Installation Commands

Run these in Claude Code CLI to install all plugin-based frameworks:

```bash
# 1. Superpowers (process discipline)
/plugin install superpowers@claude-plugins-official

# 2. GStack (role governance)  
/plugin marketplace add garrytan/gstack
/plugin install gstack@gstack

# 3. Caveman (token optimization)
claude plugin marketplace add JuliusBrussee/caveman
claude plugin install caveman@caveman

# 4. Ponytail (code minimalism)
/plugin marketplace add DietrichGebert/ponytail
/plugin install ponytail@ponytail
```

GSD requires separate setup as a TypeScript application — see its repo for instructions.

---

## How Each Framework Works

### 1. Superpowers — Process Discipline

**The seven-phase pipeline:**

```
Brainstorm → Spec → Plan → TDD → Subagent Dev → Review → Finalize
```

The critical design choice: **mandatory test-driven development**. It doesn't suggest testing — it deletes code written before tests exist and forces a restart from the test. Two-hour autonomous coding sessions without deviation are common.

**Practical usage pattern:**
1. Start a new feature conversation
2. Superpowers automatically activates brainstorming
3. Answer its clarifying questions until design is approved
4. Say "go" — it launches subagent-driven development
5. Each task gets dispatched, reviewed (spec compliance then code quality), and committed
6. At completion, choose: merge, PR, keep branch, or discard

### 2. GSD — Context Isolation

**The context rot problem:** Claude's output quality drops past 50% context usage. Past 70%, hallucinations spike.

**GSD's solution:** Total context isolation. Each task gets a fresh 200K token context window. Main conversation stays at 30–40% load. All state persists to disk.

**Practical usage pattern:**
1. Define the feature/spec
2. GSD breaks it into atomic tasks
3. Each task dispatches to a fresh Claude instance
4. Quality gates catch schema drift and scope reduction
5. Every commit is atomic and independently revertable
6. New sessions pick up where the last one left off via disk-persisted state

### 3. GStack — Role Governance

**The structured workflow:**

```
Think:  /office-hours → /plan-ceo-review → /plan-eng-review → /plan-design-review
Build:  [Manual — this is the gap where Superpowers/GSD complement GStack]
Review: /review → /qa
Ship:   /ship → /document-release → /retro
```

**Key operational insights:**

- Use `/investigate` at any point to run parallel agents across databases, logs, and services for root cause analysis
- During execution phase, there is no human intervention — all decisions are made in the planning phase
- GStack's engineering planner decides approach at a high level and rates alternatives
- Issues found during review are automatically logged to the task's folder structure
- The code quality check runs in the background with every LLM hook — a ladder of quality questions
- Multiple agents can work in parallel on different tasks via git worktrees

**Parallel development with worktrees:**
```bash
git worktree add ../feature-auth feature-auth
claude -w ../feature-auth
```

### 4. Caveman — Token Optimization

**What it does:** Compresses Claude's output by 65% without losing technical accuracy. Code, commands, and errors remain byte-for-byte exact.

**Practical usage pattern:**
1. Install once — active every session automatically
2. Type `/caveman` to activate or switch levels (lite/full/ultra/wenyan)
3. Use `/caveman-compress CLAUDE.md` to permanently shrink your project's memory file (~46% input token savings on every future session)
4. Use `/caveman-stats` to track lifetime savings
5. Say "normal mode" to temporarily disable

### 5. Ponytail — Code Minimalism

**The decision ladder before writing any code:**
1. Does this need to exist? → skip it
2. Stdlib does it? → use it
3. Native platform feature? → use it
4. Installed dependency? → use it
5. One line? → one line
6. Only then: minimum that works

**Practical usage:** Just install it. It runs automatically. Use `/ponytail-review` to find what to delete in existing code. Use `/ponytail ultra` for maximum minimalism.

---

## Framework Composition Strategy

These frameworks constrain **non-overlapping dimensions**, so they can be layered:

| Dimension | Framework | Compatible With |
|-----------|-----------|----------------|
| Process | Superpowers | All others |
| Environment | GSD | All others |
| Perspective | GStack | All others |
| Output format | Caveman | All others |
| Code philosophy | Ponytail | All others |

### Recommended Combinations

**For a solo developer building a product:**
GStack (thinking + review) + Superpowers (TDD during build) + Caveman (token savings)

**For a team working on a large codebase:**
GStack (planning + review + shipping) + GSD (context isolation for complex features) + Caveman (token savings)

**For rapid prototyping:**
Ponytail (minimal code) + Caveman (fast responses) + GStack's `/office-hours` (idea validation)

**For maximum code quality:**
Superpowers (mandatory TDD) + GStack's `/review` (paranoid code review) + Ponytail (minimal surface area)

### Known Integration Friction

- Superpowers' interactive Q&A prompts during build phase can block Claude Code's input stream
- GSD v2 is a TypeScript application, not prompts — adds integration complexity with plugin-based frameworks
- Running all frameworks simultaneously carries management overhead; start with one, add a second after two weeks

---

## Decision Guide: Which Framework First?

| Your Pain Point | Start With |
|----------------|-----------|
| Code ships without tests | **Superpowers** |
| Quality degrades on long sessions (50+ files) | **GSD** |
| Building the wrong thing / no product thinking | **GStack** (`/office-hours`, `/plan-ceo-review`) |
| Hitting daily token limits | **Caveman** |
| Too many dependencies, bloated code | **Ponytail** |
| Don't know where to start | **Everything Claude Code** (browse the directory) |

---

## GStack Deep Dive — Operational Notes

Key points on how GStack behaves in real-world usage:

**On the `/investigate` command:**
> "You can run at any point of time... slash investigate. This is the issue which I found. Can you check it out? It will completely lay out the root cause, run parallel agents to wherever it needs to check."

**On execution automation:**
> "After the planning phase, there is no intervention from human, unless it is completely concluded. It gives you multiple different approaches and tells you the rating of the approaches."

**On code quality hooks:**
> "By default it runs in the background to check code quality with every hook of LLM; it works, it goes through a ladder of questions."

**On parallel agent issue tracking:**
> "You have 10 agents, every agent completes the first task and switches to the other task. Issues are automatically logged to the folder structure — phase one, task one issues."

**On database/query planning:**
> "The queries were written by Claude only. I provided my access to Mongo and all the databases, and I provided that these particular tables are the ones which will be required as a reference."

---

## Sources

- [Medium: Superpowers, GSD, and GStack comparison](https://medium.com/@tentenco/superpowers-gsd-and-gstack-what-each-claude-code-framework-actually-constrains-12a1560960ad)
- [GitHub: obra/superpowers](https://github.com/obra/superpowers)
- [GitHub: open-gsd/gsd-core](https://github.com/open-gsd/gsd-core) (moved from gsd-build/get-shit-done)
- [GitHub: garrytan/gstack](https://github.com/garrytan/gstack)
- [GitHub: DietrichGebert/ponytail](https://github.com/dietrichgebert/ponytail)
- [GitHub: JuliusBrussee/caveman](https://github.com/juliusbrussee/caveman)
- [GitHub: affaan-m/everything-claude-code](https://github.com/affaan-m/everything-claude-code)
