# Reproducibility and Rehydration

The Genesis Code Protocol emphasises reproducible research.  For each experiment or analysis:

1. **Write a reproduction protocol.**  Document the procedures, inputs and expected outputs in `REPRO_PROTOCOL.md`.  This file should be detailed enough for another researcher to follow without ambiguity.
2. **Record results.**  Save the results of the experiment in `REPRO_RESULTS.csv` or another structured format.  Include relevant metrics, statistical analyses and references to evidence.
3. **Capture the environment.**  Create an `ENV_LOCKFILE.yml` capturing software versions, random seeds, hardware resources and any external dependencies.  This ensures that the experiment can be rerun under identical conditions.

### Rehydration

To **rehydrate** (reproduce) a run:

1. Load the reproduction protocol, results and environment lockfile into your environment.
2. Install the specified software versions and configure the environment according to the lockfile.
3. Execute the steps in the reproduction protocol.  Compare your results against those in the original run and document any deviations.
4. Update your evidence index, claim graph and ledgers with the reproduced results.

For live systems or streaming data, provide simulation harnesses or test benches to approximate real‑world conditions.  This makes the reproduction process more robust and independent of external factors.