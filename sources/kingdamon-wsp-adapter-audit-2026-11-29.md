# King-damon WSP adapter audit — 2026-11-29

Checked the public Kaggle model card, variation metadata, and downloaded files with the authenticated vendored Kaggle CLI at `2026-11-29 18:57 UTC`. The download is kept only under ignored `data/local/research/model-screen-2026-11-29-1857/`; no model weights or imported notebook source are committed.

## Card and artifact

- Model card: [Gemma 4 Dev Agent WSP Policy Adapter](https://www.kaggle.com/models/kingdamon/gemma-4-dev-agent-policy).
- Variation inspected: `PyTorch/wsp-neural-policy-r32`, version `1`, Apache-2.0 metadata.
- Kaggle variation metadata reports `189,015,903` bytes. The downloaded `adapter_model.safetensors` SHA-256 is `ba542525446c539d5f6110d80977ce7d373e658635ad93d18383485a1ff55aeb`; `adapter_config.json` SHA-256 is `00c74d60877112445c8ba0121b855f0874b5f2b56bee9069fcfc921bbdec50ae`.
- The adapter is PEFT LoRA with rank `32`, alpha `32`, dropout `0.0`, base model `google/gemma-4-31b-it-qat-w4a16-ct`, and target modules `down_proj`, `k_proj`, `o_proj`, `q_proj`, and `v_proj` on layers `20` through `59`.
- The model-level card describes a neural policy adapter with SVD Wiener noise shrinkage. The card's reported held-out loss change (`0.0230` to `0.0123`) and `197` resolved repair trajectories are author claims; they are not a Kaggle score or a paired repository-task evaluation.

## Compatibility screen

The adapter targets the same 31B QAT base family as the current V5 and Patchsmith bundles, but its card does not provide a competition submission ID, scorer result, task IDs, prompt/config hash, or an independent held-out resolve matrix. It also does not establish that its policy-training format is behaviorally compatible with our current four-file runtime package. A static V5-plus-adapter archive was buildable (`data/local/research/model-screen-2026-11-29-1857/kingdamon-r32-submission.zip`, SHA-256 `ca9cdb5315bd585bc14d95a8311fa86357a708f8c9ed907a6e16f785101e977a`), but no inference was run.

Because five public submissions are already recorded, the remaining GPU budget is reserved for the final-selection evidence, and this adapter has no paired evaluation, this model is research-only. Do not replace V5 or Patchsmith, and do not submit the static archive. A future trial would need a fixed-seed paired 53-task/18-task evaluation, scorer-compatible serving, and a license/attribution check before promotion.

## Decision

Keep V5 (`58729936`) and Patchsmith (`58883031`) as the two final-selection candidates. Their paired local results are V5 `20/53` core and `9/18` holdout versus Patchsmith `18/53` core and `10/18` holdout. The WSP adapter adds no decision-grade evidence.
