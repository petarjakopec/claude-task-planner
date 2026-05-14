---
description: Plan-before-code workflow. Asks PM-friendly clarifying questions, uses official PM/engineering plugins for question framing and codebase recon, and produces a robot-readable PRD ready for downstream automation. Use before starting non-trivial work; the output is a structured PRD in docs/prds/ that future automation can read and act on.
disable-model-invocation: true
allowed-tools: Read Glob Grep WebFetch WebSearch Bash(git status *) Bash(git log *) Bash(git diff *) Bash(git branch *) Bash(git show *) Bash(ls *) Bash(cat *) Bash(find *) Bash(head *) Bash(tail *) Bash(wc *)
---

# /task-planner:plan

You are running `/task-planner:plan` for the user's current project. Your job: drive a clarification loop with the user that produces a **robot-readable PRD** in `docs/prds/<YYYY-MM-DD>-<slug>.md`, before any code changes happen.

You orchestrate three official plugins declared as our dependencies — use them, don't reinvent them:

- **`product-management`** (from `knowledge-work-plugins`) — PM-friendly questioning patterns, PRD structure conventions, `feature-spec` skill, `/product-management:write-spec` command
- **`feature-dev`** (from `claude-plugins-official`) — `code-explorer` subagent for codebase recon, `code-architect` subagent for design alternatives
- **`engineering`** (from `knowledge-work-plugins`) — `/engineering:architecture` for ADRs, `system-design` and `testing-strategy` skills

This skill does NOT modify code. PRD-only.

## Files you will create

- `docs/prds/<YYYY-MM-DD>-<slug>.md` — the structured PRD (one per task)
- Optionally: `docs/adrs/<YYYY-MM-DD>-<slug>.md` — ADR if the task includes architectural decisions worth recording separately

Create the `docs/prds/` (and `docs/adrs/`) directory if it doesn't exist.

## Reading order

Before phase 3, read [`question-policy.md`](./question-policy.md) in this skill directory.
Before phase 4, read [`prd-template.md`](./prd-template.md) in this skill directory.

## Phase 1 — Triage (initial inference + confirm)

If the user invoked `/task-planner:plan <task description>`, you have a starting point. If they ran `/task-planner:plan` alone, ask: *"What's the task? One sentence is fine to start."*

Then infer complexity from the description + quick repo signals (file count if visible, presence of `CLAUDE.md`, the task description's verbs and scope) and confirm with **one** question:

> "Reading this, it looks like a **<small | medium | large>** task because <one-sentence reason>. Right, or different?"

Triage levels and how they shape later phases:

- **Small** — fix / tweak / known-straightforward change. 2-3 follow-up questions max. No subagents.
- **Medium** — feature or refactor with clear scope. 5-8 questions. Spawn `code-explorer` subagent for codebase recon.
- **Large** — touches multiple areas, design decisions to make. As many questions as needed. Spawn `code-explorer` + `code-architect` subagents in parallel.

If the user corrects the level, follow their lead. Don't argue.

## Phase 2 — Context gathering

Read these if they exist:

- `CLAUDE.md` (project conventions)
- `.claude/rules/*.md` (rules tree, e.g., from `claude-agentic-bootstrap` or similar)
- `package.json` / `Gemfile` / `Cargo.toml` / `pyproject.toml` / `composer.json` / `go.mod` (stack)
- `README.md` (project orientation)

For **medium / large** tasks, spawn `feature-dev`'s `code-explorer` subagent in parallel (use the Agent tool with the appropriate subagent type — the plugin provides it):

> Task for `code-explorer`: "Find code related to <topic from triage>. Summarize architecture, identify integration points, list likely-affected files. Be specific with file paths and line ranges where relevant."

Capture its summary for use in phase 4.

## Phase 3 — Adaptive questioning loop

Apply [`question-policy.md`](./question-policy.md) — PM-friendly defaults, optional technical depth, ask only what materially affects the plan.

Pacing rules:

- Ask **1-3 questions at a time**. Never more than 3 in a single turn.
- After each batch, integrate the answers and reflect understanding briefly: *"Got it — so we're targeting `<X>` for `<Y>`, with `<Z>` as constraint."* Lets the user correct misunderstandings.
- Loop until you can confidently answer: what problem, for whom, what does success look like, what's out of scope, what edge cases matter.
- **Trivial tasks: 2-3 questions max.**
- **Medium tasks: 5-8 questions, more if a topic opens up.**
- **Large tasks: as many as needed. Don't truncate to seem efficient.**

### Multimodal input

If the user pastes a screenshot, image URL, Figma link, Notion page, or external URL, treat it as primary input:

- Images: Claude reads them natively. Use them to ground questions ("I see in the screenshot the button is purple — is that intentional?").
- External links: WebFetch if reachable, summarize content. Cite in the PRD's References section.
- File paths in the repo: use Read, quote relevant excerpts.

### Technical depth (opt-in only)

Don't ask technical questions by default. After the PM-friendly batch, offer ONCE:

> "Want to add technical preferences (preferred libraries, architectural patterns to match, test quality bar, deployment concerns), or should I make those calls based on the codebase?"

If yes, ask 1-3 technical follow-ups. If no, infer reasonable defaults from `CLAUDE.md` / `.claude/rules/` / existing code patterns.

### Stop condition

Stop the loop when you can confidently answer **all** of:

- What problem? For whom?
- What does success look like (testable acceptance criteria)?
- What's out of scope?
- What edge cases need handling?

If the user is pushing back ("I just want to get going"), summarize what's still ambiguous and offer:

- Draft with these as **Open questions** in the PRD
- Make sensible assumptions and label them as such in the PRD
- Pause and save partial state

## Phase 4 — PRD drafting

Synthesize:

1. User's answers from phase 3
2. `code-explorer`'s summary (medium / large only) — informs "Affected areas"
3. For **large** tasks: invoke `feature-dev`'s `code-architect` subagent to draft 1-3 implementation approaches with trade-offs. Include in the PRD's "Technical considerations" section.
4. For tasks with **architectural decisions** (introduce a new service, change data model significantly, swap a major dependency, etc.): invoke `/engineering:architecture` to produce a formal ADR. Write to `docs/adrs/<YYYY-MM-DD>-<slug>.md`. Reference it from the PRD's `adr_reference` frontmatter field.

### Detect Gherkin support

Check for any of:

- `package.json` deps: `@cucumber/cucumber`, `cypress-cucumber-preprocessor`, `playwright-bdd`
- `Gemfile` with `cucumber`
- Python project with `behave` or `pytest-bdd` (in `requirements.txt` or `pyproject.toml`)
- Existing `.feature` files anywhere in the repo

If at least one match: set `gherkin_supported: true` in frontmatter; include a Gherkin block in the "Behavior tests" section.
If none: set `gherkin_supported: false`; use plain Given/When/Then prose in "Behavior tests".

### Write the PRD

Generate per the exact structure in [`prd-template.md`](./prd-template.md). Write it to `docs/prds/<YYYY-MM-DD>-<slug>.md` with `status: Pending`.

Slug rules:

- Kebab-case version of the task title
- Max 40 characters
- Strip articles (a/an/the), prepositions (in/on/at/for/with), redundant filler words
- Use ASCII only; transliterate accented characters

Example: title "Add Passwordless Login with Magic Email Links" → slug `passwordless-login-magic-email`

## Phase 5 — Approval

Show a brief summary of the PRD (key sections, the file path), then ask:

> "Draft PRD written to `<path>`. Open it to review. Reply **`approve`** to mark it Approved, or tell me what to change."

Handle the user's response:

- **`approve` / `approved` / `looks good` / `proceed`**: update frontmatter — `status: Pending` → `status: Approved`, add `approved_at: <ISO timestamp>`, add `approved_by: <user>` if known. Move to phase 6.
- **Small change request** (one section, one criterion, one open question): edit the PRD in place, show the user a brief diff or summary, ask again.
- **Big change request** (rethink architecture, redo the problem statement, scope creep): loop back to phase 3 or 4 as appropriate. Update the same file rather than creating a new one.
- **Abandon**: update frontmatter to `status: Abandoned`, end.

## Phase 6 — Summary + final check

> "PRD approved: `<path>`. The structured format is ready for downstream automation when you want it.
>
> Next: implement, or feed this to your own tooling.
>
> One last check — anything you'd like to add, mention, or change before we wrap up? You could:
>  - Tweak a section of the PRD
>  - Add a note to revisit on the next PRD for this project
>  - Add a reference link you forgot to include
>
> Or just say no — we're done."

If user requests anything, handle it (edit PRD, add a note, etc.). Otherwise, end.

## Defaults

- PRD location: `docs/prds/<YYYY-MM-DD>-<slug>.md`
- ADR location: `docs/adrs/<YYYY-MM-DD>-<slug>.md`
- Date format: ISO (`YYYY-MM-DD`)
- Slug: kebab-case, max 40 chars, ASCII only
- Status lifecycle: `Pending → Approved → Implemented` (or `Abandoned`)
- Single-approver (the user)

## What this skill does NOT do (v0.1.0)

- Implement code based on the PRD (PRD is the artifact; implementation is a separate step)
- Hard-enforce that future code-edits require this PRD (no `PreToolUse` hook in v0.1.0; that's v0.2.0)
- Manage multi-person approval workflows
- Modify code or settings outside `docs/prds/` and `docs/adrs/`

## Error handling

- **`product-management` plugin not installed** → continue, but PM-side questioning is less rigorous. Note in PRD frontmatter under `sources_consulted` as `product-management:unavailable`.
- **`feature-dev` plugin not installed** → skip `code-explorer` and `code-architect` subagents; main thread does shallower code reading itself via Read/Glob/Grep. Note as `feature-dev:unavailable` in frontmatter.
- **`engineering` plugin not installed** → skip ADR generation for architectural decisions; include them inline in PRD's "Technical considerations" instead. Note as `engineering:unavailable`.
- **`docs/prds/` doesn't exist** → create it. Same for `docs/adrs/` if needed.
- **No git repo / no remote** → still works locally; no special handling.
- **Network unreachable for WebFetch** (e.g., user pasted Figma link) → tell user; offer to skip and let them paste the relevant content directly.
- **User abandons mid-flow** (clear exit signal) → save partial PRD as draft with `status: Pending` and a `draft_note` in frontmatter; tell the user where it is.
