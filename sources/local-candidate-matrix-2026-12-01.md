# Local candidate matrix — 2026-12-01

This is a decision record for the **Gemma 4 Developer Agent** track only. Scores below are local development-task results unless explicitly labeled as Kaggle public scores.

## Promotion-gate candidates

| Candidate | Paired core | Paired holdout | Kaggle public | Decision |
| --- | ---: | ---: | ---: | --- |
| Budget-Fit V5 | `20/53` | `9/18` | `0.18` (`58729936`) | Selected |
| Patchsmith exp021 | `18/53` | `10/18` | `0.17` (`58883031`) | Selected |

The pair is complementary: V5 leads the core and Patchsmith leads the fixed disjoint holdout. Both are explicitly selected in Kaggle's `SUBMISSION_GROUP_SELECTED` group.

## Alternatives checked

- Reference Budget v2: `19/44`; weaker than V5 on the shared core and no paired holdout promotion evidence.
- Idris v24: `19/44`; weaker than V5 and no paired holdout promotion evidence.
- V5 40-call: `20/44`, tied with V5 28-call on an older 44-task set; it has no matching 53-task/18-task pair and its request seed is not recorded.
- V5 prompt repeat: `6/20` then `5/20`; the extra pass is noisy and does not establish a gain.
- Patch-preserve: `5/20`; lower than the paired V5/Patchsmith evidence.
- Short-contract: `11/18` on the fixed holdout, but no paired 53-task core result; it cannot clear the promotion gate.
- No-graph, test-aware, validation-contract, graph, and API-shape variants: no completed comparable paired result in the retained summaries.
- E4B and smaller-model tracks: weaker local evidence or non-comparable model tracks; E4B's existing Kaggle submission is public `0.06`.

## Decision

No local alternative has both a stronger paired core/holdout result and an attributable Kaggle score. Keep V5 `58729936` and Patchsmith `58883031` selected. The remaining work is an authoritative post-deadline private leaderboard check; before that result exists, rank 1 cannot be claimed.
