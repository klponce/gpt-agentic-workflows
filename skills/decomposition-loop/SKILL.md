---
name: decomposition-loop
description: Use when Codex needs to inspect a codebase, identify long or encumbered modules, and refactor them into feature-oriented modules without behavior regressions. Trigger for decomposition planning or implementation, module splitting, feature-boundary extraction, reducing broad-read context, untangling coupled files, and deciding when backwards compatibility stubs should or should not be kept.
---

# Decomposition Loop

## Goal

Decompose large or encumbered modules into feature-owned code so future changes can be made by reading only the feature module, its direct tests, and narrow shared interfaces.

A feature is a set of related functions, types, tests, and local helpers that share a clear reason to change.

## Default Compatibility Stance

Treat decomposition as non-backwards compatible safe unless the user, repository policy, package boundary, published API, or migration plan explicitly requires compatibility.

- Preserve behavior, data semantics, and user-visible outcomes unless a product change is requested.
- Rewire callers to clean feature interfaces instead of leaving old import paths, proxy modules, re-export layers, deprecated aliases, or compatibility stubs.
- Keep compatibility shims only for explicit external contracts, and record the protected surface plus removal plan.

## Loop

1. Survey the codebase and rank candidate modules by size, responsibility mixing, import/export breadth, churn, test coverage, and review friction.
2. Select one high-value module and map its feature clusters before editing.
3. Establish regression protection with existing tests, characterization tests, snapshots, fixtures, type checks, builds, or manual probes.
4. Extract one coherent feature per pass, moving its functions, types, constants, tests, and private helpers together.
5. Rewire current callers to the new feature interface and remove unnecessary old entrypoints.
6. Verify behavior and context locality before continuing.
7. Stop when the remaining module is cohesive, orchestration-focused, or further extraction would add indirection without reducing read scope.

## Feature Mapping Rules

- Group by domain vocabulary, data flow, state ownership, side effects, caller sets, and tests.
- Treat tests as part of the feature context.
- Keep feature-specific helpers with the feature.
- Promote utilities to shared code only after at least two features demonstrably need them.
- Prefer leaf feature extraction before orchestration-layer extraction.
- Do not split a long function if it is one coherent operation.
- Do not create generic utility modules as dumping grounds.
- Do not combine decomposition with product fixes unless required to preserve behavior.
- Avoid circular dependencies.

## Verification

Run the baseline validation commands and targeted checks for each extracted feature. If automated coverage is insufficient, record manual verification steps and why automation is deferred.

After each extraction, confirm:

- Current callers still work after rewiring.
- Existing behavior and user-visible outcomes are preserved.
- The extracted feature can be understood from its module, direct tests, and narrow shared interfaces.
- Unrelated features no longer need to be read to modify this feature.
- The original module is smaller, simpler, or clearly orchestration-focused.

## Report Shape

Report the decomposition in this structure:

```markdown
## Decomposition Report

### Candidate
- Module:
- Reason flagged:
- Existing validation:

### Feature Map
- Feature:
- Owned functions/types/helpers:
- Clean interface:
- Explicit compatibility contract:
- Side effects:
- Tests:

### Extraction
- Moved:
- Left behind:
- Shared interfaces:
- Interface changes:
- Compatibility stubs retained:

### Verification
- Commands run:
- Results:
- Manual checks:
- Context-locality result:

### Follow-up
- Remaining coupling:
- Next candidate:
- Test gaps:
```
