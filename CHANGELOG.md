# Changelog

All notable changes to this project will be documented in this file.

## [0.1.0] — 2026-05-15

Initial release. Designed and drafted; not yet battle-tested.

### Added
- `/task-planner:plan` command — single skill for plan-before-code workflow
- Phase-based orchestration: triage → context gathering → adaptive questioning → PRD drafting → approval → summary
- Plugin dependencies declared in `plugin.json`:
  - `product-management` (knowledge-work-plugins) — PM-friendly questioning patterns, `feature-spec` skill, `/write-spec` command
  - `feature-dev` (claude-plugins-official) — `code-explorer` + `code-architect` subagents
  - `engineering` (knowledge-work-plugins) — `/architecture` for ADRs, `system-design` and `testing-strategy` skills
- Robot-readable PRD output with YAML frontmatter, numbered acceptance criteria, Gherkin blocks (when supported)
- Multimodal input support (screenshots, Figma/Notion links, files)
- ADR generation alongside PRD when architectural decisions are involved
- Adaptive question pacing (small / medium / large complexity)
- PM-friendly defaults with optional technical-depth follow-up
- `disable-model-invocation: true` — user-invoked only
- Conservative `allowed-tools` (read-only operations auto-approved; writes always prompt)
- Supporting files split out from SKILL.md: `question-policy.md` and `prd-template.md`

### Requirements
- Claude Code v2.1.110+ (for plugin dependency resolution)
- Both source marketplaces added (`claude-plugins-official` and `knowledge-work-plugins`)

### Known limitations
- No `PreToolUse` hook to enforce "no code edits without approved PRD" — deferred to v0.2.0
- Multi-approver workflows not supported (single self-approver only)
- PRD/ADR locations not configurable (fixed at `docs/prds/` and `docs/adrs/`)
- Designed for code repos; partial degradation for non-code projects

### Out of scope for v0.1.0
- Hard enforcement via hooks
- CI checks for vendor-neutral enforcement
- Codex / Cursor adapters
- Integration with `claude-agentic-bootstrap` as a recommended pattern
- PRD-driven implementation skill (intentionally a separate future plugin)
