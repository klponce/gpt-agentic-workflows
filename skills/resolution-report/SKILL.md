---
name: resolution-report
description: Use when the main agent or an implementation agent must report how assigned findings were resolved, files changed, checks run, additional context, residual risk, and blockers.
---

# Resolution Report

Use this skill after a main-agent implementation pass, delegated implementation pass, fix, or design-revision pass. This report is evidence for reviewers; it is not an all-clear.

## Output Contract

Use this structure:

```markdown
## Resolution Report

- **Findings Addressed:** Finding IDs and short outcomes.
- **Files Changed:** Paths changed.
- **Design Notes:** Important implementation decisions.
- **Tests/Checks Run:** Commands or manual checks, with results.
- **Additional Context Loaded:** None, or paths/docs inspected beyond the provided Context Packet and why.
- **Additional Context Classification:** `None`, or classify each extra context item as `missing from unit`, `stale in unit`, `ambiguous in unit`, or `implementation-discovered`.
- **Scope Compliance:** Whether all changed files stayed within the assigned allowed scope and avoided forbidden scope.
- **Residual Risk:** None, or explicitly described remaining risk.
- **Blocked Findings:** None, or findings requiring main-agent/user intervention.
```

## Rules

- Address every assigned finding explicitly.
- If a finding was disputed rather than changed, state the dispute and evidence.
- List all changed paths relevant to the assigned work.
- When assigned a Resolution Unit, resolve only that unit unless the parent explicitly merges units.
- Treat broad repo-structure rediscovery as a packet-specificity issue unless it was legitimately discovered during implementation, and classify it under `Additional Context Classification`.
- Report any changed file outside the assigned allowed scope or inside forbidden scope as a blocker or explicit scope dispute.
- Include exact commands or manual checks where possible.
- Do not claim final all-clear.
