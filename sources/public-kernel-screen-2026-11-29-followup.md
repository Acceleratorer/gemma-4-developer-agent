# Public Kaggle kernel follow-up — 2026-11-29 21:49 UTC

## Ryan small-model leaderboard refresh — 2026-11-29 23:54 UTC

The newest code listing entry, [Ryan Holbrook's small-model leaderboard](https://www.kaggle.com/code/ryanholbrook/gemma-4-developer-agent-small-model-leaderboard), completed with no accelerator. The pulled output is preserved under ignored `data/local/research/ryan-small-leaderboard-output-20261129/` and the source under `data/local/research/ryan-small-leaderboard-source-20261129/`.

Evidence:

- kernel status: `KernelWorkerStatus.COMPLETE`;
- source notebook: `6,232` bytes, SHA-256 `F2FEB34CB3C9D50AD3683524A5CE10A80098B7F617EBB108D96236CA785AF917`;
- output `leaderboard.csv`: `1,650` small-model rows, `35,995` bytes, SHA-256 `F4CBCE7C07C91D96E2FF6ED3439CF58048E199BF7C000448F04F11C185E9E2AF`;
- the output lists `Accelra` at small-model rank `702` with public score `0.06`; the top small-model score is `0.12`;
- the notebook only reads Ryan's attached small-model dataset and writes the CSV. It does not run the agent, evaluate a package, or create a submission ID.

This is an official small-model leaderboard refresh, not a new candidate. The selected V5/Patchsmith pair remains the correct overall final selection; the E4B `0.06` submission is far below the small-model top and is not selected.

## harigov63/notebook-agent-ipynb — 2026-11-29 23:04 UTC

The newest competition code listing entry, [harigov63/notebook-agent-ipynb](https://www.kaggle.com/code/harigov63/notebook-agent-ipynb), was pulled after its `23:04:47 UTC` run. Kaggle reports `KernelWorkerStatus.ERROR`.

Evidence is preserved under ignored `data/local/research/harigov-notebook-agent-source-20261129/` and `data/local/research/harigov-notebook-agent-output-20261129/`:

- notebook source: `7,418` bytes, SHA-256 `888D228D19EC64204C2588BEA253FEC7890E6472E18EF2A5894F4BB308E7BDB1`;
- output log: `104,737` bytes, SHA-256 `896355ED61689DE7BFAC653174A38093F7E5F9C58A48B2FE6BFF0731100F6FBA`;
- `submission.csv`: one fallback row `dummy_1`, `64` bytes, SHA-256 `9A9A18BE767ED3FDA5F77B2BC6F751EEC154F4E8DB5311AEF64D4244ECEE2612`;
- kernel metadata has no GPU or TPU and the notebook uses the competition sample files only.

The notebook's code explicitly labels its model loop and graph traversal as placeholders, emits a mock patch, and writes a dummy submission when `test.csv` is absent. It contains no official evaluator summary, task matrix, submission ID, or leaderboard score. This is a starter notebook that failed; it is not a promotion candidate. Keep V5 `58729936` and Patchsmith `58883031` selected.

## Terminal run audit — 2026-11-29 23:03 UTC

The exact handle [Ziad Samer's `fork-of-generation-all-shards-gpu`](https://www.kaggle.com/code/ziadsamer/fork-of-generation-all-shards-gpu) reached `KernelWorkerStatus.COMPLETE`. I pulled 68 output files into ignored `data/local/research/ziad-arms-again-20261129-2153/output-terminal-check/`.

Evidence:

- source notebook: `227,621` bytes, SHA-256 `272bf76252ab20da1f133a557f5356cf5921b03e52104f89f760ba76276d5179`;
- terminal log: `69,020` bytes, SHA-256 `c4df6cf3d8d2a2507f75679b1ce9abdce9a99a05e1b723f28bead6ed697b7559`;
- `results/gen_per_task.jsonl`: `16` rows, SHA-256 `584eb3d85150496017bd062af7f58d6c5c7e2ebdde0161aa51a3f181fbc93ce3`;
- `results/digest.jsonl`: `16` digest rows, SHA-256 `393d234003d87fbdc3916617fa6520a284543811167b0824769246e1de75e613`;
- `results/phases.json`: one phase, concurrency `2`, `16` attempts, `0.96` hours, `6` resolved;
- arm totals: `sk_a2` (base, no adapter) `4/8`; `sk_a2_B` (rank-16 `ob` adapter) `2/8`; the terminal report is `6/16`.

This remains custom `skill_arms` evidence: eight `dev16` tasks, two concurrent agents, 15-minute generation-cell cap, and a custom `sk_a2` protocol. It has no official competition evaluator matrix, submission ID, or leaderboard score. The adapter arm is weaker than the base arm (`2/8` versus `4/8`), so it supplies no promotion signal. Keep V5 `58729936` and Patchsmith `58883031`; do not submit or retune from this run.

## Active kernel poll — 2026-11-29 22:36 UTC

The exact handle [Ziad Samer's `fork-of-generation-all-shards-gpu`](https://www.kaggle.com/code/ziadsamer/fork-of-generation-all-shards-gpu) still reports `KernelWorkerStatus.RUNNING`. A fresh `kaggle kernels output` pull returned no files. The ignored research directory therefore still contains only the `227,621`-byte source notebook.

This is a custom `skill_arms` / `sk_a2` experiment with concurrency `2` and a dev16-style task set, while the competition scorer uses one agent and a different task protocol. Even if it completes, inspect its artifacts for comparability before considering promotion. Do not restart the active handle.

## New kernel audit — 2026-11-29 22:16 UTC

The code listing added [Evgen Dvorkin's gemma-4-httpx-19-24-24-24](https://www.kaggle.com/code/evgendvorkin/gemma-4-httpx-19-24-24-24), run at 22:08:51 UTC. Kaggle reports KernelWorkerStatus.COMPLETE. I pulled the source and output into ignored data/local/research/evgen-httpx-20261129-2208/.

Evidence:

- notebook: 690,656 bytes, SHA-256 8be93a0c9bf23ae1bbd94e64ad43270c4e3ee7ebaa6addbb7640bf86a1ad996d;
- conversion log: 3,346 bytes, SHA-256 b682e5b0754860e295ed7fe94ea26a757d204e11c659b25dd19f0303ba37d652;
- submission.zip: 197,920 bytes, SHA-256 63da26ab6658e95e1d839565a05734e2979342b2e9c9cd891138096a6366181f, byte-identical to Evgen's earlier V24/P18 package;
- the notebook's new HTTPX section reports a local CPU re-validation of two preserved patches at 24/24, with an empty control at 19/24 and a gold control at 24/24, after correcting a local src/ import-path issue;
- the notebook labels 0.17 as the author's latest reported public score and explicitly says the executable package remains the V24/P18 reproduction.

The run contains no official competition evaluator summary, task matrix, submission ID, or independently attributable score. The HTTPX result is a local environment correction and provenance study, not a new competition candidate. Keep V5 58729936 and Patchsmith 58883031 selected.

## Active kernel poll — 2026-11-29 22:05 UTC

The authenticated CLI still reports [Ziad Samer's `fork-of-generation-all-shards-gpu`](https://www.kaggle.com/code/ziadsamer/fork-of-generation-all-shards-gpu) as `KernelWorkerStatus.RUNNING`. A fresh output pull produced no result files; the ignored research directory currently contains only the `227,621`-byte source notebook. The source remains the `skill_arms` / `sk_a2` experiment described below, using a custom eight-task dev16-style set and concurrency `2`, so even a future completion would need a separate comparability audit before promotion.

Do not restart this kernel while its authoritative handle is active. Until a terminal status and score-bearing artifact appear, it supplies no promotion evidence and the V5/Patchsmith pair remains unchanged.

## Latest code-listing recheck — 2026-11-29 21:48 UTC

The authenticated listing advanced [Evgen Dvorkin's `rich_3894` notebook](https://www.kaggle.com/code/evgendvorkin/gemma-4-rich-3894-41-42-42-42) to `21:47:36 UTC`. I pulled the source and output into ignored `data/local/research/evgen-rich-20261129-2147/` and compared all three artifacts with the prior `21:25 UTC` pull:

- notebook: `681,984` bytes, SHA-256 `45DB6DFA862B06B249523A0C6E83D49B4AE5F6B01DE605D163EA3FFC2DB0C94`;
- conversion log: `3,359` bytes, SHA-256 `6BCF7CC5D13E9BF9AE7DE9D0B9D3AD9093662279F5DDACA0D603F9AEEA78B30A`;
- V24/P18 `submission.zip`: `197,920` bytes, SHA-256 `63DA26AB6658E95E1D839565A05734E2979342B2E9C9CD891138096A6366181F`.

All hashes and sizes are unchanged. The output remains a package and conversion log only: no official evaluator summary, task matrix, submission ID, or leaderboard score appeared. Keep V5 `58729936` and Patchsmith `58883031` selected.

## Latest code-listing recheck — 2026-11-29 21:39 UTC

The authenticated competition code listing still places [Evgen Dvorkin's `rich_3894` notebook](https://www.kaggle.com/code/evgendvorkin/gemma-4-rich-3894-41-42-42-42) at a `21:25:28 UTC` run. The source, conversion log, and V24/P18 archive hashes remain byte-identical to the `20:52 UTC` and `21:29 UTC` audits. No new evaluator summary, task matrix, submission ID, or leaderboard score appeared. The Dheeraj package-only screen and all other previously audited entries are unchanged.

Decision: this is an unchanged listing/provenance screen. Keep the explicitly selected V5 `58729936` and Patchsmith `58883031`; no public bundle clears the paired-evidence gate.

# Public Kaggle kernel follow-up — 2026-11-29 20:34 UTC

## Code-listing timestamp recheck — 2026-11-29 21:29 UTC

The authenticated listing advanced Evgen Dvorkin's `rich_3894` notebook to `21:25:28 UTC`. I pulled the source and output into ignored `data/local/research/evgen-rich-20261129-2125/`. The source, log, and archive hashes are byte-identical to the `20:52 UTC` screen: source `45DB6DFA862B06B249523A0C6E83D49B4AE5F6B01DE605D163EA3FFC2DB0C94`, log `6BCF7CC5D13E9BF9AE7DE9D0B9D3AD9093662279F5DDACA0D603F9AEEA78B30A`, and ZIP `63DA26AB6658E95E1D839565A05734E2979342B2E9C9CD891138096A6366181F` (`197,920` bytes).

The pulled output still contains only the V24/P18 package and the conversion log. The listing timestamp changed, but the evidence did not: there is no evaluator summary, task matrix, submission ID, or leaderboard score. This is not a new promotion candidate.

## Latest code listing recheck — 2026-11-29 20:59 UTC

The authenticated code listing now shows [Evgen Dvorkin's `rich_3894` notebook](https://www.kaggle.com/code/evgendvorkin/gemma-4-rich-3894-41-42-42-42) with a fresh run at `20:52:37 UTC`. I pulled the source and output into ignored `data/local/research/evgen-rich-20261129-2052/` and checked the kernel status with the vendored CLI.

## Evidence

- Kernel status is `COMPLETE`.
- The notebook source SHA-256 is `45DB6DFA862B06B249523A0C6E83D49B4AE5F6B01DE605D163EA3FFC2DB0C94`.
- The output contains `submission.zip` only plus the conversion log. The archive is `197,920` bytes with SHA-256 `63DA26AB6658E95E1D839565A05734E2979342B2E9C9CD891138096A6366181F`.
- The log reports `V24 / P18 | 28 agent files verified` and a local `rich_3894` control narrative of `41/42 → 42/42`; it contains no official evaluator summary, task matrix, submission ID, or leaderboard score.
- The archive is the V24/P18 package described in the notebook, with the stated MIT attribution. Its local control result is not independent competition evidence.

## Decision

The fresh run is a package/conversion rerun, not a new scored candidate. Keep the explicitly selected V5 `58729936` and Patchsmith `58883031`; do not spend a submission slot on this package.

The authenticated code listing added [Dheeraj Piduru's `what-moved-the-score-and-what-didn-t-e4b-31b`](https://www.kaggle.com/code/dheerajpiduru/what-moved-the-score-and-what-didn-t-e4b-31b), last run at `2026-11-29 18:23 UTC`. The pulled output is preserved under ignored `data/local/research/dheeraj-score-postmortem-2026-11-29/`.

## Evidence

- Kernel status is `COMPLETE`.
- Output contains only a package and conversion log: `submission.zip` is 7,127 bytes with SHA-256 `445EFB001BDEB88393994D1B4EFB17CBB2DCC83CCEA07BF6D0C2EED52370909C`.
- The archive has the expected root `agent.yaml`, `eval_config.yaml`, `configs/sampling.yaml`, and `prompts/system.md`; it contains no `dev-eval-*.json`, task summary, or score-bearing artifact.
- The four runtime files' text matches `module/agents/budget-aware-v2-no-graph-v1/` after normalizing CRLF/LF line endings. This does not establish byte-for-byte archive equivalence. It uses the 31B model, temperature `0.2`, top-p `0.95`, `max_output_tokens: 8192`, thinking budget `4096`, and the existing `28`-call/`8`-minute evaluator budget with graph tools omitted.

## Decision

This is a package/provenance update, not a new competition result or an independent reproduction. It adds no promotion evidence for the deferred no-graph candidate. Keep the explicitly selected V5 `58729936` and Patchsmith `58883031`; do not spend a submission slot on this package.
