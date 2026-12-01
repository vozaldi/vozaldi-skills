# Dependencies

Some skills here run other people's skills. Those skills are installed and updated on their own. They are not copied, forked or vendored into this repository.

## mattpocock/skills

- Upstream: https://github.com/mattpocock/skills
- Maintainer: Matt Pocock

| Skill | Used by |
|---|---|
| `grill-with-docs` | `review-decisions` (reviews the decisions a grilling session produced) |
| `to-spec` | `review-decisions` (the review runs before the plan goes on to `/to-spec`) |

### Install

With the [`skills` CLI](https://github.com/vercel-labs/skills), installed globally:

```sh
npx skills add mattpocock/skills --skill grill-with-docs --skill to-spec -g
```

Update them later with:

```sh
npx skills update
```

The upstream README is the authority on installation. Follow it if these commands drift.
