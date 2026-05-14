# claude-task-planner — Design

A Claude Code plugin that drives a plan-before-code workflow: asks PM-friendly clarifying questions, leverages official PM/engineering plugins, and produces a **robot-readable PRD** ready for downstream automation.

## Why this exists

Most non-trivial dev work fails not because of bad implementation but because of poorly-defined requirements. The model knows this; humans know this; neither acts on it under deadline pressure. `task-planner` is the gate that says *"draft the PRD first; everyone benefits."*

A few concrete pain points it addresses:

- **Engineers skip the PRD step** because writing one feels like overhead. The skill does the heavy lifting (questioning, structure, drafting) so the marginal cost is low.
- **PMs write PRDs without codebase context.** This skill bridges PM-side questioning (via the `product-management` plugin) with engineering-side codebase recon (via `feature-dev`'s subagents).
- **PRDs go stale or get ignored** because they're free-form prose. This skill produces structured artifacts a future automated agent can read.
- **Implementation drifts from intent.** The PRD is a contract; downstream tooling can verify against it.

## Requirements

- **Claude Code v2.1.110+** (for plugin dependency resolution)
- Two source marketplaces must be added by the user:
  - `claude-plugins-official` (`anthropics/claude-plugins-official`)
  - `knowledge-work-plugins` (`anthropics/knowledge-work-plugins`)

## Commands

| Command | Purpose |
|---|---|
| `/task-planner:plan` | Single skill: drives triage → context → questioning → PRD draft → approval. Optional task description as argument. |

## Dependencies

Declared in `plugin.json > dependencies` so Claude Code auto-resolves and installs them when this plugin is installed:

| Plugin | Marketplace | What we use it for |
|---|---|---|
| `product-management` | `knowledge-work-plugins` | PM-friendly question patterns, PRD structure conventions, `feature-spec` skill |
| `feature-dev` | `claude-plugins-official` | `code-explorer` subagent for codebase recon, `code-architect` subagent for design alternatives |
| `engineering` | `knowledge-work-plugins` | `/engineering:architecture` for formal ADRs, `system-design` and `testing-strategy` skills for technical rigor |

If any of these are unavailable at runtime (not installed, disabled, network issues), the skill degrades gracefully — flags `<dep>:unavailable` in PRD provenance and continues with a degraded path. See "Error handling" in `skills/plan/SKILL.md`.

**Intentionally NOT included:**

- `code-modernization` — legacy modernization, niche audience.
- `ralph-loop` — autonomous-loop pattern; orthogonal to planning.

## What gets created in a project

```
docs/
├── prds/
│   ├── 2026-05-15-passwordless-login.md
│   └── 2026-05-20-magic-link-rate-limit.md
└── adrs/                  # only when architectural decisions are involved
    └── 2026-05-15-token-storage-strategy.md
```

Nothing else. The skill never touches code in v0.1.0.

## Six-phase flow

```
Phase 1 — Triage
  Initial complexity inference from prompt + repo signals;
  one confirmation question (small | medium | large).

Phase 2 — Context gathering
  Read CLAUDE.md, .claude/rules/, package.json/Gemfile/etc.
  For medium/large: spawn feature-dev's code-explorer subagent in parallel
                    for codebase recon (read-only, isolated context).

Phase 3 — Adaptive questioning loop
  Apply question-policy.md (PM-friendly defaults, optional tech depth).
  1-3 questions per batch; reflect understanding after each.
  Stop when problem + success + scope + edge cases are clear.

Phase 4 — PRD drafting
  Synthesize user answers + code-explorer summary +
    (if large) code-architect alternatives +
    (if architectural) /engineering:architecture ADR.
  Detect Gherkin support; include block or prose.
  Write to docs/prds/<date>-<slug>.md with status: Pending per prd-template.md.

Phase 5 — Approval
  Show summary, wait for "approve" / change request / abandon.
  Loop back to phase 3 or 4 on changes.
  On approval: update status: Pending → Approved, add timestamps.

Phase 6 — Summary + final check
  Confirm path; one last "anything to add?" prompt; end.
```

## Subagent strategy

Subagents earn their keep here because the work splits naturally:

- **Main thread:** user dialogue (questions, answers, approval) — clean conversational context
- **`code-explorer` subagent** (forked context, read-only): heavy file reading happens here, summary comes back. Saves main-thread tokens.
- **`code-architect` subagent** (forked context): architectural thinking, design alternatives. Returns 1-3 approaches with trade-offs.
- **`/engineering:architecture`** (a separate command, run from main thread): produces ADR file.

For **small tasks: no subagents.** Latency isn't worth it.

## PRD structure (robot-ready)

Designed so a future automation can parse it and act:

- **YAML frontmatter:** canonical fields (`id`, `title`, `date`, `status`, `complexity`, `gherkin_supported`, `sources_consulted`, `adr_reference`)
- **Numbered acceptance criteria:** each maps to at most one test
- **Fenced Gherkin blocks** when project supports it (cucumber/cypress-bdd/playwright-bdd/behave/pytest-bdd detected)
- **Real file paths** in "Affected areas" (from `code-explorer`)
- **Fixed status string values:** `Pending` / `Approved` / `Implemented` / `Abandoned`

See `skills/plan/prd-template.md` for the full template.

## Question policy

Codified in `skills/plan/question-policy.md`. Highlights:

- **PM-friendly by default** — non-technical language, focused on user-facing outcomes
- **Optional technical depth** — opt-in only, asked once after the PM batch
- **1-3 questions per batch** — never flood the user
- **Reflect after every batch** — lets the user correct misunderstandings cheaply
- **Adaptive count** — 2-3 for small, 5-8 for medium, as many as needed for large
- **Explicit stop condition** — problem + success + scope + edge cases known

## Key principles & guards

- **Plan-before-code by default.** PRD is a separate artifact from implementation. v0.1.0 doesn't enforce this with hooks; it relies on the user actually running `/task-planner:plan` before coding. v0.2.0 will add a `PreToolUse` hook that blocks Write/Edit unless an approved PRD exists.
- **Existing plugins first.** All the questioning, codebase recon, and architecture design is delegated to official plugins. We orchestrate; we don't reinvent.
- **PRD-only output.** The skill never modifies code. If anything outside `docs/prds/` or `docs/adrs/` would be written, that's a bug.
- **Approval is mandatory.** No PRD becomes `Approved` without explicit user confirmation. Single-approver in v0.1.0.
- **Robot-readability.** Structure is fixed; field semantics are documented. Future tooling can rely on it.
- **`disable-model-invocation: true`** on the skill — only the user triggers planning, not Claude auto-deciding.
- **Conservative `allowed-tools`.** Read-only operations auto-approved. Writes always prompt (single write per PRD; minor friction).

## What's deferred to v0.2.0+

- **`PreToolUse` hook** — block Write / Edit / git commit unless an approved PRD exists in `docs/prds/` referencing the current change. The enforcement layer that makes "plan before code" actually enforced.
- **CI check** — vendor-neutral enforcement (blocks merge of PRs without an approved PRD). Survives tool-switching.
- **Multi-approver workflow** — commit PRD → require teammate review via PR → merge to mark `Approved`.
- **`userConfig` for paths and behavior** — let users configure `docs/prds/` location, default complexity, question style, etc.
- **PRD-driven implementation skill** — a *separate* future plugin that reads an approved PRD and implements it. Intentionally not part of `task-planner` (single-responsibility).
- **Integration with `claude-agentic-bootstrap`** as a recommended pattern for team / OSS projects — easy to add once `task-planner` is battle-tested.
- **Codex / Cursor adapters** — model-agnostic story. Deferred until there's real demand.

## What's deferred to implementation

These don't need user input upfront — they emerge as we run the plugin:

- Exact prompt phrasing for the triage question and follow-ups (will tune based on real runs)
- Edge cases in slug generation (e.g., unicode titles, very long titles)
- Specific Gherkin syntax variants if the project uses an unusual BDD tool
- Behavior when `code-explorer` returns unhelpful or empty summaries

## References

- **Plugins we depend on:**
  - `github.com/anthropics/claude-plugins-official/tree/main/plugins/feature-dev`
  - `github.com/anthropics/knowledge-work-plugins/tree/main/product-management`
  - `github.com/anthropics/knowledge-work-plugins/tree/main/engineering`
- **Sibling plugin for ecosystem bootstrap:** `github.com/petarjakopec/claude-agentic-bootstrap`
- **Plugin spec reference:** `claude.com/docs/en/plugins-reference`
- **Plugin dependency docs:** `claude.com/docs/en/plugin-dependencies`
