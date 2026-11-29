# Public Kaggle code screen — 2026-11-29

Checked the authenticated competition code listing at `2026-11-29 16:47 UTC`. The canonical surfaces remain [overview](https://www.kaggle.com/competitions/gemma-4-developer-agent), [data](https://www.kaggle.com/competitions/gemma-4-developer-agent/data), [code](https://www.kaggle.com/competitions/gemma-4-developer-agent/code), [models](https://www.kaggle.com/competitions/gemma-4-developer-agent/models), and [discussion](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion). Pulled source and outputs are under ignored `data/local/research/public-kernel-screen-2026-11-29/`; no public notebook was executed locally.

## Relevant new entries

| Notebook | Latest run | Evidence | Decision |
|---|---:|---|---|
| [Evgen Dvorkin — rich_3894](https://www.kaggle.com/code/evgendvorkin/gemma-4-rich-3894-41-42-42-42) | 2026-11-29 13:35 UTC | One local `rich_3894` episode reports `41/42 → 42/42`; the notebook says its latest public score is `0.17`. The pulled `submission.zip` is V24/P18 and has SHA-256 `63da26ab6658e95e1d839565a05734e2979342b2e9c9cd891138096a6366181f`. Notebook SHA-256 `45DB6DFA862B06B249523A0C6E83D49B4AE5F6B01DE605D163EA3FFC2DB0C94`. | No new score or transferable improvement. |
| [Nusrati — SWEKit GPU dev](https://www.kaggle.com/code/nusrati/gemma4-swekit-gpu-dev) | 2026-11-29 09:57 UTC | Completed CPU/GPU development notebook. Its latest local Patchsmith run is `37/68` on a 68-task panel; the bundled runtime text is line-ending-normalized equivalent to our Patchsmith exp021 files, not a new agent design or verified leaderboard draw. Notebook SHA-256 `9C0F423DD7D8B7353B9C0B3C61B9D1CE74BA34115E5661416FF1158B400ED91B`. | Keep our paired 53/18 evidence as the gate; no promotion. |
| [Yusuke Togashi — gold-patch check](https://www.kaggle.com/code/yusuketogashi/gemma4-gold-patch-check-plain-vs-envfix) | 2026-11-29 | CPU environment audit reports `74/129` plain gold passes, `105/129` after offline test dependencies, and `114/129` after the `src/` path fix. It is evaluator methodology, not an agent score. Notebook SHA-256 `C289F1833B3631D01B03F55584A4658C1F547E588E8346086FE5E7C0DD195D7C`. | Use as local-harness context only. |
| [Sankalp Thakur — setting-change analysis](https://www.kaggle.com/code/sankalpsthakur/gemma-4-agent-a-setting-change-looks-like-a-rerun) | 2026-11-25 17:58 UTC | Paired analysis of `582` runs and `35` scored draws. A `timeout 20` prefix prevented one observed hang, but the paired count was not statistically distinguishable from rerun noise. Notebook SHA-256 `F94E0AFF399BF19CECC344288F584DA942C2042F7FE205E87D0FFAC88D4BBB7E`. | Interesting hypothesis; insufficient basis for a final submission change. |

## Package-only or non-promotion entries

- [Narenthira Balaji — Gemma4 submission](https://www.kaggle.com/code/narenthirabalaji/gemma4-submission) completes package creation but explicitly says official model compilation and leaderboard scoring were not run.
- [Rasrobo — Build Block 1](https://www.kaggle.com/code/rasrobo/gemma-4-developer-agent-build-block-1) builds a 4B package and does not provide a comparable 31B score.
- [Dan Lab](https://www.kaggle.com/code/danlabagi/gemma-4-swe-agent-experiment-log-dan-lab) is an experiment-log notebook without a new scored bundle.
- [Pajak Chaithongchai](https://www.kaggle.com/code/pajakchaithongchai/gemma-4-developer-agent-competition) is `ERROR`.

## Decision

This screen adds provenance only. It does not change the candidate, task split, seed, model, prompt, budgets, or submission selection. Keep scored submissions `58729936` (V5, public `0.18`) and `58883031` (Patchsmith, public `0.17`) for the final-selection slots. Do not spend the remaining daily submission slot on an unverified package. The private leaderboard remains the only source for final rank.

The companion [discussion follow-up](public-discussion-followup-2026-11-29.md) records the current noise and harness hypotheses without promoting any of them.
