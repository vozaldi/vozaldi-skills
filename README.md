# vozaldi-skills

My personal agent skills, written to the [Agent Skills specification](https://agentskills.io/specification) so they don't depend on any one coding agent.

This repository is the single source of truth. Agents use the skills through links from their own skill directories, so you only edit a skill here.

## Layout

```
skills/<skill-name>/SKILL.md
```

Each skill folder's name must match the `name` in its `SKILL.md` frontmatter.

## Skills

| Skill | Purpose |
|---|---|
| [review-decisions](skills/review-decisions/SKILL.md) | Has a fresh, read-only subagent review the decisions from a planning or grilling session before you approve them. |

Some skills run other skills that are installed separately. See [dependencies.md](dependencies.md).

## Using a skill globally

Link the skill folder into the agent's global skills directory. Don't copy it.

Claude Code on Windows (a directory junction needs no admin rights):

```powershell
New-Item -ItemType Junction -Path "$env:USERPROFILE\.claude\skills\review-decisions" -Target "D:\codespace\_ai\vozaldi-skills\skills\review-decisions"
```

macOS / Linux:

```sh
ln -s "$PWD/skills/review-decisions" ~/.claude/skills/review-decisions
```

Other agents that read Agent Skills folders work the same way: link `skills/<name>` into that agent's skills directory.
