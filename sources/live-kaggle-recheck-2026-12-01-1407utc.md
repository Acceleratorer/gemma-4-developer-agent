# Live Kaggle recheck — 2026-12-01 14:07 UTC

Authenticated CLI checks were scoped only to `gemma-4-developer-agent`.

## Current competition state

- Public leaderboard export was refreshed at `14:07:22 UTC`; the previous full export had `7,163` rows, with Accelra at rank `2,131` and public score `0.18`. The public top remains `0.24`.
- The five Accelra submissions remain `COMPLETE`: E4B `58965387` (`0.06`), Patchsmith `58883031` (`0.17`), V5 `58729936` (`0.18`), Idris `58624160` (`0.10`), and reference `58527796` (`0.15`). Private scores are still blank.
- Quota is GPU `0.07h` remaining and TPU `20.00h` remaining; refresh is `2026-12-05 00:00 UTC`.
- The final deadline remains `2026-12-02 23:59 UTC`. Keep V5 `58729936` and Patchsmith `58883031` selected.

## Omallo lead attribution check

- `kaggle competitions team-submissions 16948844 --format json` returns the public score-bearing submission `57053661`, submitted `2026-10-10 22:23:01 UTC`, with public score `0.22`.
- `kaggle competitions submission-download 57053661` returns HTTP `403 Forbidden` for this authenticated account, so the scored archive cannot be hash-matched.
- Omallo's public notebook `omallo/reproduce-gemma-4-lora-distillation-paper` is a CPU paper-reproduction notebook. Its metadata has an attached dataset but no competition source and no model source; its cells reproduce paper tables and do not expose a competition evaluator run or submission configuration.
- The public model card remains a licensed rank-16 E4B adapter, but it does not map the adapter to submission `57053661` or provide a competition evaluator matrix. The existing repository E4B candidate is `0/9` locally and submission `58965387` is already `0.06` publicly.

**Decision:** record Omallo's `0.22` as a real public submission lead with an unverified source-to-archive mapping. It is not decision-grade for a late replacement upload. Do not spend the remaining slot or quota on it.

## Scope boundary

Sibling competition repositories and the separate Gemma paper competition remain read-only and untouched. Their inventory is in [`sibling-competition-scope-2026-12-01.md`](sibling-competition-scope-2026-12-01.md).
