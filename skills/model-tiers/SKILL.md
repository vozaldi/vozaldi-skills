---
name: model-tiers
description: Labels work `low`, `medium` or `high` and resolves each label to a concrete model and effort. Use when writing or reviewing tickets that carry a `Tier:` line, when choosing a model for a subagent or a planning session, or when another skill (`implement-loop`, `review-decisions`) resolves a tier.
---

# Model tiers

A **tier** says how hard a piece of work is: `low`, `medium` or `high`. A **mapping** turns each tier into a model and an effort. Tickets and roles name tiers only, so the models can change per project, per PC or per run without touching them.

Find your branch:

- writing or reviewing tickets: [Choosing a tier](#choosing-a-tier);
- picking the model for a planning session: [Planning guidance](#planning-guidance);
- resolving tiers before spawning agents: [Role defaults](#role-defaults), [Raising a tier](#raising-a-tier) and [Resolving a tier](#resolving-a-tier).

## Choosing a tier

Take the highest tier that any part of the ticket matches.

| Tier | Work |
|---|---|
| `low` | Mechanical: version bumps, renames, moved files, copy edits, config one-liners. |
| `medium` | A normal slice with a clear spec and patterns nearby to follow. |
| `high` | Risky: library or API migrations, cross-repo contracts, auth, payments, data migrations, concurrency, nothing nearby to copy, or open claims tagged `unverified`. |

Every ticket gets a `Tier:` line with a one-line reason, so the human can check the choice while reviewing the tickets:

```
Tier: medium (new list filter, same pattern as the existing status filter)
```

Follow the tracker's own format for ticket header lines, and place the line where the tracker doc says. A ticket without the line counts as `medium`.

## Role defaults

The role keys of the `implement-loop` skill. Checks run on `high` whatever the ticket's tier.

| Role key | Tier |
|---|---|
| `code` | the ticket's `Tier:`, or `medium` when absent |
| `fix` | the ticket's tier |
| `review`, `final-review`, `final-fix`, `verify`, `librarian` | `high` |
| `merge` | `medium` |
| `build`, `check`, `preflight` | `low` |

The orchestrator runs on the session model. The `review-decisions` reviewer runs on `high`.

## Raising a tier

- **After a failed verify**, each `fix` runs one tier above the previous `code` or `fix` of that ticket, capped at `high`.
- **Under-tiered.** A `code` agent that finds its ticket harder than its tier stops before committing, writes no marker, and reports `under-tiered: <reason>`. The orchestrator dispatches `code` again one tier up. An agent already on `high` carries on.
- A raised tier stays raised for the ticket's later `fix` agents. Only the human lowers a tier.

## Planning guidance

Guidance for the human choosing a session model; nothing enforces it.

| Step | Tier |
|---|---|
| grilling, `review-decisions`, `to-spec` | `high` |
| `to-tickets` | `medium` |
| lookups | `low` |

## Resolving a tier

Only the `implement-loop` orchestrator and `review-decisions` resolve tiers. They pass `model` and `effort` when they spawn an agent; the agent itself never reads the config.

### Default mapping

For Claude Code, when nothing is configured:

| Tier | Model | Effort |
|---|---|---|
| `low` | `sonnet` | `low` |
| `medium` | `sonnet` | `medium` |
| `high` | `opus` | `high` |

Another harness has no default mapping: a tier its config leaves out falls back to the session model.

### Config

The config sits in `.agents/` at the **session root**: the workspace root, or the repo root when there is no workspace. For each key, the first source that sets it wins:

1. the prompt of the run;
2. `.agents/model-tiers.local.json`, this PC's choice;
3. `.agents/model-tiers.json`, the project's choice;
4. the defaults in this skill.

Sources merge key by key, down to `model` and `effort`: a file that sets only `tiers.claude-code.high.model` changes only that.

A project ignores `.agents/model-tiers.local.json` in git and keeps `.agents/model-tiers.json` tracked. Check this with `git check-ignore` when creating either file, since a blanket `.agents` ignore rule hides both.

### Schema

[`model-tiers.example.json`](model-tiers.example.json) is a full file to copy from. Every key is optional.

- `harness`: which `tiers` entry to use, such as `claude-code` or `codex`. Set it only in the per-PC file; in the project file it would force one harness's models on every PC. When set, it wins even over the harness you are running in; when absent, use the one you are running in. Entries for other harnesses are ignored.
- `tiers.<harness>.<tier>`: `model` and `effort` for that tier.
- `roles.<role key>`: a tier for that role, replacing the role default. On `code` or `fix` it also replaces the ticket's tier.

### Fallbacks

A config problem never stops a run:

| Problem | Do |
|---|---|
| A file is not valid JSON | ignore the whole file, continue with the next source |
| A tier name is unknown, or a value is still a `<placeholder>` | ignore that key, continue with the next source |
| The harness refuses the model, or none is set | use the session model, and keep the tier's effort when one is set |
| The harness has no per-agent effort | spawn without effort |

Pass model and effort values through as written; the harness is what refuses them. Record every fallback where the caller logs its models, as `<model> (wanted: <tier>, <reason>)`, and an ignored file as `<file> ignored: <reason>`. Repeat both in the final report to the human.

In Claude Code, per-agent effort needs version 2.1.292 or later, and the `CLAUDE_CODE_EFFORT_LEVEL` environment variable overrides it. The desktop app runs its own bundled version, so `claude --version` can name a different one; when the agent tool takes an `effort`, pass it and record no fallback.
