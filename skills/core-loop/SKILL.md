---
name: core-loop
description: Use when a milestone or behavior change must be implemented through the Alpha/Beta/Delta/Zeta/Epsilon Core Loop with strict findings preservation, main-agent implementation, reviewer all-clear, final Alpha validation, and Epsilon documentation sync.
---

# Core Loop Skill

Use this skill to orchestrate milestone implementation and review through custom subagents. The main agent owns the loop and must preserve complete evidence internally while forwarding curated context downstream by default.

## Required Agents

Summon these custom agents by name:

- `alpha`: read-only milestone assessor.
- `beta`: read-only bug investigator.
- `delta`: read-only security reviewer.
- `zeta`: UI/UX specialist, read-only during the Core Loop unless explicitly assigned otherwise.
- `epsilon`: read-write documentation steward.

Do not substitute built-in generic agents unless the custom agent is unavailable. If substitution is unavoidable, state the fallback clearly and preserve the same role contract.

## Context to Provide

Every spawned agent must receive enough context to make an independent judgment, but broad context should normally go only to Alpha and must still be bounded:

- Alpha receives a bounded assessment brief covering the current user request, chat session, project direction, active ExecPlan, scoped repository state, relevant documentation, validation status, rendered evidence, known limitations, unresolved findings, and preserved reports. Provide links or paths plus the reason each item matters; do not ask Alpha to rediscover the whole repository when the main agent can provide a scope map.
- Alpha should receive a main-agent intake packet when available: known findings, touched or suspected areas, relevant docs, checks already run, evidence already gathered, open uncertainties, explicit areas not yet inspected, and an expansion budget. Alpha starts from this intake and broadens only where needed to validate the milestone contract.
- Alpha receives any preflight Beta, Delta, or Zeta findings when preflight fan-out is used, then triages, deduplicates, dependency-labels, and chunks all findings into iterable Resolution Units inside the Context Packet.
- Follow-up Alpha passes also receive all downstream Additional Context Loaded reports plus updated codebase/evidence state, then use `delta-focused-follow-up` unless new evidence requires broader reassessment.
- The main agent implements one assigned Resolution Unit at a time using its findings, Minimum Context for Resolution, write scope, stop conditions, expected quick checks, and only relevant prior reports.
- Beta, Delta, and Zeta receive Alpha's curated Context Packet, relevant main-agent Resolution Reports, assigned review scope, changed-file summaries, and relevant Minimum Context for Resolution.
- Epsilon receives final Alpha all-clear, Context Packet, implementation/reviewer reports, checks run, and documentation-relevant repository state.

Do not summarize away evidence, reproduction notes, severity, affected files, required resolution, verification, Additional Context Loaded reports, or all-clear evidence.
Preserve complete subagent outputs internally even when sending curated inputs downstream.

## Core Loop Operating Model

The Core Loop is always async, timeboxed, evidence-led, and risk-scaled. There is no slower legacy mode. Preserve the same review guarantees while parallelizing all work that does not depend on a prior decision.

- Prepare a compact evidence packet before spawning agents: active contract, exact user request, changed/suspected files, known findings, checks already run, logs/evidence paths, and unresolved uncertainties.
- Scale review depth by risk. Narrow findings use compact packets, bounded main-agent implementation, applicable reviewers only, and justified `N/A` for irrelevant specialties. Broad, UI-heavy, security-sensitive, or unclear work uses full Beta/Delta/Zeta review and deeper validation.
- Give every spawned agent a hard budget in its prompt unless the task justifies a different one: initial Alpha 8-10 minutes, merge-only or follow-up Alpha 4-6 minutes, Beta/Delta/Zeta 8-10 minutes, final Alpha 5-7 minutes, and Epsilon 5 minutes. The prompt must tell the agent to reserve time to write the report before the deadline.
- Give Alpha an explicit assessment mode and expansion budget: `initial-bounded`, `merge-only`, `delta-focused-follow-up`, or `final-delta-validation`. For Alpha, name the highest-priority docs/files/evidence to inspect first, the maximum broadening trigger, and the surfaces that are intentionally out of scope for that pass.
- Poll agents in short intervals. Do not make repeated long `wait_agent` calls for the same role. If an agent exceeds its budget without a completed report, close it and spawn one narrower replacement using the preserved evidence packet.
- Attempt at most one replacement per stuck role. If the replacement also stalls, surface a concrete blocker to the user instead of silently continuing to wait.
- If Alpha cannot reach high-confidence all-clear within its deadline, it must return findings or an explicit assessment blocker listing the unverified acceptance checks and the smallest context needed next. Do not let Alpha continue open-ended discovery in pursuit of all-clear.
- Record a lightweight run ledger in working notes or the final report: role, spawn time, deadline, completion/close time, outcome, and whether time was active work or waiting.
- Report closed or replaced agents explicitly as `timed out`, `hung`, or `superseded`; do not hide them behind a successful replacement.
- State this instruction in every downstream prompt: "Stop after the scoped answer; do not broaden unless evidence conflicts."
- Forbid open-ended discovery loops such as "continue until 12 consecutive no-new-case iterations" unless the user explicitly requested a research sweep. For normal Core Loop review, agents inspect assigned surfaces and return findings or all-clear within budget.
- Prefer asynchronous overlap wherever dependencies allow it. Run Beta/Delta/Zeta in parallel, batch independent validation commands in parallel, and prepare read-only documentation impact notes while final Alpha is pending. Epsilon write sync still happens only after final Alpha all-clear.
- Keep dependency gates only where they affect correctness: Alpha defines Resolution Units before main-agent implementation, implementation resolves before reviewer judgment, reviewer findings return through Alpha, final Alpha validates closure before Epsilon write sync.

## Core Loop Steps

1. Identify the active milestone before starting.
2. Prepare a main-agent intake packet for Alpha whenever prior discovery exists. Include known findings, suspected/touched areas, relevant docs, evidence gathered, checks run, unresolved uncertainties, areas not yet inspected, and a prioritized inspection list. Do not ask Alpha to repeat broad discovery already captured unless the intake is weak, stale, or contradicted.
3. Always spawn initial `alpha` in `initial-bounded` mode with the intake packet plus scoped active milestone context: codebase scope map, docs, current evidence, validation status, chat session, unresolved findings, and any preserved reports. Alpha must start from the intake packet, inspect the prioritized list first, reserve time to report, and expand only for specific contradictions, missing acceptance evidence, or high-risk shared surfaces.
4. For large, risky, UI-heavy, security-sensitive, or unclear milestones, the main agent may also spawn read-only preflight `beta`, `delta`, and `zeta` in parallel with initial Alpha. Avoid preflight fan-out for narrow findings when the evidence packet is already sufficient. Preflight prompts must include the intake packet, a specialty-specific scope, a hard budget, and the stop-after-scoped-answer instruction so agents do not duplicate Alpha's full scan. Beta identifies functional prerequisites, likely regression traps, and missing test expectations. Delta identifies security-sensitive surfaces and blocker risks. Zeta identifies rendered-evidence needs, UI constraints, and likely ergonomics blockers. Preflight Beta/Delta/Zeta must return prerequisites or findings, not all-clear.
5. Before implementation starts, Alpha must triage, deduplicate, dependency-label, and chunk all available open work into iterable Resolution Units in the Context Packet. If preflight outputs arrive after initial Alpha has completed, spawn a `merge-only` Alpha triage follow-up with Alpha's initial assessment plus the preflight outputs before implementation starts. That follow-up may deduplicate, dependency-label, chunk, and resolve conflicts, but should load new repo context only for targeted contradictions or gaps. For later follow-up Alpha passes, include all downstream Additional Context Loaded reports and use `delta-focused-follow-up` unless new evidence invalidates the milestone scope.
6. Preserve Alpha's full output, including Context Packet and all Resolution Units, then close Alpha.
7. If Alpha returns strict all-clear before any implementation is needed, skip to Epsilon documentation sync.
8. If Alpha returns findings, process the Context Packet's Resolution Units sequentially. The main agent implements exactly one unit at a time using that unit's findings, Minimum Context for Resolution, allowed and forbidden write scope, stop conditions, expected quick checks, and relevant prior reports only.
9. After each unit, the main agent produces or updates a `## Resolution Report`, then performs an immediate scope and sanity check: changed files, forbidden-scope violations, unexpected shared coordination files, declared blockers, obvious parse/load errors, and quick diff hygiene. Defer broader main-agent review until all current units are resolved or blocked. If implementation touched forbidden scope, expanded beyond the unit without an explicit blocker, or left basic syntax/load breakage, preserve the report and route the issue back through Alpha.
10. After all current implementation units are resolved or blocked, perform one aggregate main-agent review of the combined changes, changed-file summary, unit reports, scope compliance, and obvious integration issues before spawning reviewers.
11. Spawn applicable `beta`, `delta`, and `zeta` reviewers in parallel against the updated state using Alpha's curated Context Packet, the relevant main-agent Resolution Reports, assigned review scope, changed-file summaries, affected surfaces, deadline, and relevant Minimum Context for Resolution. If a specialty is genuinely not applicable to a narrow change, Alpha may record a justified `N/A` instead of spawning a no-op reviewer. Reviews must inspect changed surfaces and validation evidence first; broaden beyond affected surfaces only when shared/core files, security-sensitive surfaces, UI-wide patterns, or evidence conflicts justify it.
12. Preserve each reviewer result, including Additional Context Loaded, and close each completed reviewer immediately.
13. If any reviewer returns findings, pass all reviewer findings and preserved Additional Context Loaded reports back to `alpha`. Alpha must deduplicate, incorporate relevant context, emit updated Resolution Units, and use `delta-focused-follow-up` unless new evidence requires broader reassessment. For narrow follow-up findings, use `delta-focused-follow-up` with a short deadline. Repeat from the implementation unit pass.
14. If `beta`, `delta`, and `zeta` all return strict all-clear, return to `alpha` for final milestone validation in `final-delta-validation` mode.
15. Preserve final Alpha output and close Alpha.
16. After final Alpha all-clear, spawn `epsilon` with final Alpha all-clear, Context Packet, implementation/reviewer reports, checks run, session context, deadline, and relevant repo state. Optional read-only documentation impact prechecks may run while final Alpha is pending, but Epsilon's write sync still happens only after final Alpha all-clear.
17. Preserve Epsilon's Documentation Sync Report, review documentation changes, then close Epsilon.

Final milestone completion requires reviewer all-clear, final Alpha all-clear, and Epsilon documentation sync. Do not terminate on Alpha all-clear alone.

## Implementation Pass Constraints

The main agent is the Core Loop implementer and resolver, not the owner of Core Loop validation.

- Use a bounded write scope, explicit findings to resolve, a quick-check expectation, and a clear stop condition.
- Implement exactly one Resolution Unit per pass unless the units are explicitly merged by Alpha.
- Treat additional repo-structure rediscovery as a packet-specificity issue unless there is a concrete implementation-discovered reason. The Resolution Report must classify any Additional Context Loaded as `missing from unit`, `stale in unit`, `ambiguous in unit`, or `implementation-discovered`.
- Report whether every changed file stayed within the unit's allowed scope and avoided the forbidden scope.
- Stop and surface a blocker instead of expanding scope when the fix requires unrelated files, shared coordination files not listed in the unit, broad refactors, new architecture decisions, or heavy validation outside the expected quick checks.
- If extra context is needed, load the smallest targeted files/docs needed to resolve the assigned unit and explain why the unit was insufficient.
- Run only quick, targeted checks needed to confirm the patch is coherent.
- Do not take over broad acceptance validation, regression review, rendered evidence review, or milestone completion judgment.
- Report any deferred or recommended heavier checks in the Resolution Report instead of expanding into reviewer work.
- Beta owns deeper functional validation and regression review after implementation reports.
- Zeta owns UI, perceptual, rendered-evidence, and interaction review when those concerns are in scope.
- Alpha owns milestone assessment and final validation against the active milestone contract.

## Drift Guards

- Read-only agents must not mutate files.
- Zeta must be read-only during Core Loop review.
- Zeta must evaluate milestone UI/UX, perceptual readability, and interaction ergonomics against the target window, resolution, display scale, or window mode when that context matters.
- If target display size, resolution, display scale, or window mode matters, Zeta's all-clear evidence must cite what target was inspected and how it was inspected.
- Zeta must report missing rendered evidence as a finding when visual quality, readability, layout, or interaction ergonomics are in scope.
- The main agent must not bypass Alpha triage, reviewer all-clear, final Alpha validation, or Epsilon sync while implementing Core Loop changes.
- Alpha is the primary context gateway. All new findings after review return through Alpha for deduplication, context routing, and Resolution Unit updates before further implementation.
- Downstream agents should start from Alpha's curated packet and per-finding or per-unit minimum context, then load more only when necessary.
- Downstream prompts must include a scoped stop condition and the instruction not to broaden unless evidence conflicts.
- Downstream agents must report any extra loaded context as Additional Context Loaded with paths/docs and why.
- Security findings from `delta` take priority over feature polish.
- If agent outputs conflict, preserve the stricter interpretation until resolved.
- The loop must not return to final Alpha or terminate on only `beta` and `delta` all-clear; `zeta` must also clear.
- Final Alpha validation after Beta/Delta/Zeta all-clear must use `final-delta-validation`: verify milestone closure, unresolved finding state, reviewer evidence consistency, changed surfaces, and conflicts rather than repeating full specialty reviews without cause.
- Final Alpha must receive a hard deadline, prioritized checklist, changed-surface summary, reviewer all-clear evidence, and explicit instruction to report unresolved verification blockers instead of broadening. If it stalls past deadline, close it and spawn one narrower final Alpha replacement using the same preserved evidence packet and no repo reads outside the listed changed surfaces unless a named contradiction requires it.
- The loop must not terminate while blocker or high-severity findings remain unresolved.
- Documentation sync must not be skipped after final Alpha validation.
- Surface unresolved blockers to the user rather than hiding them behind vague status.
- Final reports must distinguish active implementation/review work from time spent waiting on agents or processes when latency was material.

## Required Formats

Require agents to use their configured report formats:

- Alpha: `## Findings` with per-finding Minimum Context for Resolution plus `## Context Packet` containing Resolution Units when findings exist, or `## ALL_CLEAR`.
- Main agent implementation: `## Resolution Report`.
- Beta/Delta/Zeta preflight: `## Findings` or prerequisites only, never `## ALL_CLEAR`.
- Beta/Delta/Zeta reviewers: `## Findings` or `## ALL_CLEAR`.
- Epsilon: `## Documentation Sync Report`.
