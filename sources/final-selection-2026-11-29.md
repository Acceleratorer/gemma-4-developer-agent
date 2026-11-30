# Final submission selection — 2026-11-29 20:23 UTC

## Latest authenticated SDK recheck — 2026-11-30 00:04 UTC

`KaggleApi.competition_submissions("gemma-4-developer-agent", group=SubmissionGroup.SUBMISSION_GROUP_SELECTED)` returned exactly `58883031` (Patchsmith, public `0.17`) and `58729936` (Budget-Fit V5, public `0.18`). Both are `COMPLETE`; both private scores remain `null`. No new archive or selection change occurred.

The two final leaderboard submissions are now explicitly selected in Kaggle's authenticated Submissions page:

| Submission | Candidate | Public score | Selection evidence |
| ---: | --- | ---: | --- |
| `58729936` | Budget-Fit V5 28-call | `0.18` | Selected checkbox; CLI `SUBMISSION_GROUP_SELECTED` |
| `58883031` | Patchsmith exp021 exact | `0.17` | Selected checkbox; CLI `SUBMISSION_GROUP_SELECTED` |

The page showed `2/2` selected after the second checkbox was set. A follow-up vendored SDK call returned exactly these two IDs for `SubmissionGroup.SUBMISSION_GROUP_SELECTED`; all five submissions remain `COMPLETE` and no private score is exposed.

This pair follows the frozen paired evidence: V5 leads the 53-task core `20/53` to `18/53`, while Patchsmith leads the fixed 18-task holdout `10/18` to `9/18`. The selection consumes no new submission and does not change either archive.

## Remaining action

Wait for competition closure at `2026-12-02 23:59 UTC`, then recheck the private leaderboard and record the final rank and score. Until Kaggle exposes that result, no rank-1 claim is justified.

## Canonical surfaces

- [Overview](https://www.kaggle.com/competitions/gemma-4-developer-agent)
- [Data](https://www.kaggle.com/competitions/gemma-4-developer-agent/data)
- [Code](https://www.kaggle.com/competitions/gemma-4-developer-agent/code)
- [Models](https://www.kaggle.com/competitions/gemma-4-developer-agent/models)
- [Discussion](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion)
