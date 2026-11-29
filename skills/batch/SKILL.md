---
name: batch
description: Run several tickets as one batch train, with parallel subagents, one integration branch, one PR and one CI run. Use when the work is more than one ticket, issue or finding in the same repo, or when the user asks for parallel agents on a set of tasks.
---

# Batch train

The ticket is the unit of work and of commits. The batch is the unit of CI and of merging. Each extra PR in flight costs another CI run, and each merge can send every other open PR back through CI, so one PR per batch is the default.

You are the **orchestrator**: you own planning, integration, the PR and CI. Subagents own implementation only. Keep one batch PR open per repo at a time.

## Steps

1. **Size the batch.** Take 3 to 5 tickets. Prefer a size where development time roughly matches one CI run, so the next batch's development hides this batch's CI. Done when the ticket list is fixed and each ticket has a one-line definition of done.

2. **Map footprints.** For each ticket, read enough of the code to list the files and modules it will touch. Tickets with disjoint footprints run in parallel; overlapping tickets go to one subagent in sequence, or are chained. Pull shared prerequisites (interfaces, schema, fixtures, config) out as their own ticket. Done when every ticket has a footprint and every overlap has a decision. If two tickets are technically inseparable, ask the user before combining them.

3. **Lay the base.** Create the batch branch from an explicit base ref (the default branch, or the previous batch's branch when stacking; see step 9). Implement and commit the shared prerequisites yourself, serially. Done when the prerequisite commits are on the batch branch and their focused tests pass.

4. **Fan out.** Dispatch one subagent per parallel lane with a fresh context and its own worktree (`isolation: "worktree"`), branched from the batch branch tip. Send all lanes in one message. Each brief contains:
   - the ticket and its definition of done;
   - the footprint it may touch, and an instruction to report any edit outside it;
   - the base ref, and the focused test command;
   - one commit per ticket with a conventional message; no push, no PR, no merge.

   Each subagent returns: commit SHA(s), branch name, a three-line summary, the focused test output, and any out-of-footprint edits. Done when every lane has returned that report.

5. **Integrate.** Check each report against its diff, not its summary. Bring each lane into the batch branch keeping one commit per ticket (cherry-pick or fast-forward merge). Resolve conflicts here, in this one place. Done when every ticket commit is on the batch branch.

6. **Run the fast gate once.** On the integrated tree, run formatting, lint, type checking and the tests affected by any ticket in the batch. This is the only pre-push run; there is none per ticket. Done when the fast gate is green on the exact tree you will push.

7. **Open one PR.** Push the batch branch and open one PR. The body lists each ticket with its commit, so reviewers can read commit by commit, and closes each issue it resolves. Done when the PR exists and CI has started.

8. **Triage CI.** On a failure, attribute it to a ticket commit. Fix with a new commit on the batch branch, or hand the fix back to that ticket's subagent if it needs the ticket's context. When one ticket's fix is not quick, `git revert` its commit on the branch, move the ticket to the next batch, and ship the rest. When CI fails on something the fast gate could have caught (format, lint, types, stale codegen, lockfile), add that check to the repo's fast gate in the same PR so it never costs a CI round trip again. Done when CI is green on the pushed head.

9. **Pipeline the next batch.** While this batch is in CI or review, start steps 1 to 5 of the next batch, using this batch's branch as its base. Do not open its PR until this batch merges. After the merge, rebase the next batch onto the default branch (with `git rebase --onto origin/<default> <this batch's tip>` if this batch was squash-merged), then continue at step 6.

10. **Close out.** Merge when the user has authorised it; otherwise hand off with the PR link. Add one line to the PR body: `Batch stats: <n> CI runs, failures by class <...>, <wall-clock>`. Then run post-merge cleanup as CLAUDE.md defines it, including every lane worktree and branch. Done when the stats line is on the PR and cleanup is reported.

## Reference

- **When to split the PR:** one ticket is risky, needs a different reviewer, or must ship or roll back on its own. Give it its own PR; everything else stays in the batch.
- **Separate sessions instead of subagents:** only for workstreams that share no files and no CI pipeline, such as another repo. Within one repo, subagents under one orchestrator keep integration in one place.
- **Repo settings:** a GitHub merge queue removes CI re-runs caused by merges; use it where available. In a solo repo, "require branches to be up to date" buys little while only one batch PR is open, and turning it off trades a small semantic-conflict risk for no re-run cascade. These are the user's settings: suggest, do not change.
