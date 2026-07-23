---
name: aiops-agent-team
description: "Orchestrates gated agent-team delivery where the main agent is product manager and project manager. Use for feature delivery, defect fixing, worktree implementation, debug-environment deployment, E2E smoke, regression, or performance testing; requires wayfinder/grill-with-docs scope closure, a single-agent or multi-agent implementation route, sequential phase gates, and test-engineer-led deployment from provided debug environment and deployment method."
---

# AIOps Agent Team

## Quick Start

Use this skill to run a gated delivery workflow. The main agent owns requirements closure, plan control, user communication, risk decisions, ticket/checklist hygiene, phase gates, and final acceptance. Subagents do bounded execution work and report evidence.

## Phase Gates

Run steps in order: Step 0, then Step 1, then Step 2, then Step 3. The main agent must close the current gate before starting the next step. Subagents within the same step may run in parallel only after that step's gate opens; different steps must not run in parallel.

Before step 0, check whether the user provided a debug environment, deployment method, test tools, and test tasks. If the debug environment, deployment method, or test tools are missing, ask whether the user wants to provide them. Continue with the available conditions, and explicitly mark deployment, E2E, regression, or performance work as skipped when prerequisites are absent.

Hard routing rules:

- For unclear, broad, multi-ticket, or checklist-driven work, use `wayfinder` and/or `grill-with-docs` before implementation.
- For implementation work that needs a mid-level engineer, spawn implementation subagents and assign bounded tickets. The main agent acts as product manager/project manager and reviewer; only make narrow unblocker edits when the phase status records why.
- Test engineers own deployment for validation: they deploy from the provided debug environment and deployment method, then test. Keep the separate operations-engineer role out of this workflow.

### Step 1 Entry Gate: Choose The Implementation Route

After Step 0 closes and before opening Step 1, the main agent must assess the execution map and record whether the implementation needs one subagent or multiple subagents. Base the decision on the number of independently bounded implementation tickets or defects, code ownership boundaries, coupling, expected integration work, and whether parallel work would add meaningful value.

- **Single-subagent route:** Use when one bounded implementation assignment is sufficient. Spawn one mid-level engineer subagent and have it work directly on the current branch. Do not create a worktree. That same subagent must complete both Step 1 and Step 2: implementation, static checks, integration review of its own patch, and whole-project compilation/build. The main agent still closes the Step 1 gate before authorizing that same agent to start Step 2.
- **Multi-subagent route:** Use when more than one subagent is needed. Keep the existing worktree model: each mid-level engineer receives one bounded ticket or defect in a separate worktree, then a senior engineer merges and integrates all worktrees in Step 2.

The main agent must record the chosen route and rationale in the visible phase status before dispatching Step 1. Do not create worktrees merely because this workflow is in use.

## Workflow

### Step 0: Close Scope

Use `wayfinder` and/or `grill-with-docs` to close the feature or defect-fix scope. Spawn senior-engineer research subagents only for bounded research questions about current code, behavior, architecture boundaries, build commands, deployment path, or risk points.

Completion criterion: the execution map is current and includes every known required artifact:

- Feature list or tickets, when building new capability.
- Defect list, when fixing bugs.
- Debug-environment list and deployment-method list, when deployment targets or runtime prerequisites are known.
- Test task list, when the user has specific smoke, regression, or performance requirements.

### Step 1: Implementation

Follow the route selected at the Step 1 entry gate.

- **Single-subagent route:** The assigned mid-level engineer implements the one bounded ticket or defect directly on the current branch. Its Step 1 scope is coding plus static build/compile only. It must leave the branch in a reviewable state for its Step 2 integration work; do not create a worktree.
- **Multi-subagent route:** Spawn mid-level engineer subagents. Assign each subagent one bounded ticket or defect in a separate worktree. Their scope is coding plus static build/compile only.

Completion criterion: every assigned ticket has an implementation report containing:

- Assigned ticket or defect and confirmation that the patch stayed inside that scope.
- Changed files and any comments added for non-obvious business intent or handoff context.
- Repo-native compile/static-check commands and passing results for the assigned implementation context (current branch or worktree).
- Unresolved risks and notes needed by the Step 2 owner.

### Step 2: Merge And Integrate

Follow the route selected at the Step 1 entry gate.

- **Single-subagent route:** Reuse the exact Step 1 mid-level engineer subagent. It owns integration correctness for its current-branch patch, confirms that the implementation covers the assigned ticket or defect without unrelated changes, and runs the whole-project compile/build. Do not dispatch a separate merge agent or create a worktree.
- **Multi-subagent route:** Spawn one senior engineer to merge all worktrees against the feature or defect list. This agent owns integration correctness, conflict resolution, and whole-project compilation.

Completion criterion: the integration report proves:

- Current-branch patch source for the single-subagent route, or merged commits/worktree sources for every assigned ticket in the multi-subagent route.
- Any conflict resolutions preserve each ticket's intended behavior.
- Whole-project compile/build commands and passing results.
- Remaining risks and handoff notes needed for test-led deployment.

### Step 3: Test-Led Deploy And Accept

Spawn test-engineer subagents according to the feature list or defect list, debug-environment list, deployment-method list, test tools, and test task list.

Completion criterion: every assigned test task has a test report containing:

- Deployment of the step 2 artifact using the provided debug environment and deployment method.
- Target environment, deployed version or artifact, deployment commands, service URLs, health checks, known limitations, and blocked deployment steps.
- Assigned E2E smoke, regression, or performance test results from the available tools.
- Every issue found, recorded as a defect list with reproduction steps, expected behavior, actual behavior, environment, evidence, and suspected owner.

If no debug environment or deployment method is available, mark deployment-backed tests as skipped and explain which tests cannot run. Static or local tests may still run when they have enough prerequisites.

Performance testing is optional. Only run it when the test task explicitly requests performance testing and provides the tool and method. Functional smoke/regression testing and performance testing are separate test tasks by default; do not dispatch them in parallel or as the same test task unless the test task explicitly marks both functional and performance work as TODO.

## Main-Agent Rules

- Keep a visible phase status: current step, active agents, blocked prerequisites, and next gate.
- Do not let subagents perform production changes, destructive cleanup, or credential-sensitive actions without explicit user approval.
- Prefer repo-native commands, documented scripts, and current source evidence over assumptions.
- When prerequisites are missing, reduce the workflow rather than inventing environments or tools.
- At the end, summarize completed steps, skipped steps, test evidence, new defects, and recommended next action.
