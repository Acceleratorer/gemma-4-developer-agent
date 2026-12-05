# Post-closure integrity review — 2026-12-05

## Current authenticated state

All checks below target only `gemma-4-developer-agent`; the separate paper competition was not queried.

- `kaggle competitions list -s gemma-4-developer-agent` still reports the deadline as `2026-12-02 23:59 UTC`.
- `kaggle competitions leaderboard --show` still places Yurnero first at `0.34`.
- `kaggle competitions submissions` still shows Accelra's scored final submissions `58729936` at public `0.18` / private `0.15` and `58883031` at public `0.17` / private `0.15`.
- Submission `59216796` is `COMPLETE` with a runtime-limit error and no score.
- `kaggle competitions team-submissions 17349154` still exposes `58729936` as the selected public submission.

The list endpoint reports `7,142` teams and a current public metadata rank of `2,521`; the terminal final-board evidence recorded on 2026-12-03 reports `7,238` teams and Accelra rank `2,572`. These are different endpoint views; neither places Accelra first.

## Post-deadline discussion review

- Topic `764490` asks hosts to rule on the first-place write-up's disclosed evaluator exploitation. It has one author follow-up (“silence”) and no organizer response.
- Topic `764384` is Yurnero's first-place write-up. It explicitly describes scorer-oriented approaches, but the thread contains no host ruling or regrade notice.
- Topics `765079` and `765064` document repeated-run variance and public/private leaderboard noise. They do not announce a ranking change.
- Topic `765174` requests a review of the Small Model prize selection and concerns E2B/E4B history; it does not change Accelra's 31B submissions and has no organizer ruling.

## Decision

The discussion creates a possible future integrity-review path, but there is no official ruling, regrade, reopened submission window, or scoreable action today. The final rank remains unchanged, so no top-1 claim is supported. Do not send a public complaint or upload a post-deadline candidate without a new official state change.
