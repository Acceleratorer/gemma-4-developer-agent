# Short-contract prompt ablation — 2026-11-30

## Run

The private Kaggle kernel [`accelra/short-contract-unseen-18-seed42-31b`](https://www.kaggle.com/code/accelra/short-contract-unseen-18-seed42-31b) completed with status `COMPLETE`.

| Field | Value |
| --- | --- |
| Model | `gemma-4-31b-it-qat-w4a16-ct` |
| Agent | `module/agents/short-contract-v1/` |
| Task set | fixed `dev-valid-unseen-gold-verified` holdout, 18 tasks |
| Seed | `42` |
| Budget | 28 tool calls, 8 minutes/task |
| Run ID | `8b13b1de9746` |
| Agent SHA-256 | `252ac9af7a731dfc9f8def7c49b24b28a1818f46f019417bc3fb711dbcf9231a` |
| Result | `11/18 = 0.6111` |
| Evaluator errors | none |
| Total evaluator duration | `4,622.53s` |

Passed tasks: `fastapi_5077`, `fastapi_5624`, `fastapi_9425`, `fastapi_14372`, `fastapi_14463`, `fastapi_14873`, `rich_2943`, `rich_3067`, `rich_3676`, `rich_3905`, and `rich_4077`.

Failed tasks: `fastapi_13920`, `fastapi_14258`, `fastapi_14487`, `fastapi_15280`, `rich_3052`, `rich_3470`, and `rich_3535`.

## Comparison and decision

The same holdout produced `9/18` for V5 and `10/18` for Patchsmith. Short-contract gained `fastapi_9425` over V5 and `rich_3676` over both paired candidates; it did not resolve the four FastAPI and three Rich failures listed above. This is a useful prompt-ablation signal, but it is one unpaired run and has no 53-task core result.

The candidate was missing package license/notice files when the kernel ran. Those files are now tracked in `module/agents/short-contract-v1/`, but the runtime has not been re-evaluated after that metadata-only change. The agent YAML also declares graph tools while the prompt forbids using them. The run is local development evidence, not a Kaggle leaderboard score or submission.

The remaining GPU budget after this run was initially reported as `2.68h`, with `20.00h` TPU remaining. A 10-task matched core probe was started, but it produced no published artifact before quota fell to `0.67h`; the kernel was deleted to stop further spend. It must be treated as aborted evidence, not a zero score. Keep V5 submission `58729936` and Patchsmith submission `58883031` selected.
