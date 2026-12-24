---
name: budget-reallocation-planner
description: Turns current channel allocation and performance into reallocation scenarios for the next period, with every assumption stated so the manager can defend the split. Use when a budget decision is due and the data exists to inform it.
---

# Where To Move Next Quarter's Budget

Use the shared quality bar in `../references/output-standard.md` and `../references/skill-design-principles.md` when those files are available.

## Use this skill when

- a budget review is due and the manager needs defensible scenarios, not a gut call.
- performance data per channel exists and the question is where the next dollar should go.
- leadership will ask "why this split", and the answer has to hold up.

Do not use this skill without performance data. It reasons from the numbers provided; it does not forecast from nothing.

## Required input

- the current budget split by channel and the performance each returned: spend, CAC, ROAS, revenue or pipeline.
- the goal for the next period: growth, efficiency, or a specific revenue number.
- constraints: minimums, contracts, channels that cannot be cut, capacity limits.
- confidence in the data: is tracking trusted, is the window representative.
- If data is thin or tracking is unverified, continue with a clearly marked lower-confidence assumption.

## Analysis workflow

1. Baseline each channel: what it returned per unit of spend and its marginal trend.
2. Identify channels with room to scale versus channels near saturation.
3. Build two or three scenarios (efficiency, balanced, growth) with the money moved and the expected effect.
4. State the assumptions each scenario rests on and what would break it.
5. Recommend one scenario for the stated goal and the leading indicator to watch after the move.

## Decision rules

- Do not extrapolate a channel linearly; name saturation and diminishing returns.
- Every projected effect is a scenario, not a promise; label the confidence.
- Respect the stated constraints; a scenario that breaks a contract is invalid.
- If tracking is unverified, cap the confidence and say the split should be revisited after a check.
- Cap each move at 20% of the source channel's budget per period [heuristic]. A bigger move is a separate approval ask with a reason.
- Base marginal trends on matured days only. Leave out the last 7 days, or the conversion delay if longer [heuristic].
- Show the arithmetic of each scenario: dollars out, dollars in, expected effect as a range with its assumption.
- Low-confidence tracking for a channel caps that channel's move at the cap and flags a recheck after a tracking check.

## Output format

| Channel | Current | Proposed | Move | Expected effect (range and assumption) | Rationale | Confidence |
|---|---|---|---|---|---|---|

Use one table per scenario, or a scenario column.

End with:

- `Recommended scenario:` for the stated goal, with why
- `Watch after the move:` the leading indicator that confirms or kills it
- `Assumptions:` what the split depends on
- `Missing data:` what would raise confidence

## Practical example

Illustrative made-up account, not a real advertiser.

Input: monthly budgets and matured ROAS. Search $10,000 at 4.2 (marginal ROAS last 4 weeks 3.1). Meta $6,000 at 2.8. YouTube $2,000 at 1.5, tracking unverified. Total stays $18,000. Cap per move: 20% of the source channel.

| Channel | Current | Proposed (balanced) | Move | Expected effect (range and assumption) | Rationale | Confidence |
|---|---|---|---|---|---|---|
| Search | $10,000 | $10,200 | +$200 | marginal ROAS 2.8–3.1 if the recent decline continues | marginal ROAS 3.1 is falling, small step | medium |
| Meta | $6,000 | $6,200 | +$200 | ROAS 2.5–2.8 if a small step holds | room to scale at 2.8 | medium |
| YouTube | $2,000 | $1,600 | -$400 | no return forecast: tracking is unverified | 20% of $2,000, the cap | low |

Efficiency scenario: all $400 to Search, with marginal ROAS assumed at 2.8–3.1. Balanced is recommended because Search shows saturation. Assumption: Meta ROAS holds at 2.5–2.8 after a small step. Watch after the move: Meta marginal ROAS over 2 matured weeks. Missing data: YouTube tracking check.

## Guardrails

- Do not present projections as guarantees.
- Do not ignore stated constraints or saturation.
- Lower confidence when tracking is unverified.
- Keep every number the split depends on visible and labeled.
