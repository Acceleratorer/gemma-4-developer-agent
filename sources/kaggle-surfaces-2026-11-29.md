# Kaggle surface audit — 2026-11-29 23:38 UTC

## Latest leaderboard/topic refresh — 2026-11-29 23:59 UTC

The public board now has `7,083` rows; Accelra remains rank `2,112` at `0.18`, and the top remains `0.24`. The snapshot is archived at `data/local/leaderboard-2026-11-29-2359utc/gemma-4-developer-agent.zip` with SHA-256 `8E67222AA0523414F4E7272633678FC3064A8BF753DED0CC801C446E40B08183`. Topic `762916` gained two participant replies but no organizer ruling, so no candidate or selection changed.

## Latest authenticated refresh — 2026-11-29 23:38 UTC

The authenticated competition, submission, leaderboard, code, and model state was refreshed after the prior five-surface audit. The public board remains at `7,082` rows: `Accelra` is rank `2,112` with public score `0.18`, while the top remains `0.24` (20 teams). The fresh public export is preserved under ignored `data/local/leaderboard-2026-11-29-2335utc/gemma-4-developer-agent.zip` with SHA-256 `EA0EC06ECB6584DD2F1683C457D6EA532784EC8A44983C1DA6B7E5CEB5D099E3`.

All five submissions are still `COMPLETE`; private scores remain blank. GPU quota is `5.57h`, TPU quota is `20.00h`, and the quota refresh is `2026-12-05 00:00 UTC`. No submission or selection changed.

The newest code entry, [Ryan Holbrook's small-model leaderboard](https://www.kaggle.com/code/ryanholbrook/gemma-4-developer-agent-small-model-leaderboard), completed a data-only refresh: Accelra is rank `702` at small-model score `0.06`, while the small-model top is `0.12`. It creates no submission or evaluator result. The next entry, [harigov63/notebook-agent-ipynb](https://www.kaggle.com/code/harigov63/notebook-agent-ipynb), ended `KernelWorkerStatus.ERROR` and is a starter/mock implementation. Details and hashes are in [`public-kernel-screen-2026-11-29-followup.md`](public-kernel-screen-2026-11-29-followup.md#ryan-small-model-leaderboard-refresh--2026-11-29-2354-utc). Neither is a promotion candidate.

The models search and discussion page still contain no new score-bearing paired candidate or organizer ruling. The latest discussion API recheck found only participant queue/extension replies; see [`public-discussion-followup-2026-11-29.md`](public-discussion-followup-2026-11-29.md#latest-authenticated-api-recheck--2026-11-29-2353-utc). Robina's two loop-breaker cards were checked at the artifact level; their identical tiny first-layer adapter payloads and synthetic TRAP-25 claim add no promotion evidence. See [`robina-model-audit-2026-11-29.md`](robina-model-audit-2026-11-29.md). Keep V5 `58729936` and Patchsmith `58883031` selected; do not spend the remaining slot.

This is the dated readout for the five Kaggle pages requested in the project brief. The authenticated vendored CLI was used for the machine-readable checks; browser HTML is client-rendered and does not expose the same tables to a text fetch.

## Canonical pages

- [Overview](https://www.kaggle.com/competitions/gemma-4-developer-agent)
- [Data](https://www.kaggle.com/competitions/gemma-4-developer-agent/data)
- [Code](https://www.kaggle.com/competitions/gemma-4-developer-agent/code)
- [Models](https://www.kaggle.com/competitions/gemma-4-developer-agent/models)
- [Discussion](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion)

## Overview and data

The competition deadline is `2026-12-02 23:59 UTC`. The public board has `7,082` teams. Accelra is rank `2,112` at public score `0.18`; the public top is `0.24` (20 rows in the top page). The current public leaderboard export is kept outside Git at `data/local/leaderboard-2026-11-29-2322utc.json`.

Authenticated submissions are unchanged:

| ID | Candidate | Status | Public score |
| ---: | --- | --- | ---: |
| `58965387` | E4B distilled LoRA | COMPLETE | 0.06 |
| `58883031` | Patchsmith exp021 | COMPLETE | 0.17 |
| `58729936` | Budget-Fit V5 | COMPLETE | 0.18 |
| `58624160` | Idris v24 | COMPLETE | 0.10 |
| `58527796` | reference budget v2 | COMPLETE | 0.15 |

Kaggle reports `1` submission remaining today, GPU `5.57h` remaining, TPU `20.00h` remaining, and quota refresh at `2026-12-05 00:00 UTC`. Private scores are not exposed before the competition closes.

## Code page

The current authenticated listing contains 100 notebook entries. The newest entries relevant to this agent are:

| Entry | What the pull showed | Decision |
| --- | --- | --- |
| [harigov63/notebook-agent-ipynb](https://www.kaggle.com/code/harigov63/notebook-agent-ipynb) | Placeholder/mock patch generation; no evaluator score. | No promotion. |
| [evgendvorkin/gemma-4-httpx-19-24-24-24](https://www.kaggle.com/code/evgendvorkin/gemma-4-httpx-19-24-24-24) | Package-only V24/P18 reproduction; local HTTPX import-path correction, no submission ID. | Provenance only. |
| [ziadsamer/fork-of-generation-all-shards-gpu](https://www.kaggle.com/code/ziadsamer/fork-of-generation-all-shards-gpu) | Custom `skill_arms` run: base `4/8`, adapter `2/8`, total `6/16`; no official evaluator matrix. | Adapter rejected; no restart. |
| [nusrati/gemma4-swekit-gpu-dev](https://www.kaggle.com/code/nusrati/gemma4-swekit-gpu-dev) | Public local Patchsmith ruler run `37/68`; this is not a competition score. | Interesting local evidence, not a submission replacement. |
| [ranjeet258/gemma-4-forty-call-repair-with-edit-lora](https://www.kaggle.com/code/ranjeet258/gemma-4-forty-call-repair-with-edit-lora) | Adapter packaging and training-loss report; no attributable official score. | Hypothesis only. |

The pulled source and outputs are under ignored `data/local/research/code-audit-20261130/`.

## Models page

The most relevant public model card is [Scott Weeden's Gemma 4 31B SWE Tool-Use LoRA](https://www.kaggle.com/models/scottweeden/gemma-4-31b-swe-tool-use-lora). It is a rank-16 adapter trained on resolved agent turns, but its card reports the held-out repository-repair run as pending and provides no competition submission ID or leaderboard score. It is therefore not a safe basis for spending the final submission slot.

## Discussion page

- [Local eval kit, `src/` fix](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/762302): adding `src/` first on `PYTHONPATH` reportedly moves the author's gold check from `74` to `114/129` (`httpx` 1/1, `requests` 9/13). This is verifier/environment evidence, not an agent-package score.
- [Timeout checklist](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/762632): participant evidence says `timeout_seconds` also limits the verification pytest process; short values can turn a correct patch into a failed score.
- [Per-task timeout reports](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/762571): participant reports around six minutes are possible, but this is not an organizer ruling.
- [Submission queue update](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/760471) and [deadline extension request](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/762793): queue delays are reported at 30–40 hours; no extension ruling was visible in this audit.
- [Submission still running at deadline](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/762916): participant question remains unanswered by an organizer.

## Decision and next check

Keep V5 `58729936` and Patchsmith `58883031` selected. Do not spend the remaining slot on an unscored adapter, a custom task protocol, or a package-only notebook. Recheck the authenticated submissions and final/private leaderboard after the competition closes, then record the authoritative rank and score in `sources/competition.md`, `milestone/PLAN.md`, and `log/experiment-log.csv`.

No rank-1 claim is justified while the private leaderboard is hidden.
