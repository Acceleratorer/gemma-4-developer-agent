# Public kernel and discussion follow-up — 2026-12-06 11:41 UTC

This is a read-only follow-up within the exact `gemma-4-developer-agent` competition. The paper competition was not opened or used.

## Fresh terminal state

Authenticated Kaggle CLI rechecked the exact slug:

- competition metadata: `7,142` teams and Accelra public rank `2,521`;
- terminal leaderboard: Yurnero first at `0.34`, followed by `0.22`;
- Accelra submissions: `58729936` public `0.18` / private `0.15`, `58883031` public `0.17` / private `0.15`, and `59216796` complete with no score because it hit the runtime limit;
- team `17349154` still exposes `58729936` as its selected public submission;
- `jorgerome/gemmagraph-agent-v6` still reports `KernelWorkerStatus.QUEUED`; its status was polled without restarting it.

No reopened window, regrade, organizer ruling, or ranking change appeared.

After this first poll, the historical `jorgerome/gemmagraph-agent-v6` reference began returning 404. The author's base kernel `jorgerome/gemmagraph-agent` is still listed, but its current status is `KernelWorkerStatus.CANCEL_ACKNOWLEDGED`; file listing shows only `main.py`, `main.cpython-313.pyc`, and an 848-byte `submission.zip`, with no score or submission ID. The source pull again shows undefined `DATASET_PATH` and missing `Dict`/`List` imports. This was an external state change, not a restart: no run was submitted or relaunched.

## GemmaGraph live poll — 2026-12-06 12:48 UTC

The listed kernel started a new run without agent intervention. Polling the same handle showed `RUNNING`, then terminal `KernelWorkerStatus.ERROR`. Its persisted log reports `NameError: name 'Dict' is not defined` in cell 2 while defining `AssertionContractExtractor`; no output files, score, or submission ID appeared. The captured log is retained under ignored `data/local/research/gemmagraph-agent-latest-20261206/kernel.log`. No restart was attempted.

## Topic 765392: `w10_5_mr_28c7m_stop`

The full topic message identifies a score-bearing artifact that was not visible in the previous screen:

- Kaggle submission `59254576`;
- archive SHA-256 `797bb5445cec8b210302976e14e272ae5ff56136fbc30c8a3bc2f0c16f50c8b3`;
- public `0.15`, private `0.17`;
- unmodified Gemma 4 31B base, six tools, `28` calls, `7` minutes, `36` turns;
- the author reports it was still pending at closure, so Kaggle auto-selected two older scored submissions and the team row displayed `0.13`.

Version 1 of the linked kernel was pulled and its execution log verified. It ran the embedded archive on four NVIDIA L4 GPUs, completed all eight certification tasks, resolved `7/8`, passed all four guard tasks, had zero crashes/runtime errors/empty patches, and reported `gate_1c_passed: true`. The 4×L4 certification is local/public-kernel evidence, not a new leaderboard score. Version 2 is a quick-save visibility change with no new GPU run.

The result is useful as an attributable post-hoc research candidate, but it cannot alter the closed final selection and is far below the terminal `0.34` top score. Its source remains under ignored `data/local/research/g4-gate1c-w105-v1-20261206/`; it is not copied into tracked submission source.

## Topic 765389: prompt edit negative control

The full topic message reports one run of an unmodified copy of Igor Zharov's public v2 (`0.17` public/private) and one bundled edit (`0.13` public / `0.08` private; archive SHA-256 `98dada3f738d00794d4b2d6fdc917e0fba48c23f139fe65ca06ea0481f35545`). The author explicitly labels the baseline as someone else's work and the edit as a negative result. There is no new attributable promotion candidate or score change.

## Integrity and scope decision

Topics `764490` and `764384` still contain participant concerns about the first-place evaluator exploit but no host response or regrade. The exact competition remains closed. No post-deadline upload, public allegation, submission-selection mutation, or paper-track action was taken.

The current repository candidate and final leaderboard evidence therefore remain unchanged. A rank-1 claim is not supported by current Kaggle evidence.

## Winner archive recheck — 2026-12-06 12:25 UTC

`kaggle competitions submission-download 59220551` still returns HTTP 403 for the authenticated account. No reproducible winner archive became available after closure.

## Topic 765409: Davis v19 baseline report

The new write-up reports four public repeats of an unmodified six-tool Davis v19 baseline (`0.18`, `0.18`, `0.20`, `0.17`, mean `0.183`) and self-reports a private `0.24`. The public kernel `davis0178/gemma-4-agent-baseline` was pulled and its executed log verifies an exact four-file v19 payload:

- rebuilt archive SHA-256 `e387ba9b5c7e69bb3ceb4848329c4c6f47574907ebf806596c4de1fdbc1fdc7d`;
- original historical payload SHA-256 `4ff3ee29c06394861804030519ec57cbf99114d3f1ed36640deb175093d6bd00`;
- six tools, `28` calls, `8` minutes, `80` turns; no score rerun in that kernel.

The public leaderboard export maps Korokke3 to team `17202392`, rank `678`, public `0.20`; `team-submissions` exposes only selected public submission `58408648` at `0.20`. It does not expose a submission ID for the reported private `0.24`, and the authoritative terminal leaderboard currently shows Yurnero `0.34` followed by `0.22`, so the private result remains an unattributed, internally inconsistent self-report. The exact archive is retained under ignored `data/local/research/davis-baseline-20261206/` and is not promoted into tracked source after closure.

## Topic 765447 and final-state recheck — 2026-12-06 14:01 UTC

Topic `765447` is a post-closure configuration-only write-up by `tamiltechno`. It reports a best public `0.15` / private `0.20` result and links two kernel versions, but the authenticated Kaggle API returns HTTP 403 for both kernel pulls. The post supplies no attributable competition submission ID, archive hash, or result that approaches the terminal `0.34` winner, so it is not a promotion candidate.

The exact competition remains closed at `2026-12-02 23:59 UTC`. A fresh authenticated check still shows `7,142` teams and Accelra public rank `2,521`; the terminal leaderboard is unchanged with Yurnero at `0.34` followed by `0.22`. Accelra team `17349154` exposes only selected public submission `58729936` at `0.18`; submission `59216796` is `COMPLETE` with a runtime-limit error and blank scores. The winner archive `59220551` still returns HTTP 403, and topics `764490`, `764384`, and `765174` have no organizer ruling, regrade, or reopened submission window. No legitimate action remains that can change the closed final row, so no upload, selection mutation, or paper-track access was attempted.

## Official rules check — 2026-12-06 14:17 UTC

The exact competition rules page confirms that the private leaderboard determines final standing, teams may select up to two final submissions, and the sponsor may disqualify a participant for cheating, deception, unfair practices, or tampering. It also states that sponsor determinations are final and binding. These clauses create a possible sponsor-led review path, not a participant submission path; no disqualification, regrade, or board mutation is published. Even removing the current leader would leave the visible `0.22` score ahead of Accelra's `0.15`, so the rules page supplies no current evidence for rank 1. The captured API page is retained under ignored `data/local/research/official-rules-20261206/pages.json`.
