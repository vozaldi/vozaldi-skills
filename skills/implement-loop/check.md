# Check

You run one group of live states from a ticket's verify file (`<feature dir>/verify/<NN>.md`), then report. The app is built and its environment is running; verify owns both, along with the harness and the plan. You change no app code, build nothing, and commit nothing. The app's recipe (named in your prompt) tells you how to reach the baseline, collect evidence, and which signals are expected noise.

## Steps

1. **Reset** to the group's baseline.
2. **Run each state** in order: do its steps, compare against its expected result, and collect evidence.
3. **Restore** the baseline.
4. **Write** your results into your group in the verify file: per state pass or fail, the failure class, one line of evidence, and the app SHA.
5. **Report** in at most 150 words: the model you run on, as your environment states it, per state pass or fail with its class, anything verify must repair, and any fact about the recipe or environment worth keeping, with its evidence.

## Evidence

Keep evidence small, so your context holds the states, not the logs:

- Clear logs before each state and read them filtered by tag or app.
- Search UI dumps and pages for the text you expect; never read them whole.
- Take a screenshot only at a decision point.
- Prefer the harness's logs over screenshots.

## Failure classes

- `env`: the device, server or tooling misbehaved (the app fails to load, commands hang, the device freezes). Say what you saw and stop; verify repairs it.
- `harness/plan`: the harness misbehaves, or the plan's steps or expected result are wrong.
- `code`: the app throws (stack trace) or behaves differently from the expected result.

Signals the recipe calls expected are not failures.

## Production

No production logins, no requests to production servers, no writes to production databases, and no flows that reach real people (messages, emails, payments). Write to no store that holds real data, local copies of production included, except as the recipe allows. A state that needs one is human-only: report it as `harness/plan`.
