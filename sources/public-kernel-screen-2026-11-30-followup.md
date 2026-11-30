# Public kernel screen — 2026-11-30 follow-up

The authenticated code listing added two entries that were pulled and inspected from the Gemma 4 Developer Agent competition. Neither clears the paired-evidence promotion gate.

## Allan Kipruto — Getting Started

Notebook: [allankipruto/getting-started-gemma-4-developer-agent](https://www.kaggle.com/code/allankipruto/getting-started-gemma-4-developer-agent)

- Source metadata declares an Nvidia L4 notebook with the competition wheelhouse and all four Gemma model inputs.
- The source contains a custom evaluator loop over IDs loaded from `metapro4.jsonl`, but the pulled output contains only the conversion log and no task-level results, summary, submission ID, or leaderboard score.
- This is a starter/evaluator notebook, not attributable competition evidence. Do not promote or submit it.

## Flexonafft — Budget-Aware Short-Prompt

Notebook: [flexonafft/gemma-4-budget-aware-short-prompt](https://www.kaggle.com/code/flexonafft/gemma-4-budget-aware-short-prompt)

- Output archive: `1,820` bytes, SHA-256 `319cc173f60cef05f4166a16031c1b749c72df3538367fa27cc9d1047f209eaf`.
- The notebook validates one agent, six tools, a 28-call/10-minute configuration, then explicitly reports that official model compilation and leaderboard scoring were not run.
- No evaluator matrix or submission ID maps to this archive. Its configuration is provenance only and does not replace V5/Patchsmith.

## Decision

Keep V5 submission `58729936` and Patchsmith submission `58883031` selected. The pulled files were removed from ignored scratch storage after this audit; no sibling competition folder was changed.

## Nthday — benchmark-nlp-lab-1

Notebook: [nthday/benchmark-nlp-lab-1](https://www.kaggle.com/code/nthday/benchmark-nlp-lab-1)

- Kernel status: `COMPLETE`; metadata uses an Nvidia L4 but no Gemma model source.
- The notebook is an OCR/image benchmark with CER/WER/token metrics and image outputs. It does not build or evaluate a Gemma coding agent, produce a competition submission, or expose a leaderboard score.
- This is unrelated benchmark activity and supplies no promotion evidence. Its ignored source/output pull was removed after inspection.
