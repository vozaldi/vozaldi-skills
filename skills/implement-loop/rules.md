# Rules for every role

Read by every agent of the [implement loop](SKILL.md). Paths, labels and marker strings come from **the adapter** the project's agent doc names; the model of each role comes from Models in `run-context.md`.

## Roles

Role order per ticket: `code` → `review` → `fix` → `verify`; `fix` is skipped when the review has nothing to apply. A `preflight` runs before the first ticket when a repo has no baseline yet. A range adds one `final review` and, when it finds something, one `final fix` per repo; one `librarian` follows at the end of the run. Parallel mode adds a `merge` per ticket before the final review (`parallel.md`). A ticket's apps are those its spec or paths point at; each app's agent doc (named in the adapter) names its static check, its tests, its known-failure baseline and its live-check recipe, unless the adapter names them.

| Role | Job | Ticks | Leaves behind |
|---|---|---|---|
| preflight | Runs each touched repo's static check and tests and checks that its app is reachable | nothing | the repo's entry in the baseline file, root commit |
| code | First checks each claim the ticket or spec tags `unverified` against the installed dependency sources and records the result; implements the ticket under the test policy (below); runs the static check and single test files often and the full suite once; updates docs and maps | items proven by tests or static checks, never a runtime criterion | app commits, `code` comment |
| review | Runs the `code-review` skill from `<base>` against ticket + spec + ADRs, plus the nearby-code check | nothing | `<feature dir>/reviews/<NN>.md`, `review` comment with `To apply: <n>` |
| fix | Applies the review file's must-fix and optional findings, skipping any that check out wrong (with the reason), or the `code` failures in the verify file; records decisions for the human; reruns the static check and the full test suite | nothing new unless proven | app commits, `fix` comment |
| merge | Parallel mode only: merges the ticket into the integration branch once its checks pass (`parallel.md`) | nothing | merge commit, `merge` comment, root commit |
| verify | Plans the live checks, builds through build agents, runs each check group through a check agent (`verify.md`) | live items it proved | `<feature dir>/verify/<NN>.md`, `verify` comment, Status |
| final review | Reviews one repo across the range for problems that span tickets | nothing | `<feature dir>/reviews/final-<repo>.md` |
| final fix | Applies the final review file, like `fix` | nothing new unless proven | app commits, `Applied` line, `fix` comment on each ticket it changed |
| librarian | Once per run, writes the open doc proposals that hold up into the docs (`librarian.md`) | nothing | app doc commits, `librarian` comments |

When a skill a role names (`code-review`, `tdd`) is not installed, the role does that job itself without it.

## Markers

Every role appends one dated comment to the ticket under `## Comments`, headed with its marker. Markers and headings are written in the local strings the adapter maps them to, or as they stand here when it maps none; this skill names them by their canonical form:

- `**YYYY-MM-DD (agent, code):**` — states `Base: <sha>` for each repo it touched (HEAD before the work; when an interrupted `code` already left commits of this ticket, the parent of the first one, and the work continues from them) and the static-check baseline (for example the existing error count).
- `**YYYY-MM-DD (agent, review):**` — one line pointing at the review file; `To apply: <n>`, the number of must-fix and optional findings together, leaving out decisions for the human; then its `Doc proposals` when it has proposals.
- `**YYYY-MM-DD (agent, fix):**`
- `**YYYY-MM-DD (agent, merge):**` — parallel mode only; states `Outcome: merged` or `Outcome: failed` with the reason.
- `**YYYY-MM-DD (agent, verify):**` — states `Outcome: passed`, `Outcome: passed-static`, `Outcome: code-failure` or `Outcome: blocked` (`verify.md`, Record). `passed-static` carries an `Unverified:` list.
- `**YYYY-MM-DD (human, decision):**` — the human's answer to open decisions, proposals and `rule` proposals, written by the orchestrator or the human; the next `fix` (or `code`, when the ticket has no `code` marker) applies the answers to decisions and proposals, the librarian the approved proposals.
- `**YYYY-MM-DD (agent, librarian):**` — the result of each proposal it handled on the ticket: written, with the file, or rejected, with the reason.

The adapter also lists the legacy markers that older tickets carry and how each counts.

## Rules

- **Run context.** `<feature dir>/run-context.md` holds this run's paths, scope, mode, worktree, verify mode, resolved models, device and shared build; when it is absent, read it as Mode `sequential`, Worktree `none`, Verify `per-ticket`, every role on the session model, the adapter's default Device, Shared build `none`. With `Verify: deferred`, native builds belong to build agents alone: code, review and fix stop at the static check, tests and prebuild.
- **Production.** No production logins, no requests to production servers, no writes to production databases, and no flows that reach real people (messages, emails, payments). An item that can only be proven that way stays unticked for the human.
- **Real data.** Neither runtime checks nor test suites write to a store that holds real data, local copies of production included, except for the writes the adapter or the app's recipe says the human allowed. The adapter or recipe names each app's local and test stores; before the first test run, confirm in the app's config which store its tests use. A state that needs such a write is human-only. A test suite that would run against such a store is not run, and is reported as unverified.
- **Runtime criteria.** A runtime criterion describes what someone sees or receives from the running app: UI, or an HTTP response. It is ticked only on evidence from the running app. Tests, types and code reading leave it unticked.
- **Start clean.** Code, fix and verify first clear what an interrupted verify left behind, as the app's live-check recipe describes (harness, running servers, device state), and say so in their comment.
- **Checkpoint commits.** Commit as the adapter describes for the repo layout, and in parallel mode as `parallel.md` does: in a root with app repos, app code in the app repo on its current branch, then a root commit holding the ticket file (and review or verify file) plus the app pointer bump; when the root is the app repo, one commit holding both. Leave the push to the human, and stage only files your role touched.
- **Status** stays at the ready Status until verify sets the end-of-run Status. The one exception: a role that writes a proposal sets the human Status, `ready-for-human` unless the adapter maps it, with a `Reason:` line directly below.
- **Test policy.** Follow the test policy the ticket states; else the one the app's agent doc states; else use the `tdd` skill at sensible seams. A policy here outranks any test instruction from the skill that invoked the loop.
- **Contracts.** When a ticket consumes a contract note, code works from that note and opens no file of the producing repo. A gap in the note is a decision for the human, not a reason to read the producer's code.
- **Reading code.** Search for the symbol first and read around it; never read a large file whole without a reason. Maps follow the app's format (named in the adapter).
- **Known failures.** Read the app's known-failure baseline before judging a failing test or type error new. A failure listed there is not your ticket's.
- **Clean code and docs.** Code, doc comments and `docs/` describe current behaviour and its reasons in their own terms. Ticket numbers, tracker paths, review findings and migration history live only in the tracker. Review treats a violation as must-fix.
- **Decisions for the human** go under a `Decisions for the human` heading in the role's comment, with the options; keep the current behaviour and continue. The hard stops the adapter lists are such decisions. A decision too big for this becomes a proposal (below).
- **Written standards.** When the app has the written standards file the adapter names, code and review roles read it first. It outranks nearby code, and review treats a violation as must-fix.
- **Nearby code.** Review compares each new style override, raw component and hand-written helper with how nearby code does the same thing. When the code departs from a convention no doc states, review records an optional finding plus a `rule` proposal for the convention; when the ticket explicitly asks for the departure, a decision for the human instead. An unwritten convention never makes a finding must-fix.
- **Unprovable items** stay unticked with what was checked and exactly what remains for a human.
- **Report** to the orchestrator in at most 250 words: the model you run on, as your environment states it, commits (each repo), Status, unticked items and why, decisions for the human, the path of a proposal you wrote, the number of doc proposals, blockers. Details belong in the ticket comment, review file or verify file.

## Proposals

A decision for the human becomes a proposal when it contradicts the spec or an ADR, changes another ticket or repo, or leaves no safe way to carry on. The role that finds it:

1. Writes `<feature dir>/_proposals/<slug>.md`: `Status: pending`, the finding with file:line evidence, why the plan missed it, the options with a recommendation, and the affected tickets.
2. Sets the ticket to the human Status, with `Reason:` naming the decision in a few words and the proposal's path. A final review or final fix sets it on each ticket the decision stops.
3. Writes its marker only when its own job is done apart from the decision. A `code` agent that stops early undoes its unfinished edits and writes no `code` marker, so the ticket starts again at `code` once the human settles it.
4. Commits as usual and returns. The orchestrator carries the proposal to the human (`SKILL.md`, Proposals).

## Doc proposals

Code, review, fix and verify record knowledge that lies beyond the ticket's own change as proposals for the librarian: a convention in nearby code, a quirk of a recipe or platform, a doc found wrong, glossary drift, or a step of this loop that wasted effort or read unclear. Docs the ticket's own change affects (maps, the domain doc, glossary entries the ticket defines) stay in that change.

- Proposals go under a `Doc proposals` heading in the role's comment, one bullet each: the kind, the target doc, the text or change, and for a `fact` its evidence (file:line, or a command and its output).
- `fact`: checkable against the code; the librarian re-checks the evidence. `rule`: a convention or wording the human chooses, written only after a `human, decision` approves it. A decision for the human about a doc beyond the ticket is a `rule` proposal.
- A proposal is open until a later `librarian` comment on its ticket records its result, or a `human, decision` comment declines it.
- Everything written into the repos follows the language rules of the root agent doc.
