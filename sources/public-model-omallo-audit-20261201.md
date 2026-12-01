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
