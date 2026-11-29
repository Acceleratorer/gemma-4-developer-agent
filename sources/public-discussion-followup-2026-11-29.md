# Public discussion follow-up — 2026-11-29 20:47 UTC

Checked the authenticated [competition discussion](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion) with the Kaggle CLI at `2026-11-29 20:47 UTC`.

## Relevant topics

- [Byte-check your bundle: a "different" public config was the same file on 3 of 4 members](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/762931) — posted 2026-11-29 18:52 UTC; the CLI reports `commentCount: 0`. The author reports three of four files matching a Budget-Fit V5 bundle and 14 historical draws of those files averaging 10.0/58 (range 7–13); this is a package/provenance warning and an author report, not a new scored bundle or independent reproduction.
- [Submission still running at the deadline: will it be scored, and will I be able to select it for submission?](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/762916) — posted 2026-11-29 16:50 UTC. Two participant replies describe queue delay and local/public disconnect; there is no organizer ruling or candidate result. It reinforces the final-upload buffer but does not change selection.
- [Why the leaderboard clusters at or below 0.24: the role of harness defects](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/762765) — posted by Aridio Silva on 2026-11-29. The CLI reports zero comments; it adds no verified result to the candidate screen.
- [Why has nobody broken 0.24 yet?](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/762442) — comments attribute the ceiling to time/context constraints, fixed inference settings, and a large set of tasks that may not flip. These are participant hypotheses, not scored evidence.
- [I reran a public 0.24 bundle unchanged and got 0.17](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/757588) — comments report the same bundle varying across draws and resolved tasks changing between reruns. This supports treating a single public score as noisy.
- [Variation is the biggest differentiator for most public leaderboard rankings](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/760924) — participants report local/public disconnects for complex orchestration and rerun variance. It is consistent with our paired reset decision but does not identify a better bundle.
- [My journey — stuck at 0.18](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/762144) — the latest comments discuss thinking budgets, compaction, and plain prompts; the claims remain author-reported and unpaired.

## Decision

The discussion screen supplies context, not a promotion signal. Keep V5 and Patchsmith as the final-selection candidates, require paired local evidence, and do not spend the remaining submission slot to chase an unverified public `0.24` draw. The private leaderboard remains the final authority.
