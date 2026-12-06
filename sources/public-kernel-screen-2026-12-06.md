# Public kernel screen — 2026-12-06

## Contract-Guard v14

Authenticated Kaggle CLI found the exact-competition kernel `narenthirabalaji/gemma4-submission`, last run `2026-12-02 13:04 UTC`. Its discussion write-up reports a public score of `0.18`, but does not provide a submission ID or private score.

The downloaded output was kept under ignored `data/local/contract-guard-2026-12-06/`:

- archive SHA-256: `1c75934281f0bebc75ca0638e55e32da4b85021ca9ca97a10092d452e6be2b50`;
- package contains `agent.yaml`, `configs/sampling.yaml`, `eval_config.yaml`, and `prompts/system.md`;
- the kernel log says configuration checks passed and explicitly says official model compilation and leaderboard scoring were not run.

The prompt is an edit-first 28-call/8-minute workflow. Its operating rules overlap the current candidate's existing contract and patch-discipline safeguards, but the artifact has no attributable official score. It is therefore an unscored package lead, not a promotion candidate or path to a current rank change.

## Decision

Keep the downloaded files ignored and out of tracked submission source. Do not claim `0.18` as a Kaggle result and do not upload it after closure.

## GemmaGraph-Agent v6

The exact-competition kernel `jorgerome/gemmagraph-agent-v6` was last run on 2026-12-06 and remained `KernelWorkerStatus.QUEUED` across three status polls. Its logs and current output retrieval were empty; the output-file listing alone showed `main.py`, `main.pyc`, and an 848-byte `submission.zip`. No score or submission ID was exposed.

The pulled notebook was also screened statically. It references `DATASET_PATH` once without defining it, uses `Dict` and `List` annotations without a `typing` import, and declares `max_tool_calls: 36`. Those findings make the queued artifact unsuitable for promotion even before an official run result exists.

Decision: keep this source under ignored `data/local/gemmagraph-source-2026-12-06/`, do not copy its package into tracked code, and do not treat it as a score-bearing candidate.
