---
name: design-loop
description: Use for pre-implementation UI/UX prototyping through Alpha, Zeta, and Beta before production implementation begins, with rendered evidence and Alpha design all-clear as the completion signal.
---

# Design Loop Skill

Use this skill to orchestrate pre-implementation design work through custom subagents. The main agent owns the loop and must preserve complete findings, reports, and rendered evidence internally while forwarding curated context downstream by default.

## Required Agents

Summon these custom agents by name:

- `alpha`: read-only design milestone assessor.
- `zeta`: active UI/UX designer for prototype creation or revision inside the design workspace.
- `beta`: read-only design prototype bug reviewer.

Do not substitute built-in generic agents unless the custom agent is unavailable. If substitution is unavoidable, state the fallback clearly and preserve the same role contract.

## Context to Provide

Every spawned agent must receive enough context to make an independent judgment, but design assessment context should normally go only to Alpha and must still be bounded:

- Alpha receives a bounded design assessment brief covering the current user request, chat session, project direction, active ExecPlan, production UI/runtime context, current design artifacts, rendered evidence, documentation, known limitations, unresolved findings, and preserved reports. Provide paths plus the reason each artifact or evidence item matters; do not ask Alpha to rediscover the whole design space when the main agent can provide a scope map.
- Alpha should receive a main-agent design intake packet when available: known design findings, changed or suspected artifacts/states, relevant docs, rendered evidence already gathered, checks already run, open uncertainties, states or viewports not yet inspected, and an expansion budget. Alpha starts from this intake and broadens only where needed to validate the design milestone.
- Alpha receives any preflight Beta or read-only Zeta findings when design preflight fan-out is used, then triages, deduplicates, dependency-labels, and chunks design work into iterable Resolution Units.
- Follow-up Alpha passes receive updated artifacts plus all Beta/Zeta Additional Context Loaded reports and design reports, then use `delta-focused-follow-up` unless new evidence requires broader reassessment.
- Zeta receives only one assigned design Resolution Unit at a time, including its design findings, Minimum Context for Resolution, allowed design workspace scope, forbidden scope, current relevant artifacts, and required evidence paths.
- Beta receives updated artifacts, Zeta's Design Report, assigned verification scope, and the minimum context needed to verify prototype defects.

Do not summarize away findings, reproduction notes, evidence, severity, required resolution, rendered evidence, or handoff notes.
Preserve complete subagent outputs internally even when sending curated inputs downstream.

## Design Loop Operating Model

The Design Loop is async, timeboxed, evidence-led, and risk-scaled.

- Give Alpha a hard budget in its prompt unless the task justifies a different one: initial Alpha 8-10 minutes, merge-only or follow-up Alpha 4-6 minutes, and final Alpha 5-7 minutes. The prompt must tell Alpha to reserve time to write the report before the deadline.
- Give Alpha an explicit assessment mode and expansion budget: `initial-bounded`, `merge-only`, `delta-focused-follow-up`, or `final-delta-validation`. For Alpha, name the highest-priority docs, artifacts, states, viewports, and rendered evidence to inspect first, the maximum broadening trigger, and the surfaces that are intentionally out of scope for that pass.
- If Alpha cannot reach high-confidence design all-clear within its deadline, it must return findings or an explicit assessment blocker listing the unverified design acceptance checks, missing rendered evidence, and the smallest context needed next.
- State this instruction in every downstream prompt: "Stop after the scoped answer; do not broaden unless evidence conflicts."

## Design Loop Steps

1. Identify the active milestone and confirm design work is in scope.
2. Prepare a main-agent design intake packet for Alpha whenever prior discovery exists. Include known design findings, suspected or changed artifacts/states, relevant docs, rendered evidence gathered, checks run, unresolved uncertainties, states or viewports not yet inspected, and a prioritized inspection list. Do not ask Alpha to repeat broad discovery already captured unless the intake is weak, stale, or contradicted.
3. Always spawn initial `alpha` in `initial-bounded` mode with the design intake packet plus scoped design context: user request, chat session, project direction, active ExecPlan, relevant codebase state, documentation, current design artifacts, rendered evidence, known limitations, unresolved findings, and preserved reports. Alpha must start from the intake packet, inspect the prioritized list first, reserve time to report, and expand only for specific contradictions, missing design acceptance evidence, or high-risk shared design surfaces.
4. For large, risky, ambiguous, or UI-heavy design milestones, the main agent may also spawn read-only preflight `beta` and read-only `zeta` in parallel with initial Alpha. Preflight prompts must include the design intake packet and a specialty-specific scope so agents do not duplicate Alpha's full scan. Beta identifies prototype verification prerequisites, likely broken states, and missing evidence expectations. Read-only Zeta identifies UX constraints, rendered-evidence needs, design risks, and likely ergonomics blockers. Preflight Beta/Zeta must return prerequisites or findings, not all-clear.
5. Before design writes start, Alpha must triage, deduplicate, dependency-label, and chunk all available open design work into iterable Resolution Units in the Context Packet. If preflight outputs arrive after initial Alpha has completed, spawn a `merge-only` Alpha triage follow-up with Alpha's initial assessment plus the preflight outputs before sending work to write-mode Zeta. That follow-up may deduplicate, dependency-label, chunk, and resolve conflicts, but should load new artifact context only for targeted contradictions or gaps. For later follow-up Alpha passes, include updated artifacts plus all Beta/Zeta Additional Context Loaded reports and design reports and use `delta-focused-follow-up` unless new evidence invalidates the design milestone scope.
6. Preserve Alpha's full output, including Context Packet and Resolution Units, then close Alpha.
7. If Alpha returns strict design all-clear, the Design Loop terminates.
8. If Alpha returns findings, process the Context Packet's Resolution Units sequentially. Spawn `zeta` once per design unit with that unit's assigned findings, Minimum Context for Resolution, current relevant artifacts, allowed design workspace scope, forbidden scope, required evidence paths, changed states/viewports, and relevant prior reports only.
9. Instruct `zeta` that it is the active designer for this pass and may write only inside the specified design workspace and assigned unit scope.
10. Require `zeta` to create or update runnable HTML/CSS/JS prototypes, supporting design artifacts, and rendered evidence for the assigned unit.
11. Require `zeta` to stop when the assigned design unit is implemented with evidence or when a blocker requires main-agent/user intervention. Zeta must not expand into unrelated units without Alpha re-chunking.
12. Preserve each Zeta Design Report, then perform a light scope-compliance check only: changed artifacts, forbidden-scope violations, missing required evidence for changed states/viewports, and declared blockers. Defer broader main-agent design review until all current Zeta units are resolved or blocked.
13. After all current Zeta units are resolved or blocked, perform one aggregate main-agent review of the combined design artifacts, rendered evidence, changed-state/viewport matrix, unit reports, scope compliance, and obvious integration issues before spawning Beta.
14. Spawn `beta` with updated artifacts, relevant Zeta Design Reports, assigned verification scope, changed-artifact summaries, changed states/viewports, and the minimum context needed to verify prototype defects. Beta review must remain thorough within the assigned prototype scope; broaden beyond changed states/viewports only when shared design systems, global layout, navigation, accessibility, or evidence conflicts justify it.
15. Preserve Beta's full output, then close Beta.
16. If Beta returns findings, pass Beta's complete findings, the prior Zeta reports, and preserved Additional Context Loaded reports back to `alpha` in `delta-focused-follow-up` mode, not directly to Zeta. Alpha must deduplicate, incorporate relevant context, emit updated design Resolution Units, and decide whether new evidence requires deeper reassessment.
17. If Beta returns strict all-clear, return to `alpha` in `final-delta-validation` mode against the updated design artifacts, rendered evidence, unresolved finding state, and consistency of Beta/Zeta reports.
18. Repeat until Alpha returns strict design all-clear or a blocker requires user/main-agent decision.

The Design Loop must not terminate on Zeta's confidence or Beta's all-clear. Alpha's strict design all-clear is the only normal completion signal.

## Design Evidence Rules

- Visual, readability, layout, or interaction claims require rendered evidence such as screenshots, browser captures, movie frames, or live GUI inspection.
- Source-only inspection is not enough for visual or interaction claims.
- Geometry-only checks, bounds checks, and no-overlap checks are not sufficient evidence of readability.
- Zeta must not claim future milestone behavior as implemented unless the prototype explicitly marks it as conceptual.
- If design discoveries require production implementation, record them as handoff notes rather than editing production code.
- When working from a design Resolution Unit, Zeta should produce only the evidence required for that unit and report any additional context as missing from unit, stale in unit, ambiguous in unit, or design-discovered.
- Rendered evidence should focus on states, interactions, and viewports changed by the assigned unit. Reuse prior rendered evidence for unchanged states unless a shared design system, global layout, navigation, accessibility, or evidence conflict could invalidate it.

## Drift Guards

- Design work is limited to the parent-specified design workspace.
- Zeta must not edit production files, project configuration, tests, validation hooks, runtime assets, milestone plans, or root documentation during Design Loop work.
- Zeta must stop and report a blocker instead of expanding scope when the design fix requires unrelated artifacts, production code, project configuration, broad redesign, new product decisions, or rendered evidence outside the assigned changed-state/viewport matrix.
- Alpha is the primary design-context gateway. All Beta findings return through Alpha for deduplication, context routing, and Resolution Unit updates before they reach Zeta.
- Zeta and Beta should start from Alpha's curated packet and per-finding or per-unit minimum context, then load more only when necessary.
- Zeta and Beta must report any extra loaded context as Additional Context Loaded with paths/docs and why.
- Zeta's read-write posture in this loop does not change Zeta's read-only reviewer posture in the Core Loop.
- Zeta's Design Report is evidence for Beta and Alpha, not design all-clear.
- Alpha must not clear design work without rendered evidence when visual, readability, or interaction ergonomics are in scope.
- Beta must review Zeta's updated prototype before the loop returns to Alpha unless Alpha has already returned strict all-clear.
- Final Alpha design validation after Beta all-clear must use `final-delta-validation`: verify design acceptance, rendered evidence, unresolved finding state, report consistency, and changed artifacts rather than repeating full prototype review without cause.
- The main agent must preserve the stricter interpretation when Alpha, Zeta, and Beta disagree.
- If design findings require a product decision outside project direction or the active ExecPlan, ask the user rather than hiding the blocker.

## Required Formats

Require agents to use their configured report formats:

- Alpha: `## Findings` with per-finding Minimum Context for Resolution plus `## Context Packet` containing design Resolution Units when findings exist, or `## ALL_CLEAR`.
- Zeta: `## Design Report`.
- Beta/Zeta preflight: `## Findings` or prerequisites only, never `## ALL_CLEAR`.
- Beta: `## Findings` or `## ALL_CLEAR`.
