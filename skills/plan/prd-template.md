# PRD template

Write each PRD per the structure below. **Field semantics matter** — future automation will parse these.

## Filename

`docs/prds/<YYYY-MM-DD>-<slug>.md`

Slug = kebab-case version of the title, max 40 characters. Strip articles (a/an/the), prepositions (in/on/at/for/with), and filler words.

## File contents (exact template)

````markdown
---
id: PRD-<YYYY-MM-DD>-<slug>
title: <Human-readable title>
date: <YYYY-MM-DD>
status: Pending          # Pending | Approved | Implemented | Abandoned
complexity: <small | medium | large>
author: <user, if known>
sources_consulted:       # which dependency outputs informed this PRD
  - product-management:feature-spec
  - feature-dev:code-explorer       # only if used
  - feature-dev:code-architect      # only if used
  - engineering:architecture        # only if ADR was produced
gherkin_supported: <true | false>
adr_reference: <docs/adrs/...>      # only if ADR exists, else omit
references:              # external links / files cited
  - <url or file path>
---

# <Title>

## Summary

One-paragraph user-facing description. What this is and why someone would care, in non-technical language where possible.

## Problem

What pain we're solving, for whom, why now. Concrete.

## Goals

- Specific, measurable, user-facing outcomes.
- Bullet list. Each goal should be independently testable.

## Non-goals

- Explicitly out of scope. List things stakeholders might assume are included that aren't.

## User stories

- As a `<user>`, I want to `<action>`, so that `<outcome>`.
- One per distinct flow. Cover the happy paths first, then notable variants.

## Functional requirements

1. Numbered, atomic, individually testable.
2. State what the system must do, not how.
3. Each requirement should map to one or more acceptance criteria below.

## Non-functional requirements

- Performance (where specific numbers matter, state them: e.g., "p95 latency < 200ms")
- Security (data sensitivity, access control, audit needs)
- Accessibility (WCAG level, keyboard navigation, screen reader support)
- Reliability (availability target, fallback behavior, retry semantics)
- Observability (what gets logged / metered / traced)

Omit subsections that don't apply.

## Acceptance criteria

1. Given `<context>`, when `<action>`, then `<outcome>`.
2. ...

Numbered so each criterion maps to at most one test. Each must be observable / testable.

## Behavior tests

(If `gherkin_supported: true` — use Gherkin code blocks.)

```gherkin
Feature: <name>
  Scenario: <name>
    Given <state>
    When <action>
    Then <outcome>
```

(If `gherkin_supported: false` — write the same structure in prose, one block per scenario.)

## Affected areas

Best-guess from `code-explorer` summary if available; otherwise inferred from the codebase scan you did in phase 2:

- `path/to/file/or/directory` — what changes here
- ...

Use real file paths where possible. If unsure, note as `<likely affected>`.

## Technical considerations

(Optional. Fill if user provided technical input OR `code-architect` produced design alternatives worth recording.)

If `code-architect` was used, include its alternatives:

### Approach A — <name>
- Description
- Trade-offs (pros / cons)
- Estimated complexity

### Approach B — <name>
- ...

### Recommended approach: <A | B | ...>

Reasoning for the recommendation.

## Risks & mitigations

- **Risk:** `<description>` → **Mitigation:** `<plan>`
- ...

## Rollback plan

How do we revert if this goes wrong? Be specific:

- Feature flag toggle?
- Migration reversal?
- Hotfix path?

## Open questions

- `<question>` — `<context if helpful>`
- ...

Empty section if the user gave full clarity. Don't fabricate questions.

## References

- `<link or file path>` — one-line description of what it provides
- ...

Include any designs (Figma), tickets (Linear, Jira), screenshots, related PRDs, external docs the user cited.

## Approval

Status: Pending

(When approved, update to:)
Status: Approved
Approved at: `<ISO timestamp>`
Approved by: `<user>`
````

## Robot-readability notes

Future automation will parse this. Keep it parseable by:

- **YAML frontmatter is canonical.** Required fields: `id`, `title`, `date`, `status`, `complexity`. Optional ones can be added; never remove the canonical ones.
- **Numbered lists** for functional requirements and acceptance criteria — robots iterate by index.
- **Fenced code blocks** (` ```gherkin `) for executable scenarios — robots extract by language tag.
- **Real file paths** in "Affected areas" — robots can match against the actual repo.
- **Status string values are fixed:** `Pending` / `Approved` / `Implemented` / `Abandoned`. No aliases, no extras.

## Quality bar (before writing)

Check:

- [ ] Each acceptance criterion is testable (concrete, observable)
- [ ] "Affected areas" reflects actual findings (from `code-explorer` or your own scan), not a fabricated guess
- [ ] Open questions are real — not drafted-and-forgotten things
- [ ] No mixing of "what" (PRD) and "how" (implementation details) outside the "Technical considerations" section
- [ ] Assumptions made during questioning are surfaced explicitly
- [ ] Status starts at `Pending`

## When to also write an ADR

Produce a separate `docs/adrs/<YYYY-MM-DD>-<slug>.md` via `/engineering:architecture` when the task involves:

- Introducing a new service, dependency, or architectural component
- Changing a data model in a way that affects multiple consumers
- Swapping a major library or framework
- Defining a new system boundary (API, queue, event)

Reference the ADR from the PRD's frontmatter:

```yaml
adr_reference: docs/adrs/2026-05-15-token-storage-strategy.md
```

For simpler tasks (most), skip the ADR.
