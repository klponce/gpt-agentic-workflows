---
name: finding-report
description: Use when an agent must report actionable findings with severity, evidence, affected files or flows, required resolution, and verification.
---

# Finding Report

Use this skill to report actionable findings. Findings must be concrete enough for an implementer to resolve without guessing.

## Output Contract

Use this structure:

```markdown
## Findings

## Additional Context Loaded

None, or paths/docs inspected beyond the provided Context Packet and why.

### FINDING-ID

- **Severity:** blocker | high | medium | low
- **Source:** Reporting agent name or role.
- **Summary:** One concise sentence.
- **Evidence:** Concrete repo evidence, design evidence, command output, file references, screenshot notes, threat notes, or reproduction notes.
- **Affected Files:** Paths, components, inputs, screens, prototype states, or flows involved.
- **Minimum Context for Resolution:** URLs, local file paths, artifact paths, commands/logs, or inline facts needed to work this finding.
- **Required Resolution:** Specific change needed to resolve the finding.
- **Verification:** How to prove the finding is resolved.
```

Repeat the `### FINDING-ID` block for each finding.

## Rules

- Preserve severity and evidence. Do not summarize away reproduction details.
- Use `blocker`, `high`, `medium`, or `low` only.
- Use stable finding IDs that include the agent or milestone context when available.
- Include `Minimum Context for Resolution` in every finding. Keep it narrow enough to avoid broad context dumps and complete enough for the assignee to act independently.
- If additional repo context was loaded beyond the provided Context Packet, list paths/docs and why they were needed.
- If no additional context was loaded, write `None`.
- Do not include an all-clear in the same response unless the parent workflow explicitly requests mixed status.
