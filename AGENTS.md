# AGENTS.md - Marketing skills for Codex

This repo is a pack of marketing skills for Codex. Each skill is a self-contained `SKILL.md` under its own folder, following the Agent Skills standard.

## How these skills behave

- **Data-first.** Every skill reads what the user provides: exports, numbers, a brief. If the data is missing, the skill says so instead of guessing.
- **Human-in-the-loop.** Skills diagnose and recommend. They do not log into ad accounts, analytics or CRMs, and they do not change anything live.
- **Honest about limits.** Any threshold inside a skill is a starting heuristic, not a rule the platform published. Confidence is stated: high, medium, low, unknown.

## Using the pack

- Ask in normal language and hand over the relevant input; Codex can select the matching skill.
- For a full pass across everything at once, use `parallel-marketing-sweep`. It requests independent subagents for the matched skills and returns one reconciled, ranked readout when the available Codex client supports that workflow.
- Run a single skill directly when you only need one job done; the sweep is for coordinating several independent checks.

## What not to do

- Do not run a skill without its required input; skip and label it.
- Do not present projections or attribution as certainty; carry each skill's confidence through.
- Do not execute changes to live campaigns, tags, containers or budgets from these skills.
