# Public kernel audit — Evgen HTTPX rerun — 2026-11-30

This is a provenance-only audit of [evgendvorkin/gemma-4-httpx-19-24-24-24](https://www.kaggle.com/code/evgendvorkin/gemma-4-httpx-19-24-24-24) from the Gemma 4 Developer Agent code listing.

## Evidence

- Kernel status: `COMPLETE`; listed run: `2026-11-30 08:14 UTC`.
- Pulled source notebook: `data/local/research/evgen-httpx-20261130/gemma-4-httpx-19-24-24-24.ipynb`.
- Source notebook SHA-256: `8be93a0c9bf23ae1bbd94e64ad43270c4e3ee7ebaa6addbb7640bf86a1ad996d`.
- Pulled output: package plus conversion log only; no evaluator matrix, task-level result, submission ID, or attributable leaderboard score.
- `submission.zip` is `197,920` bytes with SHA-256 `63da26ab6658e95e1d839565a05734e2979342b2e9c9cd891138096a6366181f`.
- The archive contains the same V24/P18 repository-tools package already screened in the prior Evgen audit. Its log reports a local CPU HTTPX revalidation (`19/24` to `24/24`), which is not competition evidence.

## Decision

Do not promote, submit, or use this rerun for tuning. Keep V5 submission `58729936` and Patchsmith submission `58883031` selected. The pulled notebook and output were removed from ignored scratch storage after the hashes and decision were recorded; no source or sibling competition folder was changed.
