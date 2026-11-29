# Public Kaggle kernel follow-up — 2026-11-29 20:34 UTC

The authenticated code listing added [Dheeraj Piduru's `what-moved-the-score-and-what-didn-t-e4b-31b`](https://www.kaggle.com/code/dheerajpiduru/what-moved-the-score-and-what-didn-t-e4b-31b), last run at `2026-11-29 18:23 UTC`. The pulled output is preserved under ignored `data/local/research/dheeraj-score-postmortem-2026-11-29/`.

## Evidence

- Kernel status is `COMPLETE`.
- Output contains only a package and conversion log: `submission.zip` is 7,127 bytes with SHA-256 `445EFB001BDEB88393994D1B4EFB17CBB2DCC83CCEA07BF6D0C2EED52370909C`.
- The archive has the expected root `agent.yaml`, `eval_config.yaml`, `configs/sampling.yaml`, and `prompts/system.md`; it contains no `dev-eval-*.json`, task summary, or score-bearing artifact.
- The four runtime files' text matches `module/agents/budget-aware-v2-no-graph-v1/` after normalizing CRLF/LF line endings. This does not establish byte-for-byte archive equivalence. It uses the 31B model, temperature `0.2`, top-p `0.95`, `max_output_tokens: 8192`, thinking budget `4096`, and the existing `28`-call/`8`-minute evaluator budget with graph tools omitted.

## Decision

This is a package/provenance update, not a new competition result or an independent reproduction. It adds no promotion evidence for the deferred no-graph candidate. Keep the explicitly selected V5 `58729936` and Patchsmith `58883031`; do not spend a submission slot on this package.
