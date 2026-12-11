---
name: design-report
description: Use when a design agent must report prototype creation or revision work, artifacts changed, design decisions, rendered evidence, handoff notes, residual risk, and blockers.
---

# Design Report

Use this skill after creating or revising design artifacts. This report is evidence for prototype review and milestone assessment; it is not an all-clear.

## Output Contract

Use this structure:

```markdown
## Design Report

- **Findings Addressed:** Finding IDs and short outcomes.
- **Artifacts Changed:** Paths changed or created inside the design workspace.
- **Design Notes:** Important UI/UX decisions and rationale.
- **Rendered Evidence:** Screenshots, browser checks, viewport sizes, or other visual verification performed.
- **Additional Context Loaded:** None, or paths/docs/artifacts inspected beyond the provided Context Packet and why.
- **Additional Context Classification:** `None`, or classify each extra context item as `missing from unit`, `stale in unit`, `ambiguous in unit`, or `design-discovered`.
- **Scope Compliance:** Whether all changed artifacts stayed within the assigned design workspace and unit scope.
- **Handoff Notes:** Production implementation implications for the later implementation loop.
- **Residual Risk:** None, or explicitly described remaining risk.
- **Blocked Findings:** None, or findings requiring main-agent/user intervention.
```

## Rules

- Address every assigned design finding explicitly.
- When assigned a design Resolution Unit, resolve only that unit unless the parent explicitly merges units.
- Include rendered evidence for visual, layout, readability, or interaction claims.
- Report any changed artifact outside the assigned design workspace or unit scope as a blocker or explicit scope dispute.
- Keep production implications in handoff notes unless production implementation was explicitly assigned.
- Do not claim final design all-clear.
