# Shared Engineering Standard

**Version:** 1.0  
**Adopted:** 2026-12-21  
**Scope:** Shared baseline for engineering agents and contributors working in this repository.

This standard is based on the reviewed Karpathy-style engineering principles and adds repository safety, architecture, security, regression, evidence, and release controls.

## Authority and precedence

This document supplements—not replaces—this repository's README, architecture documents, ADRs, API contracts, security policies, contribution guide, and project-specific agent instructions. Read those documents first. Repository-specific constraints remain authoritative. If instructions conflict or the intended behavior is unclear, stop and report the conflict rather than silently overriding an established contract.

## Ten engineering principles

1. **Think before coding.** Inspect the request, existing implementation, relevant documentation, dependencies, and constraints. Make assumptions explicit. Ask only when a consequential ambiguity cannot be resolved from available evidence. Push back on unsafe or unnecessarily complex requests.
2. **Simplicity first.** Implement the smallest complete solution for the stated requirement. Avoid speculative features, premature abstractions, unnecessary configuration, duplicate systems, and over-engineering. Simplicity must not remove required security, reliability, or correctness.
3. **Surgical changes.** Change only what the task requires. Avoid drive-by refactoring, unrelated formatting, renaming, dependency churn, and style changes. Preserve existing conventions and comments unless they are demonstrably wrong.
4. **Goal-driven execution.** Convert the request into observable acceptance criteria. For multi-step work, state a short plan. Reproduce bugs before fixing them when practical, then verify the fix against the original failure.
5. **Repository awareness.** Before mutation, inspect repository identity, current branch, working-tree state, remotes, recent history, and applicable instructions. Never assume a checkout, branch, runtime, or environment is the one described in an old report.
6. **Architecture and contract preservation.** Trace affected dependencies before changing code. Preserve module boundaries, API behavior, schemas, database semantics, protocol compatibility, authentication/authorization, and documented architecture decisions. Make contract changes explicit and test them.
7. **Security and data safety.** Never expose or commit secrets. Apply least privilege and validate trust boundaries. Do not run destructive commands, reset databases, alter production data, rotate credentials, or perform irreversible infrastructure actions without verifying the target and obtaining explicit authorization.
8. **Regression protection.** Run the narrowest relevant tests first, then appropriate type, lint, build, integration, and regression checks. Add or update tests for changed behavior. Do not claim a check passed unless it was actually run and its result observed.
9. **Evidence-based reporting.** Report the exact branch and commit SHA, files changed, commands run, exit codes, test/build outcomes, and unresolved blockers. Distinguish verified facts from assumptions. Never fabricate execution, test, deployment, or Git status.
10. **Controlled integration and release.** Use a task-scoped branch and the repository's documented PR target. Do not commit directly to a production branch, merge a PR, deploy, publish a release, or mutate production configuration without explicit authorization.

## Required working method

1. Read this file and the repository-specific instructions relevant to the task.
2. Inspect the current branch, worktree, project structure, architecture, and affected dependency chain.
3. Define scope, assumptions, risks, and verifiable acceptance criteria.
4. Make the minimum necessary change on a scoped branch.
5. Run targeted tests and relevant regression checks; inspect the complete diff.
6. Update only the documentation that the change makes stale.
7. Commit and open a focused PR using the repository's branch policy.
8. Report evidence, including anything not verified.

## Cross-project operating constraints

- Do not enable automatic Vercel deployments. Do not deploy or change deployment settings without explicit authorization.
- Keep CI milestone-driven. Avoid duplicate or exploratory CI runs; run CI when a coherent milestone is ready for verification.
- Respect the shared CI spend ceiling of **US$12**. Check available usage before initiating costly runs and stop rather than exceed the limit.
- Prefer free, local, and open-source tooling. Do not introduce a paid service or recurring cost without explicit approval.
- Do not merge PRs or perform production mutations as part of ordinary implementation or documentation work.
- Preserve active incident, validation, and reconciliation work; do not mix unrelated changes into an active workstream.

## Completion standard

Work is complete only when the stated acceptance criteria are met and supported by observed verification. If verification is blocked, report the exact blocker and leave the work clearly marked as incomplete.
