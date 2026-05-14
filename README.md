# claude-task-planner

> **Plan-before-code workflow for Claude Code.** Asks PM-friendly clarifying questions, leverages official PM/engineering plugins under the hood, and produces a robot-readable PRD ready for downstream automation.

`/task-planner:plan` is the single command. Drive a clarification loop with Claude, get a structured PRD in `docs/prds/`, ready for review or for automated downstream agents to act on.

## What it does

- **Triages** task complexity (small / medium / large) with a single confirmation question
- **Reads project context** — `CLAUDE.md`, rules, existing patterns
- **Spawns subagents** (`feature-dev`'s `code-explorer` and `code-architect`) for codebase recon and architecture design on non-trivial tasks
- **Asks PM-friendly questions** by default (goal / scope / constraints / references / edge cases); optional technical-depth follow-up
- **Adapts** — fewer questions for small tasks, as many as needed for complex ones
- **Supports multimodal input** — screenshots, Figma/Notion links, attached files
- **Produces a structured PRD** — YAML frontmatter, numbered acceptance criteria, Gherkin blocks (when project supports it), affected-files section, ADR reference if applicable
- **Approval gate** — PRD lifecycles through `Pending → Approved`
- **Doesn't touch code** — PRD-only by design

The output is *robot-readable* so a future automated agent can read the PRD and act on it (open a PR, generate tests, etc.).

## Requirements

- **Claude Code v2.1.110+** (for plugin dependency resolution)
- Three plugin dependencies, auto-installed:
  - `product-management` (from `knowledge-work-plugins` marketplace)
  - `feature-dev` (from `claude-plugins-official` marketplace)
  - `engineering` (from `knowledge-work-plugins` marketplace)

You need both source marketplaces added before installing this plugin:

```sh
claude plugin marketplace add anthropics/claude-plugins-official
claude plugin marketplace add anthropics/knowledge-work-plugins
```

## Install

### Plugin marketplace (when published)

```sh
/plugin install task-planner
```

### Local install for development or testing

```sh
git clone https://github.com/petarjakopec/claude-task-planner.git
claude --plugin-dir ./claude-task-planner
```

While a session is running, use `/reload-plugins` to pick up edits without restarting.

## Use

In any project directory:

```sh
/task-planner:plan
```

Or pass the task description as an argument:

```sh
/task-planner:plan Add passwordless login with magic email links
```

The skill walks you through triage → context → questions → PRD draft → approval. Output lands in `docs/prds/<YYYY-MM-DD>-<slug>.md`.

## Example output structure

```
.claude/                   (unaffected by this skill)
docs/
├── prds/
│   ├── 2026-05-15-passwordless-login.md
│   └── 2026-05-20-magic-link-rate-limit.md
└── adrs/                  (only when architectural decisions are needed)
    └── 2026-05-15-token-storage-strategy.md
```

## How it composes

This plugin is a thin orchestrator. It depends on three official plugins and uses them as building blocks:

| Source plugin | What it provides | Used during |
|---|---|---|
| `product-management` | PM-friendly questioning, PRD structure conventions, `feature-spec` skill | Phase 3 (questioning loop) and phase 4 (drafting) |
| `feature-dev` | `code-explorer` subagent (codebase recon), `code-architect` subagent (design alternatives) | Phase 2 (context) and phase 4 (drafting) |
| `engineering` | `/architecture` command (ADR format), `system-design` / `testing-strategy` skills | Phase 4 (drafting) when architectural decisions are involved |

If any of these aren't installed, the skill degrades gracefully — surfaces a warning, falls back to inline behavior, continues. See `docs/DESIGN.md` for the full design.

## Customizing

For now, defaults are fixed:

- PRDs go in `docs/prds/`
- ADRs in `docs/adrs/`
- ISO date format
- Single-approver workflow

Configurable settings (via `userConfig`) planned for v0.2.0 along with `PreToolUse` hook enforcement.

## Status

**v0.1.0** — early prototype. Designed and drafted; iteration expected based on real-world use.

## License

MIT. See [LICENSE](LICENSE).
