---
name: hostile-loop
description: Use when an existing codebase, plan, milestone claim, or proposed work needs adversarial read-only review by hard-to-satisfy reviewers who search for concrete invalidating scenarios, package findings with finding-report, and confirm whether the findings packet is complete for handoff.
---

# Hostile Loop Skill

Use this skill to orchestrate adversarial read-only review. The Hostile Loop does not implement fixes. It attacks the current state, plan, milestone claim, or review scope until Alpha can return one of three terminal states: `ALL_CLEAR`, `FINDINGS_READY`, or `BLOCKED`.

The main agent owns orchestration and evidence preservation. Alpha owns triage, deduplication, and terminal judgment. Reviewers own hostile challenge. Findings must use `finding-report`. Strict no-issue all-clear must use `all-clear-report`.

## Required Agents

Summon these custom agents by name when available:

- `alpha`: read-only assessor, triage owner, and terminal-state judge.
- `beta`: hostile functional, regression, and edge-case reviewer.
- `delta`: hostile security, privacy, permissions, and misuse reviewer.
- `zeta`: hostile UI/UX, accessibility, interaction, and rendered-evidence reviewer.

If a custom agent is unavailable, use the closest available read-only reviewer and state the fallback clearly.

## Purpose

The Hostile Loop answers:

- What concrete scenarios invalidate the current state or plan?
- What actionable issues exist within the scoped contract?
- Are the findings specific enough to hand off for implementation?
- Have reviewers found every issue they can identify within the available scope and evidence?
- Is the review blocked by missing context, access, evidence, or acceptance criteria?

## Non-Goals

The Hostile Loop must not:

- Implement code changes.
- Edit tests, docs, scenes, configuration, generated assets, or runtime behavior unless explicitly re-scoped outside this skill.
- Treat `FINDINGS_READY` as code correctness.
- Treat `ALL_CLEAR` as findings completeness.
- Hide unresolved issues behind vague summaries.
- Continue looping after the finding set is stable and actionable.

## Terminal States

The Hostile Loop is read-only. It may end in exactly one of three states.

### ALL_CLEAR

Use only when reviewers attempted hostile review and found no actionable issues within the scoped contract.

This means the current state survived adversarial review. It does not mean defects were fixed during the loop.

### FINDINGS_READY

Use when actionable issues exist, and reviewers are satisfied that the Findings report is complete, deduplicated, classified, evidenced, and ready for implementation handoff.

`FINDINGS_READY` must be reported using the standard `finding-report` format. The output starts with `## Findings`, not a custom Hostile Loop findings schema.

After the standard findings report, Alpha may append `## Hostile Loop Handoff` metadata so other loops can route the packet cleanly.

This is a successful Hostile Loop outcome, but it is not all-clear. The current state still has unresolved findings.

### BLOCKED

Use when Alpha cannot determine either `ALL_CLEAR` or `FINDINGS_READY` because required context, evidence, access, rendered states, commands, acceptance criteria, or reviewer coverage are missing.

## Context to Provide

Prepare a compact evidence packet before spawning agents:

- User request or milestone claim.
- Active direction document, roadmap, ExecPlan, issue, or design brief.
- Relevant repository instructions.
- Current codebase, plan, or artifact surfaces under review.
- Known findings, risks, assumptions, or unresolved doubts.
- Checks already run and evidence gathered.
- Explicitly out-of-scope areas.
- Prior review reports, if any.

Alpha receives the broadest bounded context. Reviewers receive Alpha's current Context Packet, assigned Review Units, relevant evidence, and a clear hostile-review scope.

Do not summarize away reproduction details, severity, affected files, required resolution, verification, missing evidence, or reviewer rationale.

## Operating Model

The Hostile Loop is async, bounded, adversarial, and evidence-led.

- Alpha first converts the current state into discrete `Review Units`.
- Reviewers attack those units in parallel.
- Reviewer findings return to Alpha.
- Alpha deduplicates, classifies, splits, merges, or reprioritizes the findings.
- Reviewers then either identify additional findings or confirm the findings packet is complete for their scope.
- The loop ends when Alpha can return `ALL_CLEAR`, `FINDINGS_READY`, or `BLOCKED`.

Every downstream prompt must include:

> Stop after the scoped answer; do not broaden unless evidence conflicts. Your job is to invalidate the assigned unit if a concrete invalidating scenario exists.

Reviewers should be hard to satisfy, but findings must remain actionable. Speculation is acceptable only when tied to a concrete failure mode, affected surface, required resolution, and verification path.

## Hostile Loop Steps

1. Identify the active milestone, claim, plan, or codebase state under review.
2. Prepare a bounded evidence packet for Alpha.
3. Spawn `alpha` in `initial-bounded` mode.
4. Alpha produces a `## Context Packet` with discrete `Review Units`, unless the scope is too unclear and Alpha must return `## BLOCKED`.
5. Each Review Unit must include:
   - Unit ID.
   - Claim or behavior being challenged.
   - Relevant files, flows, docs, screenshots, commands, or evidence.
   - Known assumptions.
   - Expected evidence.
   - Required reviewers: beta, delta, zeta, or justified `N/A`.
   - Stop condition.
6. Spawn applicable `beta`, `delta`, and `zeta` reviewers in parallel.
7. Each reviewer attacks assigned units and returns one of:
   - `## Findings` using `finding-report`.
   - `## ALL_CLEAR` using `all-clear-report`, only if no actionable issues were found in scope.
   - `## FINDINGS_REVIEW_CLEAR`, if actionable findings exist but the reviewer found no additional issues beyond the current Findings report.
   - `## BLOCKED`, if the reviewer cannot complete the scoped attack.
8. Preserve full reviewer outputs, including Additional Context Loaded.
9. If reviewers return findings, pass all findings back to Alpha.
10. Alpha deduplicates, severity-checks, dependency-labels, and updates the Findings report and Review Units.
11. Repeat reviewer attack only where needed:
    - New or changed findings.
    - Conflicting reviewer interpretations.
    - Unreviewed affected surfaces.
    - Evidence gaps.
12. Do not keep looping merely because unresolved findings exist. The Hostile Loop is read-only.
13. When reviewers either all-clear their issue-free scopes or return `FINDINGS_REVIEW_CLEAR` for scopes with findings, spawn final Alpha.
14. Final Alpha returns exactly one terminal state:
    - `## ALL_CLEAR`
    - `## Findings` plus `## Hostile Loop Handoff` with `Terminal State: FINDINGS_READY`
    - `## BLOCKED`

## Reviewer Standards

Reviewers must look for:

- Broken edge cases.
- Missing acceptance evidence.
- Invalid assumptions.
- Regression paths.
- Unhandled state transitions.
- Security, privacy, permission, or abuse failures.
- UI states that cannot be read, reached, understood, or operated.
- Missing rendered evidence when visual quality is in scope.
- Conflicts with active plans, repository instructions, or milestone scope.
- Findings that are duplicated, vague, under-severity, over-severity, or impossible to verify.

Reviewers must not report vague dissatisfaction. Every finding needs evidence, affected surface, required resolution, and verification.

## Alpha Responsibilities

Alpha must:

- Keep review bounded to the active contract.
- Convert broad concerns into discrete Review Units.
- Deduplicate reviewer findings.
- Preserve stricter interpretations when reviewer outputs conflict.
- Split units that are too broad.
- Merge duplicate or dependent units.
- Label blockers and dependencies.
- Decide whether the loop ends as `ALL_CLEAR`, `FINDINGS_READY`, or `BLOCKED`.

Alpha must not implement fixes.

## Integration Contract

When Hostile Loop ends in `FINDINGS_READY`, the `## Findings` section is the authoritative handoff artifact.

Other workflows should not need to parse reviewer transcripts, Alpha notes, or Review Units to begin work. Every implementation-relevant issue must appear as a standard finding with severity, evidence, affected files or flows, minimum context, required resolution, and verification.

Review Units may be preserved as supporting context, but they are not the handoff contract.

## Required Formats

Alpha Context Packet:

```markdown
## Context Packet

### Review Units

#### UNIT-ID

- **Claim Under Review:**
- **Relevant Context:**
- **Known Assumptions:**
- **Required Reviewers:**
- **Expected Evidence:**
- **Stop Condition:**
- **Open Findings:**
```

Reviewer findings and Alpha `FINDINGS_READY` output use `finding-report`:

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

Reviewer strict all-clear uses `all-clear-report`:

```markdown
## ALL_CLEAR

- **Agent:**
- **Milestone:**
- **Evidence:**
- **Unrun Checks:**
- **Additional Context Loaded:**
- **Confidence:** High.
```

Reviewer findings-completeness confirmation:

```markdown
## FINDINGS_REVIEW_CLEAR

- **Agent:**
- **Scope:**
- **Evidence:**
- **Findings Reviewed:**
- **Additional Findings:** None.
- **Unrun Checks:**
- **Additional Context Loaded:**
- **Confidence:** High.
```

Alpha `FINDINGS_READY` handoff metadata may be appended after the standard findings report:

```markdown
## Hostile Loop Handoff

- **Terminal State:** FINDINGS_READY.
- **Agent:** Alpha.
- **Scope:**
- **Reviewer Coverage:**
- **Findings Count:**
- **Deduplication Notes:**
- **Dependency Notes:**
- **Suggested Next Workflow:**
- **Handoff Readiness:**
- **Remaining Limits:**
```

Alpha blocked terminal state:

```markdown
## BLOCKED

- **Agent:** Alpha.
- **Scope:**
- **Blocking Gap:**
- **Why It Blocks Judgment:**
- **Smallest Needed Input:**
- **Findings Preserved So Far:**
- **Additional Context Loaded:**
```

## Completion Standard

The Hostile Loop is complete only when Alpha returns one of:

- `## ALL_CLEAR`: no actionable issues found within scope.
- `## Findings` plus `## Hostile Loop Handoff` with `Terminal State: FINDINGS_READY`: actionable issues exist, and the findings packet is complete enough for implementation handoff.
- `## BLOCKED`: the loop cannot reach a valid judgment with available evidence.

`FINDINGS_READY` is not a weaker all-clear. It is a different success state: hostile review found issues and completed a standard findings packet.
