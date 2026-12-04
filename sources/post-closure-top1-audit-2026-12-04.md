# Post-closure top-1 audit — 2026-12-04

## What remains possible

The authenticated competition record still reports deadline `2026-12-02 23:59 UTC`, `7,238` teams, and Accelra rank `2,572`. The API exposes `submissions_disabled=false`, but the terminal leaderboard is already published: Yurnero is first at final score `0.34`, while Accelra's scored submissions ended at private `0.15`. A new upload after closure cannot retroactively change the published final rank, so this work prepares the next scoreable evaluation instead of claiming top 1.

The final winner's public submission `59220551` has public score `0.25`; downloading its archive returns HTTP 403. No reproducible, licensed winner bundle was found. The public notebook `shipship/gemma-4-baseline-lb-0-24-fork` was fetched for read-only analysis into ignored `data/local/top-public-source-probe-2026-12-04/`; no notebook source or runtime files were copied into tracked code.

## Evidence about score noise

The public postmortem kernel `haileycheng/gemma-4-agent-29-redraws-and-the-public-lb-trap` reports 25 scored runs with public mean `0.147`, private mean `0.136`, public/private Pearson correlation `-0.13`, and Spearman correlation `0.67` across teams. Its output is retained under ignored `data/local/public-postmortems-2026-12-04/`. These are the author's aggregate measurements, not a score for this repository.

## Candidate prepared for the next evaluator

`module/agents/current/prompts/system.md` now adds three narrow safeguards:

- keep tests, `pytest.ini`, and `conftest.py` read-only and put scratch files under `/tmp`;
- update every relevant parallel implementation when an issue has sync/async, backend, overload, or export variants;
- inspect both tracked and untracked changes with `git status --short && git diff` before submission.

The rebuilt candidate archive is `dist/current-31b.zip`, SHA-256 `7ce9780988df8d4371e939e15e6095925e10caa16ef386ab253aef663b5fd943`. Package tests remain `16 passed`. This is a candidate improvement with no Kaggle score yet.
