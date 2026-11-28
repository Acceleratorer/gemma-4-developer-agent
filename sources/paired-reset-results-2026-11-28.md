# Paired reset results — 2026-11-28

## Scope

The quota-reset experiment used `gemma-4-31b-it-qat-w4a16-ct`, request seed `42`, 28 tool calls, and an eight-minute task cap. The core set has 53 tasks; the fixed holdout has 18 disjoint tasks. The probe ran first on `fastapi_15588`.

The first post-reset kernel version exposed a harness serialization defect: `max_tool_calls` and `max_time_minutes` were strings in the notebook run specification, so every task failed inside `asyncio.timeout()` with `TypeError: unsupported operand type(s) for +: 'float' and 'str'`. That run is invalid evidence. Version 4 cast the fields to `int` and `float` before constructing `EvalConfig` and completed normally.

## Validated summaries

| Split | Candidate | Agent SHA-256 | Resolved | Summary |
|---|---|---|---:|---|
| Core 53 | current / V5 | `cc908f034d126410d5b6455cdcdf961e0e0396dec2b27cd3da0e1eb5dc76bb43` | 20/53 | `data/local/kaggle-runner/core-output-20261128T153222Z/dev-eval-9510b1943d82.json` |
| Core 53 | Patchsmith exp021 | `13ae3e13a8961a0398d91f664aa508db37ba033f78c832496f7f607589844d87` | 18/53 | `data/local/kaggle-runner/core-output-20261128T153222Z/dev-eval-88b18c17577a.json` |
| Holdout 18 | current / V5 | `cc908f034d126410d5b6455cdcdf961e0e0396dec2b27cd3da0e1eb5dc76bb43` | 9/18 | `data/local/kaggle-runner/holdout-output-after-completion/dev-eval-17fa90a0c3db.json` |
| Holdout 18 | Patchsmith exp021 | `13ae3e13a8961a0398d91f664aa508db37ba033f78c832496f7f607589844d87` | 10/18 | `data/local/kaggle-runner/holdout-output-after-completion/dev-eval-34de9eb57a81.json` |

The paired core comparison gives V5 a +2 lead. Patchsmith gains `rich_4079` and `rich_2725`, while V5 retains `rich_3278`, `fastapi_9753`, `rich_3777`, and `rich_3480`. The holdout comparison gives Patchsmith a +1 lead, with gains on `fastapi_9425` and `rich_3470` and a loss on `fastapi_14873`. Both comparisons were run with matching task IDs, model, seed, and budgets using `evals/compare_eval_summaries.py`.

## Submission decision

The evidence does not support replacing either arm with a single winner. Keep both exact 31B submissions as final-selection candidates:

- Budget-Fit V5: existing submission `58729936`, public score `0.18`.
- Patchsmith exp021: existing submission `58883031`, public score `0.17`.

The rebuilt six-file archives are `dist/final-v5-31b.zip` (SHA-256 `5915fd9ec2c39a3f86ec1b5a7deb58d9a4b7f9ad4ff08e482014f53cfe2fd6e2`) and `dist/final-patchsmith-exp021-31b.zip` (SHA-256 `02a7aa06bdac89097bb341c99b15d30e39802d3bc5ae3ee971aa8aa176f35659`). No new public upload is required for the two final-selection slots; avoid replacing scored submissions with an equivalent noisy draw while preserving the final-upload buffer.

The private leaderboard remains the only evidence for final rank. These local paired results do not establish rank 1.
