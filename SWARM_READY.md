# Swarm-ready handoff

Repository: `Kitkitkittt/skill-audit`. Contract: `swarm-ready/v1`. Source inspection: 2026-11-23.
Default branch: `master`. Inspected base: [1eeb53169747](https://github.com/Kitkitkittt/skill-audit/commit/1eeb53169747f9f352d39bdf23a58b7d5e8982c3).

**Status: documented; runtime qualification is unverified.** This file defines an agent workflow. It does not install a shell command, enroll the repository in a scheduler, certify test success, or activate VMs. Follow the current user task and existing repository instructions; retain prior authorization within its actual scope.

## Invoke

Give the working agent this prompt:

```text
swarm ready: <one measurable repository objective>
Read SWARM_READY.md and the applicable AGENTS.md. Continue the current owned
work or ready issue, establish the baseline and acceptance check, then prepare
a bounded worker handoff. Use existing authorized tools and capacity. Report
what is documented, implemented, tested, and observed separately.
```

If a `swarm-ready` skill is installed, load it. Otherwise execute the documented workflow directly. Treat the phrase as an agent instruction unless the installed CLI explicitly advertises it. Inspect help/version before using optional command adapters.

## Repository starting point

Start with [AGENTS.md](AGENTS.md), the [README's checkout commands](README.md#how-it-works), and the [canonical skill](skills/skill-audit/SKILL.md). Use [DESIGN.md](DESIGN.md) for rationale, not current command paths.

Continue an existing approved issue or a clearly scoped user objective after inspecting the source map below. If none is selected, return the smallest useful improvement and its verifier as the handoff; do not begin a portfolio-wide rewrite.

Start with one writer. Add workers only for disjoint changes or independent experiments whose results can be checked separately. Keep shared interfaces and final integration with one owner.

The base above is an inspection snapshot, not a permanent working branch. Refresh the actual target branch, current issues, incumbent worker and applicable nested instructions before editing. Preserve unrelated changes and upstream/fork boundaries.

## Upstream-first changes

Before changing audit behavior, trace the [canonical contract](skills/skill-audit/SKILL.md), [static checker](skills/skill-audit/scripts/audit.py), and [trigger fixtures](skills/skill-audit/evals/evals.json). Reproduce nontrivial failures, then inspect the supported upstream harness behavior at the relevant version. Prefer a supported fix or existing capability over a new adapter. Record the upstream source and revision, license and notices, and the local changes for reused code.

Preserve the frozen contract and its safeguards. Use synthetic inputs for fixtures and public concepts for external searches. Keep private skill source, reports, journals, and credentials out of both. Model-backed ablation is a separate, budgeted check, not evidence supplied by a documentation or static check.

## Execution logic

1. **Recover context.** Read the current issue, work order and last evidence-backed handoff. Keep useful work and the active worker. Record source commit, unresolved criteria and the next action; avoid repeating completed investigation.
2. **Define success.** State one outcome, baseline, target, changed paths, verification command and expected result. Keep acceptance criteria and reference data fixed unless the user changes the requirement.
3. **Bound the attempt.** Reuse the existing owner/task/attempt identities, action scope, resource limits, time/cost budget and retry allowance. Do not demand a new user-written permission receipt for already authorized work. If a real capability or grant is missing, name the exact blocked action and continue independent work.
4. **Partition only useful work.** Use one writer per branch/worktree and non-overlapping change scope. Reuse the existing task ledger and dependency graph. Reserve verification capacity before adding workers; avoid recursive worker growth and duplicate coordinators.
5. **Implement and measure.** Make the smallest coherent change. Use differential checks when a trusted reference exists, and deterministic failure simulation when it materially improves reproduction. Record the seed/configuration and counterexamples. Do not weaken tests, rewrite baselines or hide pre-existing failures to claim success.
6. **Verify and integrate.** Verify the exact returned commit independently in a clean environment. Recheck the final integrated revision when changes interact. Follow existing review, merge and deployment rules; a green worker report alone cannot override them. Use the narrowest checks that resolve a concrete risk.
7. **Checkpoint and finish.** Save candidate SHA, evidence, measured outcome, remaining blockers and a precise next action before context/lease expiry. Reconcile lost or duplicate completions before retrying. Release only the run's owned resources after preserving evidence. Stop when the requested outcome is met or a concrete blocker prevents the next required action.

## Verification starting point

For a checkout documentation change, resolve the local links, check that each documented Python entry point exists under `skills/skill-audit/scripts/`, and run `git diff --check`. The README commands start at the repository root; paths in the canonical skill are relative to the skill directory.

These source checks do not load a harness or qualify the skill. Inventory inspects the installed harness, usage mining reads local journal data, and ablation makes model calls. Leave those operations off for documentation verification. Behavioral work needs a separately scoped harness/fixture and eval budget; keep real reports and journals out of the PR.

## Required handoff result

Return a concise record with `repository`, `objective`, `issue_or_work_order`, `base_sha`, `candidate_sha`, `owner`, `task_id`, `attempt_id`, `worker/session`, `branch/worktree`, `changed_paths`, `environment`, `resource/budget limits`, `acceptance`, `commands_and_results`, `evidence_refs`, `known_failures`, `blocker_owner`, `next_action`, and `cleanup_status`. Use null/unknown when a field is unavailable; never manufacture evidence or authority.

Keep documentation readiness, command availability, source tests, live environment qualification and accepted outcome as separate states. Count verified outcomes, regressions, elapsed time, cost and human interventions. Commits, lines, tokens and worker count describe activity only.
