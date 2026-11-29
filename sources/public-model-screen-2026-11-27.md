# Public model screen — 2026-11-27

Checked Kaggle model listings and model-card metadata with the Kaggle CLI at 2026-11-26 17:31 UTC / 2026-11-27 00:31 Vietnam time, then rechecked the 31B mirror metadata at 23:55 UTC. This was a metadata and evidence screen only; no model weights were downloaded or loaded. Local metadata and the related notebook output are under ignored `data/local/research/public-model-screen-2026-11-27/`.

## Candidate cards

| Model | Kaggle metadata | Evidence and limitation |
|---|---|---|
| [Scott Weeden — Gemma 4 31B SWE Tool-Use LoRA](https://www.kaggle.com/models/scottweeden/gemma-4-31b-swe-tool-use-lora) | Transformers `main-lora`, v2; rank 16; 244,982,949 bytes (234 MiB); Apache 2.0. The card describes 83 assistant-turn samples from 22 resolved A1 runs on 14 of 81 public repo-train tasks. | The model card says its Rich-fold resolve-rate comparison was pending because of GPU quota. It gives no competition score or completed held-out resolve result. Its training distribution includes A1's prompt and graph-tool policy, so compatibility with our current prompt needs a controlled test. |
| [King-damon — Gemma 4 Dev Agent WSP Policy Adapter](https://www.kaggle.com/models/kingdamon/gemma-4-dev-agent-policy) | Two Apache 2.0 variations: a 75,691,975-byte PyTorch `.pt` policy checkpoint; and a 189,015,903-byte rank-32 PEFT LoRA. | The `.pt` card describes serialized-state/action-embedding inputs and action logits, not a drop-in `main_lora`. The rank-32 card claims lower held-out cross-repository token loss (0.0230 → 0.0123) on its own setup, but reports no resolved-task rate or Kaggle score. Confirm the scorer's rank support and prompt compatibility before any trial. |
| [Robina Mirbahar — Gemma 4 31B Loop-Breaker & Code-Graph LoRA](https://www.kaggle.com/models/robinamirbahar/gemma-4-31b-loop-breaker-lora) | Transformers `v1-main-and-tool-lora`; rank 4; 655,008 bytes; Apache 2.0. The card describes separate main/tool adapters for a graph-enabled agent. | Its [G-CCR & Trap-25 verification kernel](https://www.kaggle.com/code/robinamirbahar/gemma-4-loop-breaker-g-ccr-trap-25-verification) reports 24/25 for its adaptive arm, but the notebook sets `BACKEND = 'markov-theory'`: a zero-GPU analytical simulation, not live Gemma inference. The code generates 25 synthetic trap tasks rather than evaluating the competition's task set. Its ZIP contains four config/skill files and omits the model-card adapter weights. The reported 24/25 is not a Kaggle score or agent-evaluation result. |
| [Omallo — Gemma 4 E4B SWE-agent LoRA](https://www.kaggle.com/models/omallo/gemma4-e4b-swe-agent-lora-from-31b) | Transformers `peft-lora-scale-1`, v1; rank 16; 69,839,856-byte adapter; Apache 2.0. Its companion [distillation dataset](https://www.kaggle.com/datasets/omallo/gemma4-swe-agent-lora-distillation) is CC BY 4.0. | The author reports three-run means of 19.7/47 on held-out SWE-rebench, 12.7/49 on large repositories, and 10.3/50 on SWE-bench Verified; plain E4B scored 9.7/47, 8.3/49, and 11.3/50. The adapter was trained on 60 public competition-task trajectories, so our local public-pool scores are not independent evidence. The exact candidate was submitted for the Kaggle hidden-test trial; see follow-up below. |
| [Thomas Plocher — Gemma 4 31B W4A16 CT mirror](https://www.kaggle.com/models/thomasplocher/gemma-4-31b-w4a16-ct-mirror) | Transformers `gemma-4-31b-it-qat-w4a16-ct`, v1; 23,297,606,228 bytes (about 21.7 GiB); Apache 2.0 per Kaggle metadata. | The card describes an offline Kaggle mirror of Google's QAT checkpoint with no weight changes and reports SHA-256 `1b9b1d622a93f02c0d33f98e502f233b5d707443af6ddc464ed0bf5498506c20`. We did not download or independently verify the weights. It is a base-model mirror, not an agent adapter, and gives no evaluation or competition score. The staged kernels already use the official competition model source. |

## Decision

The Omallo E4B adapter is a separate small-model candidate, not a replacement for the 31B V5 track. Its author-reported results justify an official public-score trial, but are not an independent reproduction. Kaggle staff announced support for E4B and the other smaller Gemma 4 variants in [discussion 748287](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/748287). Submission `58965387` was accepted on 2026-11-26 20:45 UTC and remained pending on the immediate status check, with no score. Use its public score as the first promotion check and the private leaderboard for final placement; do not count local public-pool runs as independent evidence because the adapter used 60 public competition-task trajectories. Keep the staged paired V5/Patchsmith core and holdout as the primary 31B comparison.

## Follow-up — 2026-11-26 20:46 UTC

- Downloaded model version 1 to ignored `data/local/`; the local adapter is 69,839,856 bytes with SHA-256 `E7D5F6AFED8F5A6C2E3B031646D95ACCD94749289366696039F4641BAB396015`. Git excludes the weight file; the submission ZIP includes it.
- Candidate files are in `module/agents/e4b-31b-distilled-lora-v1/`. The exact ZIP `dist/e4b-31b-distilled-lora-v1/submission.zip` has SHA-256 `ae05e99dfd8acd05d18706236d3263867df1123dfc5c66d74896c55cd3981cf8`, nine files, and 69,858,174 unpacked bytes. The ZIP passed CRC and source-content validation.
- Before upload, `py -3.12 -m unittest tests.test_submission_package` passed all five tests; the exact archive was then built with `module/build_submission.py` and passed its source-content and CRC checks.
- Kaggle accepted submission `58965387` at 20:45:23 UTC; the CLI reported `PENDING`, with no public or private score. The runtime-config hash and exact source file list are recorded in [`log/experiment-log.csv`](../log/experiment-log.csv).

## Serving risk check — 2026-11-26 21:39 UTC

The [Kaggle LoRA serving discussion](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/749191) reports failures on the 31B QAT model with vLLM 0.19.1 on four L4 GPUs when LoRA is enabled and `VLLM_MEMORY_PROFILER_ESTIMATE_CUDAGRAPHS` is unset. A follow-up rank sweep reports that both a 58 MiB rank-4 adapter and a 1 MiB single-layer rank-4 adapter OOM during sampler warm-up under that setup. The thread attributes this to CUDA-graph memory not being included in the KV budget, so adapter size alone does not avoid the reported startup failure.

The author reports three fixes that started the same rank-16 adapter: setting `VLLM_MEMORY_PROFILER_ESTIMATE_CUDAGRAPHS=1`, setting `cudagraph_specialize_lora` to `false`, or lowering `--max-num-seqs` to 64. A separate reply by participant Cam-Mark says the Getting Started notebook sets the environment variable to `1` and reports successful adapters up to rank 64; that reply is not from Kaggle staff and does not establish the scoring service's configuration. Kaggle Staff member Ryan Holbrook separately reports a scorer-side 57 MB rank-16 adapter timing out after more than 12 hours, but the discussion does not confirm the cause or the scorer's environment.

This remains a conditional risk for our 69.8 MB rank-16 E4B adapter, not evidence that it failed. The live CLI check at 21:39 still reports submission `58965387` as `PENDING`, with no public or private score. Wait for that scorer result before drawing a candidate-specific conclusion; do not infer the E4B scorer's environment from the 31B reports.

## Recheck — 2026-11-27 10:25 UTC

The Kaggle Models search still returns the same six cards listed above; no new competition-agent model card changed the candidate screen. Ayush Barai's new 31B LoRA artifact appears as output from a public notebook rather than a Models-tab entry. Its provenance and evidence limits are recorded in the [latest kernel screen](public-kernel-screen-2026-11-27.md).

## Recheck — 2026-11-27 14:29 UTC

Fresh Kaggle CLI searches for `Gemma 4` and `SWE` show no newly evaluated repo-repair candidate. The latest relevant listings remain the already-screened King-damon policy adapter, Scott Weeden's 31B tool-use LoRA, and Omallo's E4B SWE-agent LoRA; their evidence limits above are unchanged. A newer [Gemma 4 E2B QLoRA listing](https://www.kaggle.com/models/langzhelu/cs682-gemma4-e2b-distill) describes BFCL tool-calling work, not repository repair, and adds no comparable task result. A byte-level audit of Robina's CCR and Loop-Breaker cards found that their main/tool payloads are identical `217,672`-byte rank-4 adapters targeting only layer 0; the reported TRAP-25 result is synthetic benchmark evidence, not a competition score. See [`robina-model-audit-2026-11-29.md`](robina-model-audit-2026-11-29.md). No model or candidate change is indicated.

## Follow-up — checked 2026-11-27 15:32 UTC

A broader Kaggle Models search surfaced three PyTorch adapters by Penguin titled `adaption_gemma_native_sft_pilot_16992`. Kaggle metadata describes each only as a LoRA fine-tuned from `google/gemma-4-31B-it`; the model-level description provides no repository-repair evaluation or competition score:

| Kaggle model | Updated | Uncompressed size | License metadata |
|---|---:|---:|---|
| [Adapter 791875](https://www.kaggle.com/models/penguin069/adaption-gemm-d4ffef64-9bcf-42c3-b4a5-9c02052a8d10) | 2026-11-19 | 76,176,037 bytes | Other (specified in description) |
| [Adapter 790836](https://www.kaggle.com/models/penguin069/adaption-gemm-5ca52f61-451c-4918-95f2-23bacdce971d) | 2026-11-17 | 1,012,350,521 bytes | Other (specified in description) |
| [Adapter 790417](https://www.kaggle.com/models/penguin069/adaption-gemm-61204ffd-8898-4ee6-93e9-0add01cfd750) | 2026-11-16 | 76,182,137 bytes | Other (specified in description) |

The model-instance file-list endpoint returned 404 for the first two cards, so their file contents and license detail were not independently inspected; no weights were downloaded. These cards do not currently provide a verified or clearly licensed competition candidate. Keep the staged 31B comparison unchanged.
