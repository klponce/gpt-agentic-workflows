---
name: execplan-authoring
description: Use when creating, revising, or validating ExecPlans or milestone execution plans that must be self-contained, living implementation contracts with progress, decisions, validation, idempotence, and recovery guidance.
---

# ExecPlan Authoring

Use this skill whenever a user asks to create, update, review, or validate an ExecPlan, implementation plan, milestone plan, or long-running project plan. An ExecPlan is a living, self-contained contract: a new agent or human should be able to read the plan plus the repository and continue work without prior chat history.

## Core Rules

- Begin with what the user can do after the milestone is complete.
- Make the plan self-contained for a novice maintainer: define terms, describe the current state, name exact files, and explain how to observe success.
- Treat the direction document as stable project direction and the ExecPlan as phase-specific implementation detail.
- Keep checked-in ExecPlans as normal Markdown files. Do not wrap the whole file in a single fenced code block.
- Keep included and excluded scope explicit.
- Prefer observable acceptance checks over internal-only claims.
- Include exact validation commands, working directory, and expected results where possible.
- Record design decisions with rationale, date, and author when available.
- Update `Progress` at every stopping point with checkbox entries and timestamps.
- Record unexpected implementation discoveries with evidence.
- Keep phase-specific work in milestone plans, not the stable direction document.
- Prefer prose for narrative sections. Use lists when they improve clarity; use checklists in `Progress`.
- If external knowledge is required, embed the necessary explanation in the plan or reference checked-in repository files.

## Standard Template

New or substantially revised ExecPlans should use this structure unless the repository defines a stricter local template:

```markdown
# M<N> ExecPlan: <Title>

## Purpose / Big Picture

## Goal

## Progress

## Surprises & Discoveries

## Decision Log

## Outcomes & Retrospective

## Context and Orientation

## Scope

## Current Starting Point

## Implementation Notes

## Plan of Work

## Concrete Steps

## Interfaces and Dependencies

## Deliverables

## Acceptance Checks

## Test Plan

## Idempotence and Recovery

## Assumptions

## Artifacts and Notes
```

For small documentation-only milestones, sections may be brief, but do not omit sections when the plan will guide implementation.

## Section Guidance

- `Purpose / Big Picture`: State the user-visible capability or operational outcome enabled by the milestone.
- `Goal`: Define the concrete finish line in plain language.
- `Progress`: Track dated checkbox entries. Update this whenever work pauses or a milestone state changes.
- `Surprises & Discoveries`: Record unexpected facts, constraints, bugs, or implementation discoveries with evidence.
- `Decision Log`: Record decisions with date, author, rationale, and alternatives when useful.
- `Outcomes & Retrospective`: Summarize what actually shipped, what changed from the plan, and follow-up risks.
- `Context and Orientation`: Explain repository layout, key files, concepts, and terms needed to start work.
- `Scope`: List included and excluded work explicitly.
- `Current Starting Point`: Describe the current implementation, existing tests, gaps, and known state.
- `Implementation Notes`: Capture design constraints, local patterns, data shapes, APIs, or architecture notes.
- `Plan of Work`: Give the high-level sequence of work.
- `Concrete Steps`: Provide executable, incremental steps with file paths and expected outcomes.
- `Interfaces and Dependencies`: Name external tools, internal APIs, data contracts, config, assets, or services involved.
- `Deliverables`: List the artifacts, behavior, documentation, or tests that must exist when complete.
- `Acceptance Checks`: Use observable checks tied to user-visible or contract-visible behavior.
- `Test Plan`: Include commands, working directory, manual checks, fixtures, and expected passing evidence.
- `Idempotence and Recovery`: Explain how to rerun steps, resume partial work, and recover from failures.
- `Assumptions`: List assumptions that affect implementation or verification.
- `Artifacts and Notes`: Link logs, screenshots, prototypes, generated files, or supporting notes.

## Prototyping and Risk Reduction

Use explicit prototyping milestones when unknowns could derail implementation. Keep prototypes additive, testable, and clearly labeled as prototypes. State how to run them, what evidence they should produce, and the criteria for promoting or discarding them.

Parallel implementations are acceptable during migrations or risky refactors when they reduce risk or keep tests passing. Describe how to validate both paths and how to retire the old path safely.

## Writing Process

1. Read the repository direction document, active issue or milestone, local AGENTS.md instructions, and existing related plans.
2. Inspect enough repository state to name actual files, commands, validation surfaces, and current gaps.
3. Draft the plan with the standard template. Keep prose concise but complete enough for a fresh agent.
4. Convert vague tasks into concrete steps with expected results.
5. Add acceptance checks and a test plan that prove completion from observable behavior.
6. Add idempotence and recovery notes for repeated runs, partial application, generated artifacts, and validation failures.
7. If revising an existing plan, preserve useful history and append progress, discoveries, decisions, and outcomes instead of rewriting away context.
8. When revising a plan materially, add a short note explaining what changed and why.

## Validation Checklist

Before finishing an ExecPlan, verify:

- A fresh agent could continue from the plan without reading prior chat.
- The plan identifies the active direction document and local contract.
- Scope boundaries are explicit.
- File paths are repository-relative and precise.
- Acceptance checks are externally observable.
- Test commands include working directory and expected outcomes.
- Progress, discoveries, decisions, and outcomes can be updated over time.
- Idempotence and recovery cover partial progress and reruns.
- The plan does not hide unresolved assumptions, blockers, or validation gaps.
