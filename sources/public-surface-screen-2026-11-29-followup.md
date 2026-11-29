# Public Kaggle surface follow-up — 2026-11-29 21:49 UTC

## Terminal kernel recheck — 2026-11-29 23:03 UTC

The direct code-status check now reports Ziad's `fork-of-generation-all-shards-gpu` as `COMPLETE`. Its custom output resolves `6/16` attempts (`sk_a2` `4/8`, `sk_a2_B` `2/8`) on dev16 with concurrency `2`; no official competition score or submission ID appears. This changes only provenance, not the final selection.

## Authenticated surface recheck — 2026-11-29 22:36 UTC

The canonical [overview](https://www.kaggle.com/competitions/gemma-4-developer-agent), [data](https://www.kaggle.com/competitions/gemma-4-developer-agent/data), [code](https://www.kaggle.com/competitions/gemma-4-developer-agent/code), [models](https://www.kaggle.com/competitions/gemma-4-developer-agent/models), and [discussion](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion) surfaces were rechecked with the authenticated vendored CLI.

- **Overview/data:** the public archive contains `7,082` rows; `Accelra` is rank `2,111` at `0.18`, with public top `0.24`. The archive is `data/local/leaderboard-2026-11-29-2235utc/gemma-4-developer-agent.zip` (SHA-256 `9d728b4512d2c66595e583ba65d9ccd11b744f3af1f9018e2eab26ad37baea1e`).
- **Code:** the direct status check for Ziad Samer's `fork-of-generation-all-shards-gpu` remains `RUNNING`; output download is empty. This custom `skill_arms` experiment is still not competition-comparable evidence.
- **Models:** the current search returns FunctionGemma and Gemma/LoRA cards, including previously audited adapters, but no official score, submission ID, or paired repository-repair matrix.
- **Discussion:** the recent topic list contains the already audited queue, extension, timeout, checklist, byte-check, and harness threads; no organizer ruling changes the deadline, scorer, or selection policy.

Decision: retain V5 `58729936` and Patchsmith `58883031`; wait for authoritative kernel output or private-leaderboard results.

## Code-listing follow-up — 2026-11-29 22:16 UTC

The newest code entry is Evgen's gemma-4-httpx-19-24-24-24 at 22:08:51 UTC. Its output is the same 63da26ab... V24/P18 package already audited; the notebook adds a local CPU HTTPX import-path correction (19/24 empty control, 24/24 gold and preserved patches). It supplies no official evaluator result or submission ID, so it adds provenance only and does not change the V5/Patchsmith selection.

## Authenticated surface recheck — 2026-11-29 22:05 UTC

The canonical competition surfaces remain [overview](https://www.kaggle.com/competitions/gemma-4-developer-agent), [data](https://www.kaggle.com/competitions/gemma-4-developer-agent/data), [code](https://www.kaggle.com/competitions/gemma-4-developer-agent/code), [models](https://www.kaggle.com/competitions/gemma-4-developer-agent/models), and [discussion](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion).

- **Overview/data:** the public leaderboard archive now contains `7,081` rows; `Accelra` is rank `2,111` at `0.18`, and the public top remains `0.24`. The final deadline remains `2026-12-02 23:59 UTC`.
- **Code:** Ziad Samer's `fork-of-generation-all-shards-gpu` remains the newest active competition kernel at `21:53:11 UTC`; it is still `RUNNING` and has emitted no output files. Evgen's latest package-only rerun remains byte-identical to the prior audit.
- **Models:** the current `gemma-4` search returns generic Gemma cards and LoRA artifacts, but no competition submission ID, official score, or paired repository-repair matrix.
- **Discussion:** new queue, extension, timeout, checklist, byte-check, and harness-defect topics add context only; no organizer ruling changes the deadline or selection policy.

Decision: retain V5 `58729936` and Patchsmith `58883031`; wait for Ziad's authoritative kernel status/output rather than restarting it or submitting an unverified bundle.

## Code listing follow-up — 2026-11-29 21:48 UTC

Evgen's `rich_3894` entry moved to `21:47:36 UTC`, but the fresh source, conversion log, and V24/P18 archive are byte-identical to the prior pull. No score-bearing artifact or promotion signal appeared. The overview/data/models/discussion conclusions and selected V5/Patchsmith pair are unchanged.

## Authenticated surface recheck — 2026-11-29 21:39 UTC

The five requested surfaces remain the canonical [overview](https://www.kaggle.com/competitions/gemma-4-developer-agent), [data](https://www.kaggle.com/competitions/gemma-4-developer-agent/data), [code](https://www.kaggle.com/competitions/gemma-4-developer-agent/code), [models](https://www.kaggle.com/competitions/gemma-4-developer-agent/models), and [discussion](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion) pages.

- **Overview/data:** the authenticated competition listing reports `7,079` teams, user rank `2,111`, and the `2026-12-02 23:59 UTC` deadline. No rules or data-surface change was exposed by the CLI recheck.
- **Code:** the latest competition kernel remains Evgen's `rich_3894` entry at `21:25:28 UTC`; the pulled source/output hashes and package-only evidence are unchanged. See [`public-kernel-screen-2026-11-29-followup.md`](public-kernel-screen-2026-11-29-followup.md#latest-code-listing-recheck--2026-11-29-2139-utc).
- **Models:** a fresh global `models list --search gemma-4` query returned newer generic Gemma, LoRA, and unrelated model cards, including the already audited WSP adapter. None supplied a competition submission ID, official score, or paired repository-repair matrix. The model tab therefore adds no promotion signal.
- **Discussion:** the latest topic/message audit adds extension, timeout, and checklist threads with participant-only evidence; no organizer ruling changes the deadline, scoring, or selection policy. See [`public-discussion-followup-2026-11-29.md`](public-discussion-followup-2026-11-29.md#latest-authenticated-sdk-recheck--2026-11-29-2139-utc).

Decision: retain V5 `58729936` and Patchsmith `58883031` as the two selected submissions and wait for the private leaderboard.

# Public Kaggle surface follow-up — 2026-11-29 18:20 UTC

## Code-listing timestamp recheck — 2026-11-29 21:29 UTC

The code listing advanced Evgen's `rich_3894` entry to `21:25:28 UTC`, but the pulled source/output hashes exactly match the prior audit. The detailed evidence is in [`public-kernel-screen-2026-11-29-followup.md`](public-kernel-screen-2026-11-29-followup.md#code-listing-timestamp-recheck--2026-11-29-2129-utc); no new score-bearing artifact or promotion signal appeared.

## Latest code-listing recheck — 2026-11-29 20:59 UTC

The authenticated CLI listing now reports Evgen Dvorkin's `rich_3894` notebook at `20:52:37 UTC`, after the prior screen. Its fresh output is audited in [`public-kernel-screen-2026-11-29-followup.md`](public-kernel-screen-2026-11-29-followup.md#latest-code-listing-recheck--2026-11-29-2059-utc): the run verifies and packages V24/P18 but provides no official evaluator summary or leaderboard score. The model listing remains the same six public cards documented below; the canonical overview, data, code, models, and discussion links are unchanged.

This recheck adds provenance only. It does not change the V5/Patchsmith final-selection pair.

This follow-up rechecked the authenticated [code](https://www.kaggle.com/competitions/gemma-4-developer-agent/code) listing and pulled only public notebook source/output into ignored `data/local/research/public-kernel-screen-2026-11-29-followup/`. The canonical surfaces remain [overview](https://www.kaggle.com/competitions/gemma-4-developer-agent), [data](https://www.kaggle.com/competitions/gemma-4-developer-agent/data), [code](https://www.kaggle.com/competitions/gemma-4-developer-agent/code), [models](https://www.kaggle.com/competitions/gemma-4-developer-agent/models), and [discussion](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion).

## New or newly checked entries

| Public entry | Evidence | Decision |
|---|---|---|
| [Huy Pham — TPU v5e8 public benchmark](https://www.kaggle.com/code/huypt94/tpu-v5e8-public-benchmark) | `report.json` passes eight-device JAX identity/matmul/cumsum checks on TPU v5 lite. It does not load Gemma, run the official evaluator, or produce a competition score. | Runtime context only. |
| [XVM — linear merging diagnosis L4×4](https://www.kaggle.com/code/xvmhieu/linear-merging-diagnosis-l4x4) | Qwen2.5-3B multilingual LoRA/FLORES diagnosis with 31 adapters and a 481-run sweep. It is not the Gemma repository-repair evaluator or a scored competition bundle. | Unrelated workload; no promotion. |
| [Ranjeet — forty-call repair with edit LoRA](https://www.kaggle.com/code/ranjeet258/gemma-4-forty-call-repair-with-edit-lora) | Public output contains a 40-call, 8-minute Gemma 4 bundle with a rank-16 adapter; the notebook reports training loss and cites an upstream 0.22, but no scored submission ID or paired repository-task evaluation. Output ZIP SHA-256 `18D5E283824CEB2B85909EBDf100166B79D4AA4205AD85A78BAD9EAF1CC4E53`. | Interesting hypothesis, not decision-grade. |
| [Arsen — reproducible bundles and evidence audit](https://www.kaggle.com/code/arsen123/gemma-4-reproducible-bundles-and-evidence-audit) | Historical v31 public `0.18` and a local `24/50` vs `22/50` hybrid comparison; the hybrid submission was still pending in the notebook's dated evidence and has no verified score. | No promotion. |

## Decision

This screen adds provenance only. It does not change the model, prompt, task split, seed, budgets, or final-selection candidates. Keep scored V5 `58729936` and Patchsmith `58883031`; do not spend the remaining submission slot on an unverified bundle. Local paired results remain the gate, and the private leaderboard remains the final authority.
