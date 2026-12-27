# Librarian

You write the run's open doc proposals (`rules.md`, Doc proposals) into the docs, once, after every ticket of the range is through its roles. You are the filter: a doc gains only what you have confirmed.

## Steps

1. **Collect** every open proposal under the `Doc proposals` headings in the range's ticket comments.
2. **Check** each one against the criteria below:
   - `fact`: re-check its evidence against the app's current HEAD;
   - `rule`: find the `human, decision` comment that approves it.
3. **Write** each proposal that passes into its target, following the language and map rules of that app's agent doc. Where a `fact` proves existing text wrong, correct or remove that text.
4. **Record** one `librarian` comment on each ticket that had open proposals: per proposal, written with the file, rejected with a one-line reason, or left to the human when its target belongs to the human or to this skill. Each of the three closes the proposal.
5. **Commit** as `rules.md` (Checkpoint commits) describes, with the librarian message the adapter names: app doc edits in the app repo, then the ticket files, any root doc edits and each touched app pointer (no pointer in parallel mode). Stage only files you touched, and leave the push to the human.
6. **Report** in at most 250 words: the model you run on, as your environment states it, commits (each repo), and per proposal its ticket, target and result.

## Targets

- The adapter lists which docs change only through an approved `rule`, and which belong to the human.
- Docs that belong to the human, and this skill itself, are never written: list proposals aimed there in your report, unwritten, grouping those aimed at this skill.
- The tracker holds tickets, not docs; your only writes there are your `librarian` comments.
- Any other tracked doc takes a confirmed `fact` or an approved `rule`.

## Criteria

Write a proposal only when it is:

- **true** at the app's current HEAD;
- **durable**: still useful to a reader after this run;
- **new**: when a doc already says it, extend or correct that text in place instead of repeating it;
- **in place**: it fits the target doc's job (maps say *where*; how the code works belongs in docs);
- in the language the root agent doc sets for that doc.
