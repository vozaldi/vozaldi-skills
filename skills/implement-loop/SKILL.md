---
name: implement-loop
description: Runs one ticket or a range of tickets through one fresh subagent per role (code, review, fix, verify), each on the model its tier resolves to. Use only in a project whose agent doc names an implement-loop adapter, when implementing tickets there through `/implement`, `/implement-spec` or a direct request.
---

# Implement loop

How to implement one ticket or a range of tickets with one fresh subagent per role, so that each agent's context holds only its own job. You are the **orchestrator**: you dispatch roles and read their short reports. You never write code, run builds, or carry details from one ticket to the next.

This skill is generic. Everything specific to the project lives in **the adapter the project's agent doc names**: paths, Status labels, repo layout, commit messages, marker strings, gates. When the agent doc names no adapter, stop here: this loop does not apply, and the skill or request that led you here runs as it would without it.

Placeholders below: `<kit>` is this skill's own folder and `<adapter>` the adapter's file, both as absolute paths; `<feature dir>` is the feature's folder, as the adapter describes it; `<NN>` is a ticket number.

## Entry points

The loop runs the same whether a skill invoked it (such as `/implement` or `/implement-spec`) or the human asked for it directly. An invoking skill sets only the goal: which tickets, and what "done" means. This loop decides how: roles, git, testing, verify and tracker state. Where the skill says otherwise on those, this loop wins.

Infer the scope from the input, never from a skill's name:

- **single**: one ticket reference;
- **range**: a feature directory, a spec, or a range of ticket numbers. All tickets of the feature are in scope unless the human names a subset.

The mode is **sequential** unless the run prompt, or else the adapter, sets **parallel** for a range. Parallel mode changes the steps below as [parallel.md](parallel.md) says; read that file before the first ticket when the mode is parallel.

## Before the first ticket

Read the adapter, then:

1. **Write `<feature dir>/run-context.md`**, the facts every agent of this run reads. It is local run state: write it fresh at the start of every run, including a resumed one, and never commit it.
   - **Paths**: `<kit>`, `<adapter>` and `<feature dir>`.
   - **Scope**: `single` or `range`, with the ticket numbers.
   - **Mode**: `sequential` or `parallel`; for `parallel`, also what [parallel.md](parallel.md) lists.
   - **Worktree**: when the human asks for an isolated run, set it up per [worktree.md](worktree.md) and record what that file lists; otherwise `none`.
   - **Verify**: `deferred` (see [Deferred verify](#deferred-verify)), or `per-ticket` when the human's prompt asks for it and the mode is sequential.
   - **Models**: the resolved table. Resolve it with the `model-tiers` skill: a row per tier with its model and effort, a row per role with its tier, and every fallback. When that skill is not installed, every role runs on the session model; say so here.
   - **Device**: the default the adapter names, or what the human names.
   - **Shared build**: `none` until the deferred build records one; on a resumed run, keep the previous entry while its artifact still exists.
2. **Gate.** When the adapter names a gate (such as the right branch and a clean tree), run it for each repo the tickets in scope touch.
3. **Preflight.** When the adapter names a per-plan baseline file and that file has no entry for a touched repo, dispatch one `preflight` agent for those repos and log it with Ticket `run`.

## Steps

Work the tickets in scope one at a time, in graph order: the next ticket is the lowest-numbered one whose `Blocked by` tickets are all finished or skipped. For each ticket:

1. **Check Status and blockers.**
   - A ticket on the human Status (`rules.md`, Status) is skipped until the human settles what its `Reason:` line names ([Proposals](#proposals)).
   - A ticket on the end-of-run or done Status with no role marker is finished. A ticket on any Status other than ready, end-of-run, done or human is skipped and reported.
   - If a ticket in its `Blocked by` line has neither the end-of-run nor the done Status, record the ticket as skipped and move on. With `Verify: deferred`, a blocker that waits for the deferred phase counts as done.
   - Before a ticket's first role in this run, run the adapter's gate again when the adapter asks for it per ticket.
2. **Find the next role** from the last role marker (`rules.md`, Markers):
   - no marker: `code`;
   - `code`: `review`;
   - `review`: `fix`; with `To apply: 0`, the role that follows `fix`;
   - `human, decision`: `fix` with the decision prompt, or `code` when the ticket has no `code` marker;
   - `fix`: `verify`, or `review` when the ticket has no `review` marker yet; with `Verify: deferred`, until step 3 of [Deferred verify](#deferred-verify), a ticket whose next role is `verify` waits; move on;
   - `merge`: see `parallel.md`;
   - `verify` with `Outcome: passed`, `Outcome: passed-static` or `Outcome: blocked`: the ticket is finished; move on. On a resumed run, `blocked` leads to `verify` again once the human says the blocker is cleared;
   - `verify` with `Outcome: code-failure`: `fix` with the failed-verify prompt, unless 3 `verify` markers follow the last `review` marker; then the ticket is finished as blocked.

   Skip `librarian` markers and `human, decision` comments that answer only `rule` proposals: the marker before them decides.
3. **Dispatch the role** as a fresh subagent and wait for it (`run_in_background: false` where the harness offers it, its completion notice otherwise). Use the prompt from [Role prompts](#role-prompts) with its placeholders filled in, and pass the `model` and `effort` that Models in `run-context.md` gives for the role's tier. The tier of `code` and `fix` comes from the ticket's `Tier:` line, raised as the `model-tiers` skill says; the last planned tier in `runs.md` shows where a resumed ticket stands. When the harness refuses the model or the effort, dispatch again without it.
4. **Log the run.** Append a row to `<feature dir>/runs.md` for the agent, and one row for each build or check agent that verify's report lists, never added into verify's own figures:

   ```
   | Ticket | Role | Planned tier | Model | Effort | Tokens | Tool calls | Duration | Notes |
   ```

   Model and effort are the ones the agent really ran on: from the Agent result when it states them; otherwise the model the agent's report names and the effort you passed. Write a fallback in the Model column as `<model> (wanted: <tier>, <reason>)`. The other figures come from the completion notice; Notes holds commits and anything unusual.
5. **Read the report** and go back to step 2 for the same ticket. On `under-tiered: <reason>` the agent left no commit and no marker: dispatch `code` again one tier up.

Pass each agent only the ticket number and paths. Facts reach agents through the tracker, `run-context.md` and the docs, never through you.

When the tickets are through, ask the human in one round about every pending proposal, and settle each answered one as [Proposals](#proposals) says. Run its ticket and the dependents it had stopped through the Steps before going on. A proposal the human leaves open stays pending, for the end report.

Then go on to [Final review](#final-review) with `Scope: range`, then to [Deferred verify](#deferred-verify) with `Verify: deferred`, then to [End of run](#end-of-run).

## Proposals

A role that meets a decision too big for an ordinary `Decisions for the human` entry writes a proposal and stops its ticket (`rules.md`, Proposals). When a report names one:

1. Tell the human in one line: the ticket, the reason and the proposal's path. The run goes on.
2. Skip the ticket and every ticket that depends on it; carry on with the independent ones.
3. When the human settles it, in this run or a later one, set the proposal's `Status:` to `accepted` or `declined`, write the answer on the ticket as a `human, decision` comment in the human's words, remove the `Reason:` line, and set the ticket back to the ready Status. The Steps then find its next role, and its dependents are no longer skipped.

Tickets that a settled proposal changes, or a spec that needs amending, are the human's to edit; ask before going on with a ticket the answer leaves out of date.

## Final review

Per-ticket reviews miss problems that span tickets. With `Scope: range` and more than one ticket through `review`, for each repo the range's `code` comments touched:

1. **Base.** The run base for the repo is the earliest `Base` that the range's `code` comments record for it.
2. **Review.** Dispatch one final review agent with the final review prompt. It writes `<feature dir>/reviews/final-<repo>.md`. Skip this step when that file exists and is newer than every `code` and `fix` commit of the range in that repo.
3. **Fix.** When the file has must-fix or optional findings and no `Applied` line, dispatch one final fix agent for it with the final fix prompt.

A final fix writes a `fix` marker on every ticket whose code it changed, so those tickets go back to `verify` under the Steps: at once with `Verify: per-ticket`, in the deferred phase otherwise.

## Deferred verify

Deferred mode builds once for the whole range. It starts after every ticket in scope has been through the Steps and the Final review, so every ticket is finished, skipped or waiting:

1. **Decision gate.** Collect every open `Decisions for the human` in the range (open until a later `human, decision` marker answers it), every open `rule` proposal (`rules.md`, Doc proposals), every proposal raised since the last round, and anything the recipes need from the human, such as signing in to the running app. Ask the human in one round. Write each answer on its ticket as a `human, decision` comment in the human's words, settle proposals as [Proposals](#proposals) says, then run those tickets, and any dependents they had stopped, through the Steps until they wait again. When a stopped ticket went on this way, repeat the Final review for the repos it touched.
2. **Build.** When a ticket in scope touches an app whose recipe has a build section, dispatch one build agent per attempt with the prompt in `verify.md`, at most 3 attempts, from the app HEAD. Record the artifact path, app SHA, fingerprint, fake-secret paths and any build copy under Shared build in `run-context.md`.
3. **Verify** each waiting ticket in graph order on the shared build. A verify that reports "rebuild needed" leaves no marker, so its ticket still waits.
4. **Fix** each ticket whose verify ended `code-failure` and that is not on the human Status, in graph order: one `fix` with the failed-verify prompt, unless the 3-verify cap of Steps step 2 finishes it as blocked.
5. **Rebuild.** When step 4 ran a fix, go back to step 3 for those tickets: verify reuses the shared build while its fingerprint matches (`verify.md`, Build). When a verify reported "rebuild needed", go back to step 2 for those tickets only, at most 3 builds per run. Tickets still waiting after that go into the end report.

Then go on to [End of run](#end-of-run).

## End of run

When the run ends, finished or stopped:

1. **Final questions.** Ask the human, in one round, every open `rule` proposal in scope that no `human, decision` comment answers yet, and write each answer on its ticket as a `human, decision` comment in the human's words. With none open, skip this step.
2. **Librarian.** When an open proposal is a `fact` or an approved `rule`, dispatch one librarian agent with the librarian prompt. Log it in `runs.md` with Ticket `run`.
3. **Release** the shared build: delete the artifact and build copy that Shared build lists, then set it to `none`.
4. **Log yourself.** Append one `runs.md` row with Ticket `run`, Role `orchestrator`, the number of tickets in scope, and the run's start and end times.
5. **Commit** `runs.md` and any tracker file of this run that no role committed, in the root, with the message the adapter names.
6. **Report** to the human:
   - the agents of this run from `runs.md`, with one line on what stands out (the heaviest role, repeated rounds, retries) and every model or effort fallback;
   - per ticket its Status, its verify `Outcome`, every item of its `Unverified:` list with the steps left, other unticked items, and decisions for the human;
   - every pending proposal with its path, and the tickets skipped because of it;
   - per doc proposal its ticket, target and result, from the librarian's report, including the proposals left to the human; group the proposals aimed at this skill, which the human uses to revise the loop;
   - the branch each repo's commits are on.

## Subagent habits

- **Bound every job.** A job shaped "check every X" with an unknown count of X fills an agent's context. Count first, then split into agents of known size.
- **Match the model to the job.** Pattern matching against a diff needs less than implementation or spec review; Models in `run-context.md` names the model per role.

## Role prompts

Every role prompt starts with this preamble:

> You are the **<role>** agent for ticket `<NN>` in the repository root (your current directory). Ticket: `<feature dir>/issues/<NN>-*.md`. Read `<kit>/rules.md`, the adapter `<adapter>`, `<feature dir>/run-context.md`, the root agent doc, the agent doc of each app the ticket touches (both named in the adapter), the spec and ADRs the ticket names, and the ticket with its Comments. Do only your role's job, then report.

In parallel mode, add the lines `parallel.md` gives. Then add the role's line:

- **code**: "Implement the ticket. Record `Base` and the static-check baseline in your comment. If the ticket is clearly harder than its tier `<tier>` and you are not on `high`, commit nothing, write no marker, undo your edits and report `under-tiered: <reason>`."
- **review**: "Review the changes `<base>..HEAD` in each repo the `code` comment names. Write every finding to the review file with file:line, severity (must-fix / optional / decision-for-human) and a concrete fix; verify library claims against the installed dependency sources. State `To apply: <n>` in your comment. Change no code."
- **fix**: "Apply `<feature dir>/reviews/<NN>.md`." After a failed verify instead: "Fix the `code` failures recorded in `<feature dir>/verify/<NN>.md`." After a `human, decision` marker instead: "Apply the latest `human, decision` comment, and the review file `<feature dir>/reviews/<NN>.md` too when no `fix` marker follows the last `review` marker."
- **verify**: "Read `<kit>/verify.md`, then plan, build and check the ticket's live items."

The preflight works before any ticket, so its prompt replaces the preamble:

> You are the **preflight** agent for `<repos>` in the repository root (your current directory). Read `<kit>/rules.md`, the adapter `<adapter>`, `<feature dir>/run-context.md`, the root agent doc, and the agent doc of each of those repos (named in the adapter). For each repo, run its static check and its tests, check whether its running app can be reached, and write its entry in the baseline file the adapter names, in at most 10 lines: the commit, the exact commands, failing tests by name, existing static-check findings by count, whether the app is reachable, and gotchas. Change no code. Commit the baseline file in the root as the adapter describes, then report.

The final review works on one repo across the range, so its prompt replaces the preamble:

> You are the **final review** agent for `<repo>` over tickets `<range>` of `<feature dir>` in the repository root (your current directory). Read `<kit>/rules.md`, the adapter `<adapter>`, `<feature dir>/run-context.md`, the root agent doc, the agent doc of `<repo>`, the spec, and the per-ticket review files `<feature dir>/reviews/<NN>.md` of the range. Review `<run base>..HEAD` in `<repo>` for problems that span tickets only: duplicated helpers, inconsistent names or patterns, code one ticket left dead for another, drift from a contract note. Skip what a per-ticket review already found. Write the findings to `<feature dir>/reviews/final-<repo>.md` in the review file format. Change no code, then report.

The **final fix** prompt is the same with **final fix** as the role and this ending in place of everything after the reading list: "Apply `<feature dir>/reviews/final-<repo>.md`, then add an `Applied` line to that file with the date and commits, and write a `fix` marker pointing to it on each ticket whose code you changed. Then report."

The librarian works on the whole range, so its prompt replaces the preamble:

> You are the **librarian** agent for tickets `<range>` of `<feature dir>/issues/` in the repository root (your current directory). Read `<kit>/rules.md`, `<kit>/librarian.md`, the adapter `<adapter>`, `<feature dir>/run-context.md`, the root agent doc, and the agent doc of each app an open proposal targets (named in the adapter). Then handle the open doc proposals of those tickets, and report.
