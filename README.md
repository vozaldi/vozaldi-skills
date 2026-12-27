# vozaldi-skills

Personal agent skills in the [Agent Skills format](https://agentskills.io/specification).

Edit skills here. Agents load them through links, so there is one copy of each.

## Layout

```
skills/<skill-name>/SKILL.md
```

The folder name must match the `name` field in `SKILL.md`.

## Skills

| Skill | What it does |
|---|---|
| [implement-loop](skills/implement-loop/SKILL.md) | Implements one ticket or a range with one fresh subagent per role, in projects that have an adapter for it. |
| [model-tiers](skills/model-tiers/SKILL.md) | Labels work `low`, `medium` or `high` and maps each tier to a model and effort, with per-project and per-PC overrides. |
| [review-decisions](skills/review-decisions/SKILL.md) | A read-only subagent reviews a plan's decisions before you approve them. |

Dependencies on other people's skills are listed in [dependencies.md](dependencies.md).

## Set up a new PC

1. Clone this repo.
2. Install the skills in [dependencies.md](dependencies.md).
3. Link each skill's folder into the agent's skills directory.

   Claude Code, Windows (junctions, no admin needed), from the root of this repo:

   ```powershell
   foreach ($s in 'implement-loop', 'model-tiers', 'review-decisions') { New-Item -ItemType Junction -Path "$env:USERPROFILE\.claude\skills\$s" -Target "$PWD\skills\$s" }
   ```

   Claude Code, macOS / Linux, from the root of this repo:

   ```sh
   for s in implement-loop model-tiers review-decisions; do ln -s "$PWD/skills/$s" ~/.claude/skills/"$s"; done
   ```

   For other agents, link `skills/<name>` into their skills directory.
4. Add this line to the global agent instructions (`~/.claude/CLAUDE.md` for Claude Code):

   ```
   When writing tickets, give each a `Tier:` line per the `model-tiers` skill.
   ```

   It lives there because the `skills` CLI would overwrite an edit to `/to-tickets` on update.
5. To use other models on this PC only, copy [model-tiers.example.json](skills/model-tiers/model-tiers.example.json) to `.agents/model-tiers.local.json` in the project and keep the keys you change.

Start a new session afterwards; skills load at session start.

## Use implement-loop in a project

The loop runs only where the project's agent doc (`AGENTS.md` or `CLAUDE.md`) names an **adapter**: one file with the project's paths, Status labels, repos, commit format, worktree setup, data stores and gates. Write the adapter, then point `/implement` and `/implement-spec` at the skill and the adapter from the agent doc.
