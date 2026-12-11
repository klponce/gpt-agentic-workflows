---
name: context-packet
description: Use when an agent must produce a curated handoff packet listing milestone scope, relevant docs/files, evidence, open findings, boundaries, limitations, and incorporated additional context.
---

# Context Packet

Use this skill to produce standardized handoff context for downstream agents or final documentation sync. The packet is a curated routing aid, not a dump of all context inspected by the gateway agent. When the handoff contains actionable findings, the packet may be made iterable by grouping work into Alpha Resolution Units.

## Output Contract

Include this section exactly once when a Context Packet is required:

```markdown
## Context Packet

- **Milestone:** Active milestone name.
- **Relevant Docs:** Scoped documents downstream agents should read.
- **Relevant Files:** Scoped code, scene, config, data, design, or validation files in scope.
- **Checks and Evidence:** Scoped passing/failing checks, logs, screenshots, rendered evidence, or artifacts.
- **Open Findings:** Complete unresolved findings that must be preserved.
- **Resolution Units:** None, or iterable Alpha Resolution Units that group deduplicated findings into bounded implementation, design, or verification chunks.
- **Scope Boundaries:** In-scope and out-of-scope behavior for the next loop step.
- **Known Limitations:** Constraints, unrun checks, or assumptions downstream agents must retain.
- **Expanded From Additional Context:** None, or prior Additional Context Loaded reports incorporated into this packet.
```

When `Resolution Units` are present, use this shape for each unit:

```markdown
### RU-ID: Short unit name

- **Finding IDs:** Deduplicated finding IDs included in this unit.
- **Summary:** One concise description of the unit's purpose.
- **Severity:** Highest severity represented in the unit.
- **Dependency Label:** `parallel-safe`, `ordered-after:<RU-ID>`, `blocks:<RU-ID>`, `shared-invariant`, or `single-writer-only`.
- **Affected Surfaces:** Files, flows, artifacts, screens, commands, or user journeys involved.
- **Minimum Context for Resolution:** The complete narrow context needed to resolve or verify this unit.
- **Allowed Scope:** Files, directories, artifact paths, or design workspace areas the implementer may modify.
- **Forbidden Scope:** Files, directories, generated assets, shared coordination files, or production areas the implementer must not modify.
- **Expected Checks or Evidence:** Targeted commands, manual checks, screenshots, rendered evidence, or artifacts expected from the pass.
- **Relevant Prior Context:** Prior reports or Additional Context Loaded entries relevant to this unit only.
- **Stop Conditions:** Conditions that require the implementer to stop and report a blocker instead of expanding scope.
```

## Rules

- Do not omit evidence, reproduction notes, severity, required resolution, verification details, or per-finding Minimum Context for Resolution when listing open findings.
- Keep the packet curated but sufficient for an independent downstream judgment.
- Open findings should carry their own Minimum Context for Resolution so downstream agents do not need the full broad assessment context.
- Resolution Units should carry complete information for their assigned chunk so downstream agents can work from one unit without rereading unrelated findings.
- If full finding bodies are provided separately to a downstream agent, the packet may list only finding IDs and routing status under `Open Findings` to avoid duplicating the same evidence in the same prompt.
- Scope docs, files, and evidence to what downstream agents actually need for the next step.
- If prior Additional Context Loaded reports materially changed assessment scope, include them under `Expanded From Additional Context`.
- Preserve complete source reports internally even when only unit-relevant context is forwarded.
- Use `None` only when there is genuinely no relevant content for that field.
