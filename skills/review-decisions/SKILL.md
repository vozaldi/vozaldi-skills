---
name: review-decisions
description: Have a fresh, read-only subagent review the decisions from a planning or grilling session before the user approves them. The reviewer checks claims against the repo, goal coverage, behaviour regressions, scope and consistency. Use whenever the user wants decisions, a plan, or a grilling outcome verified, stress-tested, "reviewed with fresh eyes", "checked by an unbiased agent", or approved before /to-spec or /to-tickets. Suggest it yourself at the end of a grilling session when the plan changes a shared contract, promises to keep existing behaviour, rests on counts or inventories, or will be reused by other projects. Pass "split" to use two reviewers for large plans.
---

# Review decisions

A planner ends a planning session with blind spots. It knows only its own searches, its own framing and its own reasons for each choice. A reviewer that sees only the user's words, the decisions and the repo catches what the planner misses: wrong counts, uncovered call sites, unannounced behaviour changes. This skill writes the reviewer's input, runs the reviewer and gives the verdict to the user. **Do not start implementing.** The user decides afterwards.

## When it's worth it

The review costs about 100k tokens and a few minutes per reviewer. It pays off when the plan:

- changes a shared contract that many call sites depend on, such as a shared component, API shape, schema or library swap;
- promises to keep existing behaviour, for example "make sure it works with its current props";
- rests on counts or inventories that become the work list;
- is hard to reverse, or other projects will copy it.

For a small plan that touches one module, tell the user and suggest skipping the review. Tests or a prototype will check it faster. Run it anyway if the user asks.

## Mode

- **Single** is the default. One reviewer runs all five tests. This mode best catches findings that need two tests together, such as a behaviour change that matters only because the user said "keep current props".
- **Split** runs two reviewers in parallel. Reviewer A runs Claims and Behaviour. Reviewer B runs Goals, Scope and Consistency. Use it when the user passes `split`. Suggest it, without imposing it, when the plan has more than about 20 decisions, touches more than about 50 call sites, or spans two or more independent areas, such as dependencies and call sites, schema and API, or docs and process. Merge the two reviewers' findings into one list before showing the user. Remove duplicates and keep the higher severity.

## Step 1: Widen your own counts

Before writing anything, re-run every count and inventory the decisions rest on. Use the broadest method you can. Cover every reference form: aliases, relative paths, string keys, unused or type-only references, docs and config. Cover every location: all repos, folders and file types in play. Fix any count that changes. The reviewer should catch what you can't see, not slips you could have caught in seconds.

## Step 2: Write the dossier

Write `review-dossier.md` to the scratchpad, or to a temp dir if there is no scratchpad. The dossier has four sections and one optional section.

**Goals.** Quote every message the user wrote about the work in this planning session, verbatim and in order. Don't summarize. The reviewer must judge against the user's actual words, because a phrase like "make sure it works with its current props" turns a design choice into a defect. Leave out the review request itself. Some messages only answer your questions, for example "Q1-Q6: as recommended". Quote each question such a message answers, verbatim, right before it. Otherwise the reviewer can't tell what the user approved.

**Decisions.** List every settled decision, numbered and stated in the form "X will do Y". Tag each decision with the Goals message where the user approved it, for example "approved in message 2". Include the final plan. Leave out reasoning, recommendations and rejected options, so the reviewer reaches its own view. Leave out records of work already done, such as files written during the session. They aren't decisions.

**Claims.** List every factual statement the decisions rely on about files, code, numbers, tools and past runs. Put one claim per line, with the path where the reviewer can check it. For every count, give the exact command or search that produced it, so the reviewer can check the method as well as the number. A narrow search is the most common cause of a wrong count. State claims neutrally and mark none as verified.

**Sources.** List the files the decisions change or cite, plus the repo's process or agent docs, such as `AGENTS.md`, `docs/agents/` or `CONTRIBUTING`. Say that the reviewer may read anything else in the repo.

**Precedent.** This section is optional. Include it only when the plan copies or repeats an earlier run, such as a prior commit, PR, sibling project or earlier spec. Say where the run lives. Give the identifiers of the run *and* of any fixes made after it, such as commit hashes, PR links and paths.

## Step 3: Spawn the reviewer(s)

Spawn each reviewer as a fresh, read-only subagent on the `high` tier: resolve its model and effort with the `model-tiers` skill, and pass both when spawning. If that skill is not installed, use the strongest model available. Use a read-only agent type such as `Plan` if one is available. Otherwise, state in the prompt that the reviewer edits, writes and commits nothing. Pass **only** the dossier path and the prompt below. Passing anything from the conversation would break the reviewer's independence.

Use this prompt in single mode. In split mode, give each reviewer only the tests it owns, renumbered, and keep the rest of the prompt unchanged.

> You review a set of decisions before a user approves them. Read the dossier at <path>. The Goals section is the user's own words. Each decision names the message where the user approved it. You are read-only. Do not edit, write or commit anything. Check every decision against these five tests:
> 1. **Claims.** Every claim in the dossier and every factual statement inside a decision holds against the repo. Open the source. Do not trust the dossier. For counts, check the method as well as the number. Would a broader search find more?
> 2. **Goals.** Each decision serves a goal in the user's words. Every goal has a decision that covers it.
> 3. **Behaviour.** For every prop, API or behaviour the decisions change, find the existing call sites or flows whose current behaviour would change and that no decision addresses.
> 4. **Scope.** The decisions add nothing beyond what the goals need. They add no rule, step, file or role that a simpler change, or something that already exists, would cover. Do not reopen a decision the user explicitly approved unless it conflicts with another decision or with the repo.
> 5. **Consistency.** The decisions agree with each other and with the repo's existing docs, conventions, terminology, language rules and process docs. Read the files under Sources that describe how work is done here.
>
> For scope and consistency, report only a concrete defect, not a preference.
>
> Under tests 1 and 3, run each probe below that applies to this plan. Skip the rest without mentioning them.
> - **Outside dependencies.** If the plan adopts or upgrades something outside the repo, such as a library, API, service, schema, tool or environment, check what the new version requires. Also check whether anything it needs is provided today only by accident, through something else.
> - **Removals and renames.** If the plan removes or renames anything, such as a file, endpoint, column, setting, term or doc section, find every reference to it, including indirect forms. Also find anything left orphaned because only the removed thing used it.
> - **Precedent.** If the dossier has a Precedent section, compare the plan against that run and every fix made after it. Report what the run needed that the plan lacks.
> - **Each step stands.** If the plan has ordered steps, check that the system, its docs and its conventions are still correct after each step on its own.
> - **New names collide.** If the plan introduces or adopts names, such as a route, key, token, term or label, check that none already exists with another meaning.
>
> Rate each finding with one of these severities:
> - **blocks**: the work cannot finish, or the result breaks.
> - **wrong result**: the work finishes but behaves or reads differently than intended.
> - **inconsistency**: the finding conflicts with another decision, doc or convention.
> - **count/wording**: a number or phrase is off, with no effect on behaviour.
>
> Report:
> - Findings, most severe first. Give each finding its decision number, test, probe if any, severity, what is wrong, file:line evidence, and a fix written as replacement decision text.
> - Needs running to know: anything you could not settle read-only, such as a build, a migration or a rendered page. For each, say what to run and what to look for.
> - Claims: one line "confirmed: <ids>". Add a line for a confirmed claim only when you found something about it the planner should know.
> - Claims you could not check, and why.
> - Decisions with no finding, as a list of numbers.

Run each reviewer in the background and wait for its result. Never predict or paraphrase the result before it arrives.

## Step 4: Report to the user

1. **The report as it came back.** Tidy it for reading with headings, lists and tables, but don't revise it. Keep the same findings, order, severities and claims. In split mode, show the merged list and say which reviewer each finding came from. Name the model it ran on, with any tier fallback.
2. **Your view, separately.** Say which findings you agree with and which you dispute, with evidence for each. Before agreeing with a **blocks** or **wrong result** finding, spot-check it in the repo yourself. Dispute a finding that reopens something the user explicitly approved, or that states a preference rather than a defect, and say why.
3. Stop there. The user decides which findings to fold in. Only then update the decisions, ADRs or glossary.
