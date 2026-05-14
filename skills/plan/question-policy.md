# Question policy

Apply throughout phase 3 of `/task-planner:plan`. Goal: extract just enough information to write a confident, useful PRD without grinding the user through bureaucracy.

## Defaults — PM-friendly questions

Ask these by default, prioritizing the ones that materially affect the plan. Don't ask all of them — pick the ones the answers most matter for THIS task.

### Goal

- What's the user-facing outcome? (What does the user / customer / operator get?)
- Who's the user / persona / segment affected?
- How will we know it worked? (success metric, observable behavior, acceptance event)

### Scope

- What's explicitly out of scope for this task?
- Is there a related task this depends on, or that should follow it?
- Is this part of a larger initiative, or standalone?

### Constraints

- Timing — deadline, sequencing, or launch coordination?
- Must-haves vs nice-to-haves?
- Compatibility — does this need to work with existing `<X>` that's already in the project?
- Regulatory / legal / accessibility constraints?

### References

- Designs, mockups, docs to point at? (Figma, Notion, Linear/Jira tickets, GitHub issues, screenshots)
- Examples of similar features in this codebase or others?
- Inspiration from external products?

### Edge cases

- Error cases worth handling explicitly?
- States the system might be in when this fires (logged-out users, expired sessions, missing data, etc.)?
- Failure modes? (network, third-party services, race conditions)

## Technical depth — opt-in only

**Do not ask technical questions by default.** After the PM-friendly batch, offer ONCE:

> "Want to add technical preferences (preferred libraries, architectural patterns to match, test quality bar, deployment concerns), or should I make those calls based on the codebase?"

If yes, ask 1-3 of:

- Preferred technical approach or library?
- Patterns in this codebase to match? (Reference specific files if relevant.)
- Test rigor — unit only, or also integration / e2e / contract / property-based?
- Performance, security, or accessibility constraints with specific numbers?
- Deployment concerns — feature flag, gradual rollout, etc.?
- Observability — what should be logged, metered, traced?

If no, infer reasonable defaults from `CLAUDE.md` / `.claude/rules/` / `package.json` conventions / existing code patterns. Note assumptions explicitly in the PRD.

## Pacing

- **1-3 questions per batch.** Never more than 3.
- **Build on answers.** Each batch should be informed by the previous answers. Don't ask things you could have inferred.
- **Reflect understanding.** After each batch, briefly mirror back: *"Got it — so we're targeting `<X>` for `<Y>`, with `<Z>` as constraint."* Lets the user correct misunderstandings cheaply.

## When to ask vs. assume

**Ask** when:

- The answer materially changes the PRD's acceptance criteria
- Multiple plausible interpretations exist
- The user has context you can't infer (timeline, stakeholder preferences, business priority, designs)
- The answer affects scope (in or out)

**Assume** when:

- The answer is low-stakes and reversible
- `CLAUDE.md` or codebase patterns make the convention obvious
- Asking would feel pedantic (don't ask "should this have tests?" if `testing-strategy.md` in `.claude/rules/` already mandates it)
- The assumption can be safely revisited later

Make every assumption **explicit in the PRD**: *"Assumption: `<X>` — adjust if needed."*

## Stop conditions

Stop the questioning loop when you can confidently answer all of:

- **What problem? For whom?**
- **What does success look like (testable)?**
- **What's out of scope?**
- **What's the user's preferred handling for the obvious edge cases?**

If yes to all → draft the PRD.
If not → ask the next material question.

## When the user pushes back

If the user says some variant of "I just want to get going" / "stop asking" / "ship it":

Summarize what's still ambiguous and offer three paths:

1. **"Draft anyway"** — proceed with what we have, mark open items as **Open questions** in the PRD.
2. **"Make sensible defaults"** — proceed with explicit assumptions in the PRD.
3. **"Let me think about it"** — pause; save partial draft with `status: Pending` and a `draft_note` in frontmatter.

Don't argue. The user owns the PRD; we just write it well.

## Question quality bar

Before sending a question, check:

- Could you infer this from the repo + previous answers? If yes, skip.
- Does the answer change what goes in the PRD? If no, skip.
- Is the question concrete? Vague questions get vague answers.
- Is it written in PM language, not engineering jargon (unless the user opted into technical depth)?
