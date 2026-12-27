# Isolated run

How the orchestrator runs the [implement loop](SKILL.md), as a whole sequential run, in one worktree, so the human keeps editing the main checkout meanwhile. This is the one case where the run works on a run branch of its own (the adapter names it). From inside the worktree session, `cd` into the main checkout and `git -C <main checkout>` are refused, while a main-checkout path passed as an argument (such as `--reference`) works, so each step below runs from the side named.

The steps below cover both layouts the adapter can describe: a root with app repos, and a root that is itself the app repo. In the second, the root is the only "app" and the app-repo steps fall away.

## Set up

From the main checkout, before entering:

1. Note each touched app's current branch and HEAD (`git -C <app> branch --show-current`, `rev-parse HEAD`). In a root with app repos, the root's recorded app pointer often lags that HEAD; the run starts from the HEAD.

From inside the worktree (`EnterWorktree` with the run branch name; the root branch is `worktree-<name>`):

2. Per touched app repo, prepare it as the adapter describes for an isolated run, and create the run branch from the noted HEAD. When the SHA is missing from the remote, ask the human to push it.
3. Install dependencies with the command the adapter names per app. Real secrets stay out; verification runs on fake secrets.
4. Write the Worktree section of `run-context.md`: the worktree path, the root branch, and per app its run branch and starting SHA.

## Merge back

When the human asks:

1. `ExitWorktree` with `keep`.
2. Per app repo, from the main checkout's app folder on the human's branch with a clean working tree: `git fetch <worktree>/<app> <run branch>`, then `git merge --no-ff FETCH_HEAD`.
3. In the root: `git merge --no-ff worktree-<name>`. A merged app pointer is the run branch tip; bumping it to the app branch is the human's call.
4. Dispose: `git worktree remove --force <worktree>`, then `git branch -d worktree-<name>`.
