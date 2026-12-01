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
| [review-decisions](skills/review-decisions/SKILL.md) | A read-only subagent reviews a plan's decisions before you approve them. |

Dependencies on other people's skills are listed in [dependencies.md](dependencies.md).

## Install a skill

Link its folder into the agent's skills directory.

Claude Code, Windows (junction, no admin needed):

```powershell
New-Item -ItemType Junction -Path "$env:USERPROFILE\.claude\skills\review-decisions" -Target "D:\codespace\_ai\vozaldi-skills\skills\review-decisions"
```

Claude Code, macOS / Linux:

```sh
ln -s "$PWD/skills/review-decisions" ~/.claude/skills/review-decisions
```

For other agents, link `skills/<name>` into their skills directory.
