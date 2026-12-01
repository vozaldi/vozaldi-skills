---
name: review-decisions
description: Have the decisions from a planning or grilling session reviewed by a fresh, read-only subagent before the human approves them — it checks claims against the repo, goal coverage, behaviour regressions, scope and consistency. Use whenever the user wants decisions, a plan, or a grilling outcome verified, stress-tested, "reviewed with fresh eyes", "checked by an unbiased agent", or approved before /to-spec or /to-tickets — and suggest it yourself at the end of a grilling session when the plan changes a shared contract, promises to keep existing behaviour, rests on counts or inventories, or will be reused by other projects. Pass "split" to use two reviewers for large plans.
---

# Review decisions

A planning session leaves the planner with blind spots: its own searches, its own framing, its own reasons for each choice. A reviewer that sees none of that — only the human's words, the decisions and the repo — catches what the planner can't: wrong counts, uncovered call sites, quietly changed behaviour. This skill builds that reviewer's input, runs it, and hands the verdict to the human. **Do not start implementing.** The human decides afterwards.

## When it's worth it

The review costs roughly 100k tokens and a few minutes per reviewer. It pays off when the plan:

- changes a shared contract many call sites depend on (shared component, API shape, schema, library swap);
- promises to keep existing behaviour ("make sure it works with its current props");
- rests on counts or inventories that become the work list;
- is hard to reverse, or other projects will copy it.

For a small, single-module plan, say so and suggest skipping — tests or a prototype will check it faster. Run it anyway if the user asks.

## Mode

- **Single** (default): one reviewer, all five tests. Findings that need two tests together (e.g. a behaviour change that only matters because the human said "keep current props") are caught best this way.
- **Split** (user passes `split`, or the plan has >~20 decisions, touches >~50 call sites, or spans two or more independent surfaces — e.g. dependencies and call sites, schema and API, docs and process — suggest it then, don't impose it): two reviewers in parallel. Reviewer A: Claims + Behaviour. Reviewer B: Goals + Scope + Consistency. Merge their findings into one list before showing the user, removing duplicates and keeping the higher severity.

## Step 1: Widen your own counts

Before writing anything, re-run every count and inventory the decisions rest on with the broadest method you can: every reference form (aliases, relative paths, string keys, unused or type-only references, docs, config), every location (all repos, folders and file types in play). Fix the count where it changes. The reviewer should catch what you can't see, not slips you could have caught in seconds.

## Step 2: Write the dossier

Write `review-dossier.md` to the scratchpad (or a temp dir if there is none). Four sections, plus one optional:

**Goals** — every message the human wrote in this planning session about the work, verbatim, in order. Not a summary: the reviewer must judge against the human's actual words, and phrases like "make sure it works with its current props" are what turn a design choice into a defect. Leave out the review request itself. Where a message only answers your questions ("Q1-Q6: as recommended"), quote each question it answers, verbatim, right before it — otherwise the reviewer can't tell what was approved.

**Decisions** — every settled decision, numbered, stated as a decision ("X will do Y"), each tagged with the Goals message where the human approved it (e.g. "approved in message 2"). Include the final plan. No reasoning, no recommendations, no rejected options: the reviewer should reach its own view. Leave out records of work already done (files written during the session) — they aren't decisions.

**Claims** — every factual statement the decisions rely on (files, code, numbers, tools, past runs), one per line, each with the path where it can be checked. Every count gives the exact command or search that produced it, so the reviewer can check the method, not just the number — a narrow search is the commonest source of a wrong count. State claims neutrally; mark none as verified.

**Sources** — the files the decisions change or cite, plus the repo's process or agent docs (e.g. `AGENTS.md`, `docs/agents/`, `CONTRIBUTING`). Note that the reviewer may read anything else in the repo.

**Precedent** (optional) — only when the plan copies or repeats an earlier run (a prior commit, PR, sibling project, earlier spec): where it lives, and the identifiers of the run *and* of any fixes made after it (commit hashes, PR links, paths).

## Step 3: Spawn the reviewer(s)

Fresh subagent(s), session model, read-only (use a read-only agent type such as `Plan` if available; otherwise state in the prompt that it edits, writes and commits nothing). Pass **only** the dossier path and the prompt below — nothing from the conversation, or the independence is lost.

Single-mode prompt (for split mode, keep only the tests that reviewer owns, renumbered, and keep everything else):

> You review a set of decisions before a human approves them. Read the dossier at <path>; the Goals section is the human's own words, and each decision names the message where the human approved it. You are read-only: edit, write and commit nothing. Check every decision against these five tests:
> 1. **Claims**: every claim in the dossier and every factual statement inside a decision holds against the repo. Open the source; do not trust the dossier. For counts, check the method as well as the number: would a broader search find more?
> 2. **Goals**: each decision serves a goal in the human's words, and no goal is left uncovered.
> 3. **Behaviour**: for every prop, API or behaviour the decisions change, find the existing call sites or flows whose current behaviour would change and that no decision addresses.
> 4. **Scope**: nothing is added beyond what the goals need: no rule, step, file or role that a simpler change, or something that already exists, covers. Do not reopen a decision the human explicitly approved unless it conflicts with another decision or with the repo.
> 5. **Consistency**: the decisions agree with each other and with the repo's existing docs, conventions, terminology, language rules and process docs (read the files under Sources that describe how work is done here).
>
> For scope and consistency, report only a concrete defect, not a preference.
>
> Under tests 1 and 3, run each probe below that applies to this plan; skip the rest silently:
> - **Outside dependencies** — the plan adopts or upgrades something outside the repo (library, API, service, schema, tool, environment): check what the new version requires, and whether anything it needs is today provided only by accident through something else.
> - **Removals and renames** — the plan removes or renames anything (file, endpoint, column, setting, term, doc section): find every reference, including indirect forms, and anything left orphaned because only the removed thing used it.
> - **Precedent** — the dossier has a Precedent section: compare the plan against that run and every fix made after it; report what the run needed that the plan lacks.
> - **Each step stands** — the plan has ordered steps: after each step on its own, the system, its docs and its conventions are still correct.
> - **New names collide** — the plan introduces or adopts names (route, key, token, term, label): check none already exists with another meaning.
>
> Rate each finding: **blocks** (the work cannot finish or the result breaks), **wrong result** (finishes but behaves or reads differently than intended), **inconsistency** (conflicts with another decision, doc or convention), **count/wording** (a number or phrase is off, no behaviour impact).
>
> Report:
> - Findings, most severe first, each with: decision number, test (and probe, if any), severity, what is wrong, file:line evidence, and the fix written as replacement decision text.
> - Needs running to know: anything you could not settle read-only (a build, a migration, a rendered page), each with what to run and what to look for.
> - Claims: one line "confirmed: <ids>", plus a line only for a confirmed claim where you found something the planner should know.
> - Claims you could not check, and why.
> - Decisions with no finding, as a list of numbers.

Run it in the background and wait for the result; never predict or paraphrase it before it arrives.

## Step 4: Report to the human

1. **The report as it came back** — tidied for reading (headings, lists, tables), but not revised: same findings, same order, same severities, same claims. In split mode, the merged list, saying which reviewer each finding came from.
2. **Your view, separately** — which findings you agree with and which you dispute, each with evidence. Spot-check every **blocks** and **wrong result** finding in the repo yourself before agreeing. Dispute a finding that reopens something the human explicitly approved, or that is a preference rather than a defect, and say why.
3. Stop there. The human decides which findings to fold in; only then update the decisions, ADRs or glossary.
