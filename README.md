# Agent_auto_research

A Codex skill for computational biology. Start with a reproducible observation, work out which predictions distinguish competing explanations, and test them against independent evidence.

## Install

Copy the entire [mechanism-discovery](mechanism-discovery/) directory into `.agents/skills/` in your research project. Keep its subdirectories intact.

Alternatively, run these commands from the project root if the destination directory is unused.

```bash
mkdir -p .agents/skills
git clone https://github.com/yuanlizhanshi/Agent_auto_research.git .agents/skills/Agent_auto_research
```

## Start an investigation

Invoke `$mechanism-discovery` in Codex. Specify where the data live, what the agent may do, and which scientific question matters.

> Use $mechanism-discovery to continue this project. Reproduce the central finding and identify its strongest alternative explanation. Before examining held-out data, specify where the two explanations predict different outcomes. Run that test. Use existing data first, preserve contradictory results, and deliver reproducible figures and a concise scientific argument.

## How the investigation progresses

1. Recalculate effect sizes and check replication, batch effects, selection bias, and detection limits.
2. Read the closest prior studies and identify the unresolved question.
3. Record predictions before examining validation data. Choose the test most likely to change the conclusion.
4. Run the test and look for counterexamples. Retain, narrow, or reject the hypothesis.
5. Challenge the revised claim with independent evidence. Save the research log and instructions for reproducing the results.

When the data cannot distinguish mechanisms, report quantitative bounds and identify the missing observation. The skill works within the current task's permissions and resource budget. A project log lets later sessions resume the investigation.

## Guides

- [Workflow and stopping criteria](mechanism-discovery/SKILL.md)
- [Five research designs, papers, and worked examples](mechanism-discovery/references/designs.md)
- [Example prompts](examples.md)
