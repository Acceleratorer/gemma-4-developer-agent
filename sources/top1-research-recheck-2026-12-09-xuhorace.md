# Exact-competition top-1 research recheck — XuHorace archive

**Scope:** `gemma-4-developer-agent` only. The paper competition was not queried. This is a read-only artifact audit; the active candidate and submissions were not changed.

## Attributable result

XuHorace's write-up identifies team `17146987`, submission `57401727`, final private score `0.17`, and rank `458/7,142`. The authenticated Kaggle `team-submissions` endpoint independently maps that team to submission `57401727` with public score `0.17` and submission date `2026-10-19 15:56:37 UTC`.

The public repository [horacehsugithub/gemma4-coding-agent-kaggle2026-team17146987](https://github.com/horacehsugithub/gemma4-coding-agent-kaggle2026-team17146987) publishes the exact archive. Its recorded SHA-256 is `cf97e6b268f86f9009ee4e4a01eb79ad80dcf7764d5ce3a60f6db84ce3215bd0`, matching the downloaded `artifacts/submission.zip`. The repository is Apache-2.0 licensed and includes attribution to the Budget-Fit baseline.

The repository's static release verifier passed:

`Release verified: original archive, three source files, and output-free notebook.`

The agent is a single Gemma 4 31B LlmAgent with the six competition tools, `60` tool calls, `5` minutes per task, `40` turns, `4096` output tokens, and `1024` thinking budget. It has no custom evaluator, model weights, or grader manipulation.

## Promotion decision

This is the strongest newly verified lawful artifact: it is licensed, hash-matched, and tied to an official public submission plus a reported final private score. It still does not approach the terminal top `0.34`, has no paired local result against this repository's frozen splits, and cannot change a competition whose deadline was `2026-12-02 23:59 UTC`. Keep it as a reference candidate for a future official reopen/regrade; do not replace the closed-board selected records or claim top 1.

The submission-limits endpoint currently reports a numeric allowance, but that is a quota field and is not evidence of reopening; competition metadata still has the past deadline and the final leaderboard remains unchanged.

## Verification

- `py -3.12 scripts/verify_release.py` in the ignored cloned repository
- `KaggleApi.competition_team_submissions(17146987)`
- SHA-256 of `artifacts/submission.zip`
- competition metadata and final leaderboard recheck
