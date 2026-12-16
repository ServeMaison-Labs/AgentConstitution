# AgentConstitution
Study how simulated agents revise community rules within fixed, human-defined safety constraints.

## Experiment v0.1
Five simulated voters consider resource allocation amendments; immutable bounds and reserve checks block invalid proposals. A toy governance model, not a real constitution.

Open play.html directly or serve with python3 -m http.server 8000. Run node --test test.mjs and node scripts/benchmark.mjs. See docs/RESEARCH.md. MIT license.

## Access and usage

[Open the browser demo](https://servemaison-labs.github.io/AgentConstitution/play.html). No account or keys are required. Start with seed 42, note the round count, and export the JSON. For local testing, use a current Node.js LTS release and run the commands below. This is a toy simulation.

```sh
git clone https://github.com/ServeMaison-Labs/AgentConstitution.git
cd AgentConstitution
node --test test.mjs
node scripts/benchmark.mjs
```

## Contribute or review

- No organization invitation is required. Open or comment on an [issue](https://github.com/ServeMaison-Labs/AgentConstitution/issues).
- First contribution idea: Test whether proposals at the reserve boundary are rejected consistently.
- Fork the repository, create a branch, and open a focused pull request against its default branch. Link the issue and list the checks you ran.
- To reproduce a result, report the commit, seed, rounds, baseline, commands and limitations. Use synthetic data and don’t post credentials or personal data.

Read the [ServeMaison Labs collaboration guide](https://github.com/ServeMaison-Labs#collaborate).
