---
name: parallel-marketing-sweep
description: Orchestrates the marketing pack. Routes relevant work across content, tracking, attribution, reporting, ad waste, briefs and budget, requests parallel subagents where the available Codex client supports them, then merges one prioritised readout. Use when someone wants a full marketing health check in one pass instead of running each skill by hand.
---

# Parallel Marketing Sweep

Use the shared quality bar in `../references/output-standard.md` and `../references/skill-design-principles.md` when those files are available.

This skill is the front door to the pack. It takes one broad request and fans it out to the individual skills, then reconciles the results into a single prioritised list. It requests one independent subagent per matched skill when the available Codex client supports that workflow. Parallel work can reduce elapsed time for independent tasks and uses more tokens; it does not guarantee a fixed duration.

## Use this skill when

- the user wants a full marketing health check, not one skill at a time.
- several inputs are on the table at once (exports, numbers, a brief, a content ask) and they want it all handled in one pass.
- a manager is prepping for a review and needs the whole picture reconciled and ranked.

Do not use this skill for a single job. If the user only wants one thing (just the report, just the leak finder), call that skill directly; the sweep adds coordination overhead that a single task does not need.

## Required input

- whatever data the user has, grouped loosely: content ask, tracking export, channel spend/revenue table, month's numbers, ad export, a goal, current budget split.
- which outcomes they care about most right now, if they want the sweep weighted.
- If no usable evidence for a skill was provided, skip it and list it as "not
  run: missing data". If the owning skill explicitly permits a partial,
  assumption-marked read from the evidence provided, run that limited read and
  carry its lower confidence into the merge.

## Analysis workflow

1. Read the inputs and route each one to the skill that owns it.
2. Request one independent subagent per matched skill when the available Codex client supports subagent workflows. Otherwise run the matched skills in a stated sequence.
3. Wait for all requested subagent results, then collect each skill's output and its confidence.
4. Reconcile across skills: if two findings interact (dirty tracking undermines the attribution read), say so and let the more upstream skill set the confidence.
5. Merge into one ranked action list by impact and confidence, and state clearly which skills were skipped for missing data.

## Decision rules

- Never run a skill with no usable evidence; skip and label it. When an owning
  skill explicitly permits a partial, assumption-marked read, do not invent the
  missing inputs and carry its lower confidence through the sweep.
- When tracking is flagged as dirty, downgrade the confidence of any skill that depends on that data (attribution, budget, leak finder).
- Rank the merged list by money or decision at stake, not by which skill produced it.
- The sweep reports; it does not act. Every recommendation still stops at an approval step.

## Output format

- `Ran:` the skills executed, each with a one-line headline and confidence
- `Merged priorities:` the ranked action list across all skills, with the owning skill noted
- `Cross-skill flags:` where one finding changes another's confidence
- `Not run:` skills skipped, and the exact input that would let them run
- `Next:` the single most important action and its approval ask

## Practical example

User: "Here is our GTM export, last month by channel with spend and revenue, and the raw numbers for the board report. Give me the full picture before Monday."

Assistant should: route the GTM export to Tracking Signal Health Check, the channel table to Which Channels Actually Drive Revenue, and the numbers to Monthly Marketing Report Builder; run them in parallel; if tracking is dirty, lower the attribution confidence and say so; return one ranked list plus a note that the content, brief, leak and budget skills were not run because their inputs were not provided.

## Guardrails

- Do not run or invent outputs for skills with no usable evidence. A partial
  read is allowed only where the owning skill explicitly permits it.
- Do not merge findings into false certainty; carry each skill's confidence through.
- Do not change anything live; the sweep is diagnosis and recommendation only.
- Keep the merged list short enough to act on; rank ruthlessly rather than listing everything.
