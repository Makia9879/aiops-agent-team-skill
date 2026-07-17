---
name: aiops-agent-team
description: Orchestrates an agent team delivery workflow where the main agent acts as product manager and project manager while subagents research, code, compile, merge, deploy, and test. Use when the user wants a multi-agent workflow for new features, defect fixes, worktree-based implementation, environment deployment, E2E smoke/regression testing, or performance testing with explicit debug environments and test tools.
---

# AIOps Agent Team

## Quick Start

Use this skill to run a staged delivery workflow. The main agent owns requirements closure, plan control, user communication, risk decisions, and final acceptance. Subagents do bounded execution work and report evidence; they do not silently change scope or skip required gates.

Before step 0, check whether the user provided a debug environment, environment list, test tools, and test tasks. If the debug environment or test tools are missing, ask whether the user wants to provide them. Continue with the available conditions, and explicitly mark deployment, E2E, regression, or performance steps as skipped when prerequisites are absent.

## Workflow

### Step 0: Close Scope

Use `wayfinder` and `grill-with-docs` to interview the user until the required feature or defect-fix scope is closed enough to execute. Spawn several senior-engineer subagents to research the project code, current behavior, architecture boundaries, build commands, deployment path, and risk points.

Produce one of these artifacts:

- Feature list or tickets, when building new capability.
- Defect list, when fixing bugs.
- Environment list, when deployment targets or runtime prerequisites are known.
- Test task list, when the user has specific smoke, regression, or performance requirements.

### Step 1: Worktree Implementation

Spawn several mid-level engineer subagents. Assign each subagent one bounded ticket or defect in a separate worktree. Their scope is coding plus static build/compile only.

Require each implementation subagent to:

- Stay inside its assigned ticket or defect.
- Add useful comments where business intent or handoff context is not obvious.
- Run the repo-native compile/static checks until there are no compile errors in its worktree.
- Report changed files, commands run, unresolved risks, and notes needed by the merge agent in step 2.

### Step 2: Merge And Integrate

Spawn one senior engineer to merge all worktrees against the feature or defect list. This agent owns integration correctness, conflict resolution, and whole-project compilation.

Require the merge agent to:

- Preserve each ticket's intended behavior while resolving conflicts.
- Re-run whole-project compile/build checks.
- Fix compile failures caused by integration, type contracts, imports, generated code, config, or business-flow mismatch.
- Produce an integration report with commits or worktree sources merged, build commands, remaining risks, and handoff notes for deployment.

### Step 3: Deploy Environment

Spawn one operations engineer only when an environment list or deployable debug environment is available. Deploy the step 2 artifact using the repo-native deployment path and produce a short environment report for test agents.

The environment report must include target environment, deployed version or artifact, deployment commands, service URLs, health checks, known limitations, and any blocked deployment steps. If no environment is available, mark step 3 as skipped and explain which later tests cannot run.

### Step 4: Test And Accept

Spawn test-engineer subagents according to the feature list or defect list, environment report, test tools, and test task list. Use available tools for E2E smoke tests and regression tests. Record every issue found as a new defect list with reproduction steps, expected behavior, actual behavior, environment, evidence, and suspected owner.

Performance testing is optional. Only run it when the test task explicitly requests performance testing and provides the tool and method. Functional smoke/regression testing and performance testing are separate test tasks by default; do not dispatch them in parallel or as the same test task unless the test task explicitly marks both functional and performance work as TODO.

## Main-Agent Rules

- Keep a visible phase status: current step, active agents, blocked prerequisites, and next gate.
- Do not let subagents perform production changes, destructive cleanup, or credential-sensitive actions without explicit user approval.
- Prefer repo-native commands, documented scripts, and current source evidence over assumptions.
- When prerequisites are missing, reduce the workflow rather than inventing environments or tools.
- At the end, summarize completed steps, skipped steps, test evidence, new defects, and recommended next action.
