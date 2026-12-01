# Omallo E4B model audit — 2026-12-01

The authenticated Kaggle Models API was checked at 2026-12-01 13:45 UTC for `omallo/gemma4-e4b-swe-agent-lora-from-31b`.

## Artifact

- Public model: [Gemma 4 E4B SWE-agent LoRA (from 31B)](https://www.kaggle.com/models/omallo/gemma4-e4b-swe-agent-lora-from-31b)
- Variation: `Transformers/peft-lora-scale-1`, version `1`
- Files: `README.md`, `adapter_config.json`, and `adapter_model.safetensors`
- Adapter size: `69,839,856` bytes
- Model-card license: Apache 2.0
- Companion training dataset: [gemma4-swe-agent-lora-distillation](https://www.kaggle.com/datasets/omallo/gemma4-swe-agent-lora-distillation), stated as CC BY 4.0 in the card

## Evidence limit

The card reports three-run means on held-out SWE-rebench, large repositories, and SWE-bench Verified. It does not provide an Accelra competition submission ID, an official competition evaluator matrix, or an attributable leaderboard score. Its training data includes 60 public competition-task trajectories, so a local public-pool comparison would not be independent promotion evidence.

The repository's existing E4B candidate evaluation is `0/9` on `dev-valid-9` (`evals/results/dev-valid-current-e4b-v10/`). The authenticated competition submission `58965387` is already recorded as `COMPLETE` at public `0.06`, with no private score exposed.

## Decision

Keep the 31B V5 submission `58729936` and Patchsmith submission `58883031` selected. Do not download new weights into Git, run a late unpaired experiment, or spend another submission slot on this model. Revisit only if a score-bearing, attributable result appears before final closure.

## Follow-up — 2026-12-01 14:07 UTC

The authenticated `team-submissions` endpoint identifies Omallo's public score-bearing submission as `57053661`, submitted `2026-10-10 22:23:01 UTC`, with public score `0.22`. Downloading that scored archive returns HTTP `403 Forbidden`, so the score cannot be hash-linked to the public model or any source ZIP.

The author's public notebook `omallo/reproduce-gemma-4-lora-distillation-paper` attaches only the paper-results dataset. Its metadata has empty `competition_sources` and `model_sources`; the notebook recomputes paper tables rather than the competition evaluator. This establishes a real public score lead, but not a reproducible competition configuration.

**Updated decision:** treat `57053661` / `0.22` as unverified source attribution. Keep V5 and Patchsmith selected, and do not spend the remaining upload slot on the Omallo adapter.
