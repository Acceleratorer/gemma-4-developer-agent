# Gemma 4 Developer Agent

## Workspace scope

This repository is scoped only to the Kaggle Gemma 4 Developer Agent competition. Other folders under `D:\Code\Kaggle\competitions` are separate competition workspaces and are intentionally untouched; the inventory is recorded in [`sources/scope-boundary-2026-11-30.md`](sources/scope-boundary-2026-11-30.md).

Build and compare Gemma 4 coding-agent submissions for Kaggle's Google - The Gemma 4 Developer Agent competition.

The target is rank 1 on the final private leaderboard. Current Kaggle scores, pending submissions, and the next experiment are tracked in [`milestone/PLAN.md`](milestone/PLAN.md) and [`log/experiment-log.csv`](log/experiment-log.csv); local training-task scores are not leaderboard scores.

## Kaggle surfaces

- [Competition overview](https://www.kaggle.com/competitions/gemma-4-developer-agent)
- [Data](https://www.kaggle.com/competitions/gemma-4-developer-agent/data)
- [Code](https://www.kaggle.com/competitions/gemma-4-developer-agent/code)
- [Models](https://www.kaggle.com/competitions/gemma-4-developer-agent/models)
- [Discussion](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion)

The latest authenticated screen and candidate decision are recorded in [`sources/live-kaggle-recheck-2026-11-30-1517utc.md`](sources/live-kaggle-recheck-2026-11-30-1517utc.md) and [`sources/competition.md`](sources/competition.md); the current code screens are in [`sources/public-kernel-screen-2026-11-30.md`](sources/public-kernel-screen-2026-11-30.md) and [`sources/public-kernel-screen-2026-11-30-followup.md`](sources/public-kernel-screen-2026-11-30-followup.md).

## Build a submission

```powershell
py -3.12 module/build_submission.py --agent current --model gemma-4-31b-it-qat-w4a16-ct --output dist/main-31b.zip
py -3.12 module/build_submission.py --agent current --model gemma-4-e4b-it-qat-w4a16-ct --output dist/small-e4b.zip
```

The build checks archive paths, file types, model consistency, the required root `agent.yaml`, archive integrity, and the 3 GiB unpacked-size ceiling. It refuses to replace an existing output unless `--overwrite` is passed.

## Evaluate changes

Start with the fixed task set and local evaluation notes in [`evals/README.md`](evals/README.md). Use the same tasks, model, and request seed (42 by default) across prompt or budget comparisons. Historical runs predate explicit request-seed support. Record every run in [`log/experiment-log.csv`](log/experiment-log.csv). Kaggle public scores and local training-task scores are separate evidence.

## Project map

- [`module/`](module/README.md): submission source and deterministic ZIP builder.
- [`evals/`](evals/README.md): benchmark procedure and result conventions.
- [`tests/`](tests/): focused package-builder checks.
- [`log/`](log/README.md): experiment history.
- [`milestone/`](milestone/PLAN.md): current optimization plan and competition deadlines.
- [`sources/`](sources/competition.md): official competition sources and dated leaderboard snapshot.
- [`notebooks/`](notebooks/README.md): provenance for the imported Kaggle notebooks, kept locally.

Competition data and imported third-party notebooks are excluded from Git. Fetch data with the Kaggle CLI when needed; never commit credentials, raw snapshots, graph/embedding assets, or model weights.
