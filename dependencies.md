# Dependencies

Skills from other repositories that skills here call. Install them separately; don't copy them into this repo.

## [mattpocock/skills](https://github.com/mattpocock/skills)

| Skill | Used by |
|---|---|
| `grill-with-docs` | `review-decisions`: reviews the decisions a grilling session produces |
| `to-spec` | `review-decisions`: runs before `/to-spec` |
| `code-review` | `implement-loop`: the review role runs it |
| `tdd` | `implement-loop`: the code role uses it when no test policy is stated |

Install globally with the [`skills` CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add mattpocock/skills --skill grill-with-docs --skill to-spec --skill code-review --skill tdd -g
```

Update:

```sh
npx skills update
```

If these commands stop working, check the upstream README.
