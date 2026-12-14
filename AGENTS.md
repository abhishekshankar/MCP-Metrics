<!-- ci-tenets:start (synced from ~/code/_policies/ci-tenets.md; edit there, then re-run sync-ci-tenets.sh) -->
# CI tenets (all projects, all agents)

Canonical copy: `/Users/abhi/code/_policies/ci-tenets.md`. Applies to every repo under `~/code`, and to every coding agent (Claude Code, Codex, Cursor, others). A repo's own `AGENTS.md` may be stricter, never looser. Owner's goals: CI that is **ultra quick** and **cheap**. When the two conflict, find a way to run less, not a bigger machine.

These are hard rules. An agent that cannot follow one stops and tells the user instead of working around it.

## 1. Run only what the change needs
- PR checks run only the jobs, packages and test suites affected by the PR's changed files (Turborepo `--affected`/`--filter`, `paths`/`paths-ignore`, or a changed-files step). Docs-only, comment-only and asset-only changes run no build or test jobs.
- The full suite runs on `main` on a schedule (at most every 6 hours, and only if there are new commits) plus manual `workflow_dispatch`. Do not run the full suite on every push to `main`.
- Draft PRs run no CI (`if: github.event.pull_request.draft == false`; trigger on `ready_for_review`). Agents open PRs as drafts and mark them ready only when the work is finished.
- Secret scans on PRs scan only the PR's commits. Full-history scans run on the `main` schedule.
- No scheduled/cron workflows except the `main` full run and jobs the user explicitly asked for.

## 2. Fast
- Target: a typical PR's checks finish in **5 minutes or less** wall-clock. Over 10 minutes is a defect to fix.
- Independent checks (typecheck, lint, each test suite, build) run as separate parallel jobs, not steps in one serial job, when that makes the PR wait less.
- Every job sets `timeout-minutes`, normally 15 or less. No job may run without a timeout.
- Cache dependencies (pnpm/npm/pip store) and build/test outputs for unchanged inputs. An uncached step longer than 60 seconds needs a written reason in the workflow.
- `concurrency` with `cancel-in-progress: true`, grouped per PR (`${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}`). Never cancel across different PRs.

## 3. Cheap compute
- Never add GitHub-hosted runner minutes or larger GitHub-hosted runners for private repos. Where the repo has an approved AWS CodeBuild project and runner label, jobs run there: one fresh disposable runner per job, shut down on every outcome, no always-on worker, no shared serial queue.
- Use the smallest compute size that passes reliably. Upsize only with measured evidence (memory or time) recorded in the PR.
- If a repo has no verified CodeBuild runner, do not invent a label, reuse another repo's credentials, or move work to GitHub-hosted compute. Keep the existing setup and report the gap.

## 4. Every CI change states its cost
- Any PR that changes `.github/workflows/**`, CodeBuild config or CI scripts says in its description: what runs, when, on what compute, the expected wall-clock time per PR, and the estimated change in monthly cost (minutes x rate). No estimate = not ready to merge.
- Do not remove or rename required checks or weaken branch protection to save time or money; skip work inside the check instead (an affected-only job still reports success).
- Do not delete tests to make CI faster. Moving a suite to affected-only or to the `main` schedule is allowed; deleting it needs the user's yes.

## 5. Watch the bill
- If CI spend for a repo is unknown, measure before optimizing (CodeBuild minutes by job, trigger and outcome).
- Report any CI change that would plausibly raise monthly cost by more than USD 20 to the user before merging.
<!-- ci-tenets:end -->
