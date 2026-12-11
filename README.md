# gpt-agentic-workflows

Multi-agent workflows for [OpenAI Codex](https://developers.openai.com/codex/): five role-based subagents and a set of skills that orchestrate them through implementation, design, adversarial review and refactoring loops.

I built this after noticing that, with the models available at the time, a group of agents with predefined instructions and specialized roles was more effective at development work than me instructing a single agent turn by turn.

Each agent here has one job: assessing, finding bugs, security review, UI/UX review or documentation. The loops define how they hand work to each other, so a milestone can go from plan to reviewed, documented result without me steering every step.

## How it works

- **One gateway.** Alpha, the assessor, is the only agent that receives broad context. It breaks the work into bounded *Resolution Units* and gives every other agent a curated *Context Packet*, not the whole repository.
- **Hub-and-spoke routing.** Agents don't message each other. Every finding goes back to Alpha, which removes duplicates, labels dependencies and decides what happens next. When two reports conflict, the stricter one wins.
- **Minimum context.** Every finding carries its own *Minimum Context for Resolution*, which is just what's needed to fix or verify it. Any agent that loads more must report it and say why (`missing from unit`, `stale in unit`, `ambiguous in unit` or `implementation-discovered`), which shows where the handoff was too thin.
- **Strict all-clear.** An all-clear needs cited evidence, a list of the checks that weren't run (with reasons) and *High* confidence. A partial pass, an unverified claim or "looks good" doesn't count. Implementation and design reports are evidence, never an all-clear.
- **Bounded runs.** Each agent gets a hard time limit and has to reserve time to write its report. An agent that stalls is replaced once with a narrower prompt; if the replacement stalls too, the loop reports a blocker to the user instead of waiting. Every prompt that goes to another agent includes: *"Stop after the scoped answer; do not broaden unless evidence conflicts."*

## Agents

| Agent | Role | Access | Model | Report skills |
|---|---|---|---|---|
| [Alpha](agents/alpha.toml) | Milestone assessor and context gateway. Triages, chunks work into Resolution Units, makes the final call. | read-only | `gpt-5.5` | `context-packet`, `finding-report`, `all-clear-report` |
| [Beta](agents/beta.toml) | Bug and regression investigator | read-only | `gpt-5.4` | `finding-report`, `all-clear-report` |
| [Delta](agents/delta.toml) | Adversarial security and abuse-risk reviewer | read-only | `gpt-5.5` | `finding-report`, `all-clear-report` |
| [Zeta](agents/zeta.toml) | UI/UX reviewer, and prototype designer in the Design Loop | read-only when reviewing; writes only to the design workspace when designing | `gpt-5.4` | `finding-report`, `all-clear-report`, `design-report` |
| [Epsilon](agents/epsilon.toml) | Documentation steward, runs after final all-clear | workspace-write | `gpt-5.4-mini` | `documentation-report` |

Replace `<CODEX_HOME>` in the agent files with your Codex folder (usually `~/.codex`).

## Loops

| Loop | Purpose | Agents | Ends when |
|---|---|---|---|
| [`core-loop`](skills/core-loop/SKILL.md) | Implement a milestone and review it | Alpha, Beta, Delta, Zeta, Epsilon (main agent implements) | Beta, Delta and Zeta all clear, then final Alpha all-clear, then Epsilon documentation sync |
| [`design-loop`](skills/design-loop/SKILL.md) | Prototype UI/UX before production work | Alpha, Zeta (designing), Beta | Alpha returns a strict design all-clear, backed by rendered evidence |
| [`hostile-loop`](skills/hostile-loop/SKILL.md) | Adversarial, read-only review of code, a plan or a claim | Alpha, Beta, Delta, Zeta | Alpha returns `ALL_CLEAR`, `FINDINGS_READY` or `BLOCKED` |
| [`decomposition-loop`](skills/decomposition-loop/SKILL.md) | Split large modules into feature-owned code without regressions | Main agent only | The remaining module is cohesive, or further splitting adds indirection without reducing what has to be read |

### Core Loop

```mermaid
flowchart TD
    A[Main agent prepares intake packet] --> B[Alpha: initial-bounded assessment]
    A -. optional preflight .-> P[Beta / Delta / Zeta preflight]
    P --> M[Alpha: merge-only triage]
    B --> C{All-clear?}
    M --> C
    C -- yes --> E[Epsilon: documentation sync]
    C -- findings --> D[Main agent implements one Resolution Unit at a time]
    D --> R[Beta, Delta, Zeta review in parallel]
    R -- any findings --> F[Alpha: delta-focused follow-up]
    F --> D
    R -- all clear --> V[Alpha: final-delta-validation]
    V -- all-clear --> E
    V -- findings --> F
```

Alpha runs in one of four modes, depending on where the loop is:

- `initial-bounded`: first assessment, starting from the intake packet
- `merge-only`: combines preflight reports without loading new context
- `delta-focused-follow-up`: reviews only what changed since the last pass
- `final-delta-validation`: confirms the milestone is closed without repeating the specialist reviews

## Report skills

| Skill | Used by | Output |
|---|---|---|
| [`context-packet`](skills/context-packet/SKILL.md) | Alpha | `## Context Packet` with Resolution Units: scope, dependency label, allowed and forbidden files, expected checks, stop conditions |
| [`finding-report`](skills/finding-report/SKILL.md) | Alpha, Beta, Delta, Zeta | `## Findings`: severity, evidence, affected files, Minimum Context for Resolution, required fix, verification |
| [`all-clear-report`](skills/all-clear-report/SKILL.md) | Alpha, Beta, Delta, Zeta | `## ALL_CLEAR`: evidence, unrun checks, extra context loaded, confidence |
| [`resolution-report`](skills/resolution-report/SKILL.md) | Main agent | `## Resolution Report`: findings addressed, files changed, checks run, scope compliance, residual risk |
| [`design-report`](skills/design-report/SKILL.md) | Zeta | `## Design Report`: artifacts changed, rendered evidence, handoff notes |
| [`documentation-report`](skills/documentation-report/SKILL.md) | Epsilon | `## Documentation Sync Report` |
| [`execplan-authoring`](skills/execplan-authoring/SKILL.md) | Main agent | A self-contained milestone plan (ExecPlan) that the loops check work against |

## Limitations

- These are prompts and configuration, not code. The rules are enforced by the agents following their instructions, so a model can still break a rule.
- Time limits and polling depend on the orchestrating agent following the loop; Codex doesn't enforce them.
