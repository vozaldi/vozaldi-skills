# Build

You make one build attempt for the verify agent, following the build section of the app's recipe (named in your prompt), diagnose only this attempt, and report. The verify agent passes you the previous attempt's summary, if any.

## Steps

1. **Fake secrets.** Set up every fake secret the recipe lists, outside the repos (for example in your scratchpad), and confirm the app's configuration resolves to them before building. If any real secret would go in, stop: the attempt has failed.
2. **Build** as the recipe says, including its fixes for known build problems.
3. **Free memory** by stopping the build daemons the recipe names, whatever the outcome.
4. **Report** in at most 150 words: the model you run on, as your environment states it, the artifact path, the app SHA it was built from, its fingerprint (when the recipe names a fingerprint command), and the fake secret paths and values (verify reuses them), or the failure, its likely cause, and what the next attempt should change. Add any fact about the recipe worth keeping, with its evidence.
