---
name: all-clear-report
description: Use when a reviewer or assessor has no findings and must report strict all-clear with evidence, unrun checks, additional context, and high confidence.
---

# All-Clear Report

Use this skill only when the strict all-clear standard is satisfied. A partial pass is not an all-clear. Unverified claims are not an all-clear.

## Output Contract

Use this structure:

```markdown
## ALL_CLEAR

- **Agent:** Reporting agent name or role.
- **Milestone:** Active milestone name.
- **Evidence:** Checks performed and why they satisfy the role's responsibility.
- **Unrun Checks:** None, or a justified list.
- **Additional Context Loaded:** None, or paths/docs inspected beyond the provided Context Packet and why.
- **Confidence:** High.
```

## Rules

- Report all-clear only when no known open findings remain for the agent's assigned responsibility.
- Cite concrete checks, file inspections, rendered evidence, logs, or manual inspections.
- If checks were not run, list them with a defensible reason.
- Confidence must be `High`; otherwise report findings or blockers instead.
- For visual, readability, layout, or interaction claims, include rendered evidence or a clearly justified equivalent.
