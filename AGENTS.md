<!-- BEGIN PLATFORM-CONTROL MANAGED BLOCK -->
## Platform coordination

This repository is part of the coordinated platform-control allowlist.

- Control plane: `/home/kok4444/projects/platform-control`
- Projects allowlist: `/home/kok4444/projects/platform-control/config/projects.yaml`
- Compatibility matrix: `/home/kok4444/projects/platform-control/config/compatibility.yaml`
- Current initiative: `/home/kok4444/projects/platform-control/coordination/current-initiative.yaml`
- Changes to ai-core, Phoenix, VM100, shared ports, provider/fallback behavior, or tracing require a platform-control review.
- Local product changes remain allowed within this repository's own scope.
- Do not resolve a `pending_decision` independently.
- Infrastructure actions require a deployment lock.
- Finish with a handoff containing branch, base SHA, head SHA, tests, risks, and rollback.
- Repositories outside the allowlist are outside scope.
<!-- END PLATFORM-CONTROL MANAGED BLOCK -->

## Risk-based SDD

Choose the level from the actual diff. Reassess if scope grows. A single line can be critical.

- **S** — docs, typos or an isolated fix. Verify the affected example or test and run `git diff --check`. No new spec.
- **M** — bounded, backwards-compatible work. Put a short plan and acceptance criteria in the existing task or PR. Run affected suites and any relevant contract tests.
- **L** — shared API/schema, provider selection or fallback, tracing privacy, authorization, persistent state, migrations or deployment. Update the relevant spec, plan and tasks, test affected consumers, run `python -m pytest -q` and document rollback. Keep platform coordination above.

For UI changes only, inspect the affected state at 390×844 and 1440×900 using synthetic data. Verify layout, labels and primary action. Record screenshot locations and findings. Missing evidence means UI acceptance is pending. No browser step for library-only changes.

## Code Review Rules

- Require independent review only for L. A human or fresh read-only reviewer gets the original requirements, base-to-head diff and test results. Check compatibility, fallback behavior and possible data disclosure in traces. Report file, impact and reproducer for each defect.
- Record reviewer, reviewed SHA and verdict in the PR. Resolve blockers and re-review critical edits before merge. Self-review or an unavailable reviewer cannot supply this verdict.
- Report actual commands, outcomes and skips. These levels preserve branch protection, required checks and operator-only decisions.
