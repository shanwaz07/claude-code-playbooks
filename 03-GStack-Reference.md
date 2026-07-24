# GStack — Framework Reference

**Repo:** [github.com/garrytan/gstack](https://github.com/garrytan/gstack)
**Author:** Garry Tan (CEO of Y Combinator, early Palantir engineer, co-founded Posterous)
**Stars:** 50k+ | **License:** MIT
**What it constrains:** The decision-making *perspective*

---

## Core Concept

GStack doesn't care about your development process or context window health. It governs **who makes what decision**. Each slash command maps to a specific professional role — CEO, engineering manager, senior designer, QA lead, release engineer.

## Installation (Claude Code)

```bash
# GStack is available as a Claude Code plugin
/plugin marketplace add garrytan/gstack
/plugin install gstack@gstack
```

**Note:** GStack skills are also available in Cowork mode.

## The 23+ Slash Commands (Skills)

### Thinking Phase
| Command | Role | What It Does |
|---------|------|-------------|
| `/office-hours` | YC Partner | Validates product ideas. Two modes: Startup (six forcing questions) and Builder (generative collaboration). Challenges premises, generates alternatives. |
| `/plan-ceo-review` | Founder/CEO | Rethinks the problem with founder taste. Finds the 10-star product inside every ticket. 10-section architectural review. |
| `/plan-eng-review` | Engineering Manager | Locks in technical architecture, data flow, edge cases, test plan, performance analysis. Produces diagrams. |
| `/plan-design-review` | Senior Designer | 80-item design audit across 10 categories. Letter grades. AI Slop score detection. Report only — never modifies code. |

### Building Phase
| Command | Role | What It Does |
|---------|------|-------------|
| `/design-consultation` | Design Partner | Builds complete design system from scratch. Competitor research, system proposal, HTML preview. |
| `/investigate` | Detective | Root cause analysis. Runs parallel agents across databases, logs, services. Consolidates findings. |

### Review Phase
| Command | Role | What It Does |
|---------|------|-------------|
| `/review` | Staff Engineer | Paranoid two-pass code review. SQL safety, race conditions, LLM trust boundaries, security. |
| `/qa` | QA Lead | Finds bugs and fixes them. Diff-aware, full systematic, quick smoke test, and regression modes. |
| `/qa-only` | QA Auditor | Report-only QA — same methodology as /qa but never modifies code. |
| `/qa-design-review` | Design Auditor + Fixer | 80-item design audit + fix loop with atomic commits. |

### Shipping Phase
| Command | Role | What It Does |
|---------|------|-------------|
| `/ship` | Release Engineer | Merges main, runs tests, bumps version, writes changelog, creates bisectable commits, opens PR. |
| `/document-release` | Technical Writer | Updates all docs to match what shipped. Analyzes diff, audits coverage, polishes CHANGELOG. |
| `/retro` | Engineering Manager | Data-driven retrospective using git history. Per-person praise and growth feedback. JSON snapshot for trends. |

## Five Key Design Principles

1. **Role Focus** — When operating as engineering manager, Claude ignores UI color feedback and focuses on architecture. As CEO, it asks about user problems before jumping to implementation.

2. **Data Orchestration** — Output from `/office-hours` feeds `/plan-ceo-review`, which feeds `/plan-eng-review`. Structured decision chain.

3. **Quality Tracking** — Review Readiness Dashboard shows which reviews ran, what's missing, and whether you're clear to ship.

4. **"Boil the Lake" Philosophy** — Lakes can be boiled (100% test coverage on one module). Oceans cannot (rewriting entire system from scratch). This principle is embedded in every skill.

5. **Cognitive Load Adaptation** — When multiple parallel conversations are detected, skills enter ELI16 mode, re-establishing full context.

## Recommended Workflow

```
/office-hours → /plan-ceo-review → /plan-eng-review → /plan-design-review → [Build] → /review → /qa → /ship → /document-release → /retro
```

**Gap:** The Build phase has no corresponding skill. Claude reverts to default mode until you manually run `/review`. This is where Superpowers (TDD) and GSD (context isolation) complement GStack.

## Practical Insights

Key points from the team discussion about GStack usage:

- **/investigate** can be run at any point to check issues. It runs parallel agents across databases, logs, and services to find root causes.
- During **execution phase**, there is no human intervention — it's fully automated. The planning phase is where all decisions are made.
- GStack's **planning skill** decides the approach at a high level (database query strategy, architectural choices) and rates alternative approaches.
- The **Ponytail-like code quality** check runs in the background with every LLM hook — a ladder of quality questions ensures output quality.
- Issues found during review are **automatically logged** to the task's folder structure (phase/task organization).
- Multiple agents can work in parallel on different tasks; issues are queued for the relevant task context.

## When to Use

- Founder-engineers wearing CEO, engineer, designer, and QA hats simultaneously
- Teams needing structured decision-making across product, engineering, and design
- When product thinking matters as much as code output
- Projects where you need multiple professional perspectives before building
