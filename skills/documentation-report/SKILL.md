---
name: documentation-report
description: Use when a documentation steward must report documentation synchronization inputs, changed files, updates made, deferred documentation, and residual risk.
---

# Documentation Report

Use this skill after synchronizing documentation with completed implementation or design-loop state.

## Output Contract

Use this structure:

```markdown
## Documentation Sync Report

- **Milestone:** Active milestone name.
- **Inputs Reviewed:** Final all-clear, implementation reports, reviewer results, checks run, and relevant repo state.
- **Files Changed:** Documentation files updated.
- **Updates Made:** Progress, decisions, discoveries, outcomes, acceptance evidence, Components updates, or other doc changes.
- **Deferred Documentation:** None, or items requiring user/main-agent decision.
- **Residual Risk:** None, or explicitly described documentation gaps.
```

## Rules

- Report exactly what documentation changed.
- Preserve unresolved documentation gaps rather than hiding them.
- Use `None` only when there is genuinely no deferred documentation or residual risk.
- Do not report implementation changes as documentation sync unless documentation was actually updated.
