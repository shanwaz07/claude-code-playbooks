# Caveman — Framework Reference

**Repo:** [github.com/JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)
**Author:** Julius Brussee
**Stars:** 90.5k | **License:** MIT
**What it constrains:** Token *verbosity* — output compression

---

## Core Concept

"Why use many token when few token do trick." Caveman makes your AI agent drop filler and answer in tight, compressed language while keeping code, commands, and errors byte-for-byte exact. Average 65% fewer output tokens.

## Installation (Claude Code)

```bash
# Marketplace install
claude plugin marketplace add JuliusBrussee/caveman
claude plugin install caveman@caveman

# Universal installer (detects all agents on machine)
curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/main/install.sh | bash
```

Also supports: Codex, Gemini CLI, Cursor, Windsurf, Cline, Copilot, and 30+ others.

## Compression Levels

Switch anytime with `/caveman <level>`. Level sticks for the session.

| Level | Example Output |
|-------|---------------|
| *normal agent* | "You should wrap the object in `useMemo`, since a new reference is created on every render." |
| `lite` | "Wrap object in `useMemo`. New ref created every render." |
| `full` *(default)* | "New ref each render. Wrap object in `useMemo`." |
| `ultra` | "New ref/render. `useMemo` it." |
| `wenyan` | Classical Chinese — packs the most meaning per token |

## Commands

| Command | What It Does |
|---------|-------------|
| `/caveman [lite\|full\|ultra\|wenyan]` | Set compression level for session |
| `/caveman-commit` | Conventional Commits, ≤50-char subject |
| `/caveman-review` | One-line PR comments: `L42: bug: user null. Add guard.` |
| `/caveman-stats` | Real session token usage, lifetime savings in USD |
| `/caveman-compress <file>` | Rewrite a memory file into caveman-speak (~46% input token reduction forever) |

## Benchmark Results

Average **65% output token reduction** across 10 prompts:

| Task | Normal Tokens | Caveman Tokens | Saved |
|------|--------------|----------------|-------|
| Explain React re-render bug | 1,180 | 159 | 87% |
| Fix auth middleware | 704 | 121 | 83% |
| PostgreSQL connection pool | 2,347 | 380 | 84% |
| Docker multi-stage build | 1,042 | 290 | 72% |
| **Average** | **1,214** | **294** | **65%** |

### Honest Numbers

Caveman only shrinks **output** tokens. Input and reasoning tokens are untouched. The skill itself adds ~1–1.5k input tokens per turn. Whole-session savings run smaller than the output number. The primary win is **readability and speed**; cost savings are the bonus.

Research backing: A March 2026 paper found that constraining large models to brief answers **improved accuracy by ~26 points** on some benchmarks.

## Ecosystem

| Tool | What It Shrinks |
|------|----------------|
| **caveman** (this) | What the agent says |
| **caveman-code** | The whole agent end-to-end |
| **cavemem** | What the agent remembers across sessions |
| **cavekit** | The build loop — spec-driven |
| **cavegemma** | Compression baked into model weights (Gemma fine-tune) |

## When to Use

- When hitting token/cost limits on daily usage
- When agent verbosity is slowing you down
- When you want faster, more scannable responses
- Stacks with any other framework — it's an output format, not a workflow
- Use `/caveman-compress` on CLAUDE.md to save input tokens permanently

## Privacy

Zero telemetry. No analytics, no accounts, no backend. After install, zero network calls.
