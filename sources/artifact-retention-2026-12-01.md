# Artifact retention and cleanup — 2026-12-01

This manifest records the local cleanup for the **Gemma 4 Developer Agent** workspace only.

## Removed scratch artifacts

The following ignored, reproducible scratch/cache trees were removed because they were not needed for the selected submission, package tests, or the post-deadline leaderboard check:

- `data/local/research/`
- `data/local/kaggle-cli-venv/`
- `data/local/.codex-kaggle-cli-20261126/`
- `data/local/tools/`
- `data/local/httpx-3672-diagnostic/`
- `data/local/public-audit-20261127/`

The nested research tree included downloaded public notebooks, model metadata, output bundles, and temporary audit checkouts. Those files were ignored local evidence, not tracked source or evaluation inputs.

## Retained local artifacts

The remaining ignored artifacts are limited to useful competition state and reproducibility inputs:

- official task and sample inputs such as `data/local/tasks.jsonl`;
- selected Kaggle submission checks and leaderboard snapshots;
- the latest live leaderboard export under `data/local/live-recheck-2026-12-01-1548/`;
- staged runner inputs under `data/local/kaggle-runner/`;
- TPU smoke outputs and package inspection evidence needed by the tracked audit notes.

Tracked source, tests, evaluation definitions, submission builders, experiment logs, and the final candidate package sources were not removed. Generated ZIPs remain reproducible through `py -3.12 module/build_submission.py`.

## Historical references

Older source notes and log rows still mention paths below `data/local/research/`. Those references are retained as provenance: they identify where an ignored pull was stored at the time of the audit. They do not assert that the old scratch files remain available, and the historical records were not rewritten merely to hide the cleanup.

## Scope boundary

No sibling competition workspace was modified. The separate-workspace inventory and owner follow-up list remain in [`scope-boundary-2026-11-30.md`](scope-boundary-2026-11-30.md).
