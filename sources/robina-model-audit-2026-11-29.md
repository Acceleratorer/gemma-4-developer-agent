# Robina adapter audit — 2026-11-29 23:49 UTC

The authenticated Kaggle model API was used to inspect the two public Robina Mirbahar cards that appear in searches for `SWE agent` and `Gemma 4 31B`:

- [CCR Loop-Breaker Adapter & Agent Config](https://www.kaggle.com/models/robinamirbahar/gemma-4-ccr-loop-breaker)
- [Gemma 4 31B Loop-Breaker & Code-Graph LoRA](https://www.kaggle.com/models/robinamirbahar/gemma-4-31b-loop-breaker-lora)

## Card claims and compatibility

The CCR card reports `18/25` (`72%`) on its TRAP-25 benchmark and contrasts that with `7/25` standard ReAct. The Loop-Breaker card describes graph navigation and loop recovery, but neither card provides a competition submission ID, official evaluator matrix, or public/private leaderboard score. The linked verification material uses a synthetic trap benchmark, so those numbers are not competition evidence.

Both model versions are Apache-2.0 and declare `gemma-4-31b-it-qat-w4a16-ct` as the base. Their downloaded archives and extracted files are preserved under ignored `data/local/research/robina-model-audit-20261129/`.

## Downloaded artifact evidence

The CCR `v1-w4a16-lora` and Loop-Breaker `v1-main-and-tool-lora` archives contain the same adapter bytes:

| File | Size | SHA-256 |
| --- | ---: | --- |
| `adapter_config.json` | 664 | `75A46DA2DB7F3C70442E5C728F64059AFF52CF64174CEE7AEB3A4EC37F6E78FB` |
| `adapter_model.safetensors` | 217,672 | `DCBEDD989AF34F5201A39606E0BD4014D351A29162DD96DA418782CBBE487AD9` |

The same hashes occur for the CCR root adapter and for both Loop-Breaker `adapters/main_lora/` and `adapters/tool_lora/` files. The Safetensors header contains exactly four tensors, all in layer `0`:

- `self_attn.o_proj`: LoRA A `[4, 8192]`, LoRA B `[5376, 4]`;
- `self_attn.q_proj`: LoRA A `[4, 5376]`, LoRA B `[8192, 4]`;
- dtype `BF16`, rank `4`, `lora_alpha: 8`, target modules `q_proj` and `o_proj`.

This is a small first-layer adapter, not a demonstrated replacement for the current full 31B agent package. The identical main/tool payloads also mean the two cards do not supply independent adapter arms for a paired comparison.

## Decision

Do not spend the remaining submission slot or scarce GPU budget on these cards. Their benchmark claim is not a competition score, the payloads are identical, and no paired repository-repair evaluation exists. Keep V5 `58729936` and Patchsmith `58883031` selected.
