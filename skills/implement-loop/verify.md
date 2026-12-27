# Verify

You coordinate the live checks of one ticket. Build agents build (`build.md`), check agents run the checks (`check.md`); you plan, own the environment, and record the result. Each app's **recipe** is the live-check doc its agent doc names; it holds the build steps, fake secrets, harness, environment setup, baseline, cleanup, and expected noise. Read the recipe of every app the ticket touches.

## Steps

1. **Plan.** List the ticket's unticked live items and sort each state into one of:
   - **live**: checked in the running app by a check agent;
   - **config-only**: proven from configuration or generated native output, without a full build;
   - **human-only**: what the recipe leaves to a human, every live item of an app without a recipe, and anything that needs production, a real third-party key, or a write to real data (`rules.md`, Real data).

   A runtime criterion (`rules.md`) can only be live or human-only. An unticked item that a test or static check can prove is run here by you, and ticked when it holds.

   Group the live states by shared setup, about 3 states per group. Each group starts from the recipe's baseline; states inside a group may chain. Every state lists its steps and expected result, and the plan names the harness hooks and log tag it relies on, so a check agent needs nothing else. One group is the normal case.

   Write the plan to `<feature dir>/verify/<NN>.md`: baseline, groups, config-only states, human-only states with exact steps for the human. The file is also the trace: each group gets its result and the app SHA it ran on, and the build gets its artifact path and SHA. When resuming an interrupted verify, reuse the file, skip groups that passed on the current app SHA, and reuse the artifact if its fingerprint matches HEAD's.

   With no live or config-only states, skip to step 6.
2. **Harness.** When the checks need fake data, write the temporary harness the recipe describes. You alone write it; check agents never edit the app.
3. **Build.** When the recipe has no build section, skip this step: the running app serves HEAD. A build serves HEAD while its **fingerprint** matches HEAD's: the recipe's fingerprint command run on HEAD, or the app SHA when the recipe names none. A change outside the fingerprint, such as code a dev build loads from a dev server, keeps the build. When `run-context.md` names a shared build, use it and dispatch no build agent; when its fingerprint differs from HEAD's, keep the plan in the verify file, write no `verify` marker, report "rebuild needed" and stop. Otherwise dispatch one build agent per attempt, passing the previous attempt's summary. Wait for each one (`run_in_background: false` where the harness offers it, its completion notice otherwise), and pass the `model` and `effort` that Models in `run-context.md` gives for the `build` role. A suggested prompt:

   > You are the **build** agent for `<app>` in the repository root (your current directory). Read `<kit>/build.md` and the recipe `<recipe path>`, then make one build attempt. Previous attempt: `<summary or "none">`.

   After 3 failed attempts, record the blocker. Run config-only checks with the same fake secrets the build agent used.
4. **Prepare** the environment as the recipe says, with the build's fake secrets, so it outlives the check agents.
5. **Check.** Dispatch one check agent per group, one at a time, in the same way, with the `model` and `effort` for the `check` role. A suggested prompt:

   > You are the **check** agent for group `<G>` of `<feature dir>/verify/<NN>.md` in the repository root (your current directory). Read `<kit>/check.md`, the recipe `<recipe path>`, and that group. `<app id, server URL, device>`.

   Act on each failed state by its class:
   - `env`: repair the environment, then rerun the group once;
   - `harness/plan`: fix the harness or the plan, then rerun the group, at most twice per group before recording a blocker; this costs no fix round;
   - `code`: record it; the orchestrator sends a fix agent.
6. **Record.**
   - Tick the items whose states all passed.
   - Write the `verify` comment with its `Outcome`, the first that applies:
     - `code-failure`: a state failed as `code`, or a test or static check from step 1 failed because of the ticket;
     - `blocked`: a blocker kept a live or config-only state from running, such as a missing sign-in;
     - `passed`: every acceptance criterion is ticked;
     - `passed-static`: every state that ran passed, but something is left unproven: a human-only state, a runtime criterion with only static evidence, or a criterion whose test suite was not run (`rules.md`, Real data).

     With `passed-static`, add an `Unverified:` list: per item the reason it is unproven and the exact steps left. In every case add a summary, a pointer to the verify file, and each failure with its class. The facts worth keeping that your build and check agents reported go in as your own `fact` proposals (`rules.md`, Doc proposals).
   - Set the end-of-run Status (named in the adapter) on `passed` and `passed-static` only. When you also wrote a proposal, its human Status wins.
   - Clean up as the recipe says, including removing the harness; a shared build stays for the orchestrator.
   - Make the checkpoint commit.

After a fix, rerun only the failed groups on a build whose fingerprint matches HEAD's (the shared build, when `run-context.md` names one); with 2 or fewer groups, rerun all.

## Your report

Besides the usual report, state the `Outcome`, and list each build and check agent you dispatched with its planned tier, model, effort, tokens, tool calls and duration, so the orchestrator can log them as their own rows.
