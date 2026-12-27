# Parallel mode

How the [implement loop](SKILL.md) works several independent tickets of a range at once: each ticket in its own worktree and branch, merged into one integration branch per repo. Read by the orchestrator when `run-context.md` says `Mode: parallel`, and by every agent whose prompt names this file. Where it differs from `SKILL.md` or `rules.md` on commits, locations and order, this file wins.

**Main checkout** means the folder of the repo that the human normally works in. **Unmerged** and **merged** describe a ticket: it is merged once it has a `merge` marker with `Outcome: merged`.

An isolated run ([worktree.md](worktree.md)) is something else: a whole sequential run in one worktree. The two are not combined.

## Where things happen

| Phase | Roles | Works in | Commits |
|---|---|---|---|
| Unmerged | `code`, `review`, `fix` | the ticket's worktree | app code only, on the ticket's branch |
| Merging | `merge` | the ticket's worktree, then the main checkout | the merge, then the root commit below |
| Merged | `final review`, `final fix`, `fix`, `verify`, `librarian` | the integration branch in the main checkout | as `rules.md` describes, without the app pointer bump |

- **Tracker files** (ticket comments, review files, proposals) are always written in the main checkout, at the absolute `<feature dir>` path, even by an agent working in a worktree. While the ticket is unmerged, its agents leave them uncommitted.
- **Root commits.** The `merge` agent commits its ticket's tracker files, plus those of any ticket that has stopped unmerged (on a proposal, or blocked). At the end of the run the orchestrator commits what is left.
- **App pointers.** In a root with app repos, no root commit of a parallel run moves an app pointer. The human bumps it after merging the integration branch.
- The running app serves the main checkout, so runtime evidence exists only after the merge. An unmerged ticket's agents leave runtime criteria to verify.

## Set up

After the gate and the preflight, which run on the branches the human left checked out:

1. **Integration branch.** In the main checkout of each touched repo, create the integration branch the adapter names from the current HEAD, and check it out. When it already exists, it belongs to an interrupted run: see [Resume](#resume).
2. **Record** in `run-context.md` under Mode: `Verify: deferred`, the main checkout path, and per repo the integration branch, its start SHA and the branch it was cut from. Add each ticket's worktree path and branch when the ticket starts.

## Steps

These replace the "one at a time" order of the Steps in `SKILL.md`; how to find, dispatch and log a role stays the same, with the next-role rules below.

1. **Start** every ticket whose `Blocked by` tickets are all merged, or were on the end-of-run or done Status before this run. For each repo it touches, create its worktree and branch from the integration branch tip, prepare the worktree as the adapter says for that app, and dispatch `code`.
2. **Run tickets side by side, roles in turn.** Dispatch in the background. A ticket has at most one agent at a time; different tickets overlap freely. Give each agent the tier of its own ticket.
3. **When an agent finishes**, log it, find the ticket's next role and dispatch it.
4. **Merge one ticket at a time** across the whole run: queue a ticket whose next role is `merge` while another `merge` agent is running. After each `Outcome: merged`, go back to step 1 for the tickets it unblocked.
5. **Done** when every ticket in scope is merged, finished as blocked, or skipped. Go on to [After the merges](#after-the-merges).

### Next role

| Ticket | Last marker | Next |
|---|---|---|
| unmerged | `review` with `To apply: 0` | `merge` |
| unmerged | `fix` | `merge`, or `review` when the ticket has no `review` marker yet |
| unmerged | `merge` with `Outcome: failed` | one `fix` with the failed-merge prompt; on the 3rd failed merge the ticket is finished as blocked and its dependents are skipped |
| merged | `merge` with `Outcome: merged` | waits for `verify` |
| merged | `fix` | waits for `verify` |

Every other marker leads where `SKILL.md` says. A failed merge does not raise the ticket's tier.

## Prompts

Add these lines after the preamble of `code`, `review`, `fix` and `merge` for an unmerged ticket:

> Read `<kit>/parallel.md` after `rules.md`; its commit and location rules win. Your worktree for `<repo>` is `<worktree>`, on branch `<ticket branch>`: read, change, run and commit app code only there. The main checkout is `<main checkout>`: write tracker files there and leave them uncommitted.

For roles that run after the merges, add instead:

> Read `<kit>/parallel.md` after `rules.md`; its commit and location rules win. Work in the main checkout `<main checkout>`, on the integration branch `<integration branch>`.

The role lines that only this mode has:

- **merge**: "Merge the ticket into the integration branch `<integration branch>` as `<kit>/parallel.md` (Merging) describes. Your ticket is the exception to leaving tracker files uncommitted: commit them after a successful merge."
- **fix** after a failed merge: "Fix the failure recorded in the ticket's latest `merge` comment, in the ticket's worktree. When it is a conflict, merge the integration branch into the ticket's branch there and resolve it."

## Merging

For the `merge` agent. The integration branch only ever receives work that passed its checks together with everything merged before it.

1. **Check the start.** The worktree has no uncommitted changes, and the main checkout is on the integration branch with no merge in progress; run `git merge --abort` on one that an interrupted agent left. When the ticket's branch is already contained in the integration branch, skip to step 5.
2. **Merge the integration branch tip into the ticket's branch**, in the worktree. Resolve mechanical conflicts, where both sides' intent is clear and compatible. For any other conflict, run `git merge --abort` and fail. Edit only the conflicting parts git marks: code that merges cleanly but no longer fits the other side, such as a test with an outdated expectation, is a failure for `fix`, even when the right change is obvious.
3. **Check** in the worktree: the app's static check and full test suite, with the commands the adapter gives for a worktree. Skip a suite the Real data rule (`rules.md`) forbids, and say so in the marker. Compare against the known-failure baseline. On a new failure, keep the merge commit in the ticket's branch for `fix` and fail.
4. **Merge the ticket's branch into the integration branch** in the main checkout, with `--no-ff` and the message the adapter names. This is the only step that changes the integration branch.
5. **Record.** Append the `merge` marker to the ticket: `Outcome: merged` with the merge commit per repo, or `Outcome: failed` with the reason and what `fix` must do. Every attempt leaves a marker.
6. **Root commit**, only after `Outcome: merged`: the ticket's tracker files, and those of any ticket stopped unmerged. After a failure they stay uncommitted for the next merge.
7. **Report**: the outcome, the conflicts you resolved and how, the check results, and the commits.

A ticket that touches several repos goes through steps 1 to 3 in every repo before step 4 in any of them.

## After the merges

On the integration branch in the main checkout, one agent at a time:

1. **Final review** as in `SKILL.md`, with the integration branch's start SHA as the run base.
2. **Deferred verify** as in `SKILL.md`. Every `fix` of a merged ticket from here on runs on the integration branch and leads to `verify`. An unmerged ticket whose proposal is settled now goes back through [Steps](#steps) above, `merge` included.
3. **End of run** as in `SKILL.md`. Before the report, clean up: remove the worktree of every merged ticket as the adapter says for that app, then delete its branch with `git branch -d`. Keep the worktree of a ticket that stopped unmerged, and list it.
4. **Report** also: per repo the integration branch, its start SHA and the branch it was cut from; that the integration branch is not pushed and is still checked out in the main checkout; and that merging it, and then bumping the app pointer, is the human's to do.

## Resume

An interrupted run resumes from the markers. `run-context.md` is written fresh, but carry over its integration branch and worktree entries. When they are gone, the start SHA is `git merge-base <integration branch> <the branch it was cut from>`, and `git worktree list` shows the worktrees.

- Check the integration branch out again when the human switched away; run the adapter's gate first.
- A ticket's next role follows from its last marker as above, and failed merges are counted from its markers. Reuse its worktree.
- A ticket without a `code` marker whose worktree holds changes was interrupted: dispatch `code` in the same worktree and let it continue from `git status` and `git log`.
- A ticket whose worktree is gone but whose branch exists gets a new worktree on that branch.
