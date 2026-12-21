# Example prompts

## Explain a perturbation screen

> Use $mechanism-discovery to analyze the Perturb-seq data in this directory. Why do only some growth-limiting perturbations increase lineage-associated RNA expression? Compare the predictions of general growth inhibition, selective survival, and cell-state transitions. Look for independent measurements and informative negative controls. If the mechanisms remain indistinguishable, quantify which explanations are still compatible with the data.

## Explain the dynamics of a time series

> Use $mechanism-discovery to explain why synthesis rates and molecular abundance change at different times in this multi-omics time series. Harmonize the units and start with a simple mass-balance model. Hold out a time interval to test predictions. Investigate systematic departures from the model and identify which parameters the data can estimate independently.

## Resume an existing project

> Use $mechanism-discovery to read research_log.md and identify the objection most likely to overturn the main conclusion. Run the strongest feasible test first. Preserve failed analyses and data splits. If the main hypothesis fails, pursue the next promising lead. Explain how the evidence changed the conclusion and provide the commands needed to reproduce the results.
