# Live Kaggle recheck — 2026-11-29

## Latest authenticated refresh — 2026-11-30 00:10 UTC

- Public leaderboard: `7,083` rows; `Accelra` rank `2,112`, public score `0.18`; public top `0.24` (`20` teams at `0.24`, `155` at `0.22`, `751` at `0.20`, `1,399` at `0.18`).
- Archive: `data/local/leaderboard-2026-11-30-0009utc/gemma-4-developer-agent.zip`; SHA-256 `ee74c600c786bfc8902eba70e7b8b27914ba2ef061b8bf91dd8c960cd055268c`.
- All five submissions remain `COMPLETE`; public scores and blank private scores are unchanged. GPU `5.57h` and TPU `20.00h` remain; refresh is `2026-12-05 00:00 UTC`.
- Hitarth's contract-first and Navya's T8 static packages were pulled and audited; neither has an attributable submission ID or score-bearing evaluator output. See [`public-kernel-screen-2026-11-30.md`](public-kernel-screen-2026-11-30.md).
- Keep V5 `58729936` and Patchsmith `58883031` selected; no upload or candidate change is justified.

## Latest selected-submission SDK recheck — 2026-11-30 00:04 UTC

- `SubmissionGroup.SUBMISSION_GROUP_SELECTED` returned exactly `58883031` and `58729936`.
- Both selected submissions are `COMPLETE`, with public scores `0.17` and `0.18`; private scores remain `null`.
- No new archive or selection change occurred.

## Latest authenticated refresh — 2026-11-29 23:59 UTC

- Public leaderboard: `7,083` rows; `Accelra` rank `2,112`, public score `0.18`; public top remains `0.24` (`20` teams at `0.24`, `155` at `0.22`, `751` at `0.20`, `1,399` at `0.18`).
- Archive: `data/local/leaderboard-2026-11-29-2359utc/gemma-4-developer-agent.zip`; SHA-256 `8E67222AA0523414F4E7272633678FC3064A8BF753DED0CC801C446E40B08183`.
- All five submissions remain `COMPLETE` with the same public scores and blank private scores. GPU `5.57h` and TPU `20.00h` remain; refresh is `2026-12-05 00:00 UTC`.
- Discussion topic `762916` gained two participant replies at `23:54:20 UTC` and `23:58:33 UTC`, but no organizer ruling or deadline change. Keep V5 `58729936` and Patchsmith `58883031` selected.

## Latest authenticated refresh — 2026-11-29 23:38 UTC

- Public leaderboard: `7,082` rows; `Accelra` rank `2,112`, public score `0.18`; public top `0.24` with `20` teams at the top score.
- Archive: `data/local/leaderboard-2026-11-29-2335utc/gemma-4-developer-agent.zip`; SHA-256 `EA0EC06ECB6584DD2F1683C457D6EA532784EC8A44983C1DA6B7E5CEB5D099E3`.
- Submissions remain `COMPLETE`: E4B `58965387` `0.06`, Patchsmith `58883031` `0.17`, V5 `58729936` `0.18`, Idris `58624160` `0.10`, reference `58527796` `0.15`; private scores are blank.
- Quota remains GPU `5.57h` and TPU `20.00h`; refresh is `2026-12-05 00:00 UTC`.
- The newest code entry `harigov63/notebook-agent-ipynb` is `ERROR` and supplies only a placeholder/mock pipeline; no evaluator summary, submission ID, or score appeared. Keep V5 `58729936` and Patchsmith `58883031` selected.

## Latest authenticated leaderboard recheck — 2026-11-29 23:08 UTC

- Public leaderboard: `7,082` teams; `Accelra` rank `2,112`, public score `0.18`; public top remains `0.24`.
- Archive: `data/local/leaderboard-2026-11-29-2310utc/gemma-4-developer-agent.zip`; SHA-256 `9beadb2b199e57186abd70c27e3fde0470089a9d35e06c5ffd164d334e24cd26`.
- All five submissions remain `COMPLETE`; private scores remain blank. GPU quota is `5.57h` remaining and TPU quota `20.00h`; refresh `2026-12-05 00:00 UTC`.
- This is a new public row/rank shift only. Keep selected V5 `58729936` and Patchsmith `58883031`; no upload or candidate change is justified.

## Latest kernel terminal result — 2026-11-29 23:03 UTC

- Ziad's exact kernel handle is now `KernelWorkerStatus.COMPLETE`.
- Pulled custom artifact: `16` attempts, base `sk_a2` `4/8`, adapter `sk_a2_B` `2/8`, total `6/16`.
- The run is not competition-comparable and has no official leaderboard score or submission ID; the selected V5/Patchsmith pair remains unchanged.

## Latest authenticated recheck — 2026-11-29 22:36 UTC

- Public leaderboard: `7,082` teams; `Accelra` rank `2,111`, public score `0.18`; public top `0.24` (`20` teams at `0.24`, `154` at `0.22`, `750` at `0.20`, `1,398` at `0.18`).
- Archive: `data/local/leaderboard-2026-11-29-2235utc/gemma-4-developer-agent.zip`; SHA-256 `9d728b4512d2c66595e583ba65d9ccd11b744f3af1f9018e2eab26ad37baea1e`.
- Submissions: `58965387` E4B `0.06`, `58883031` Patchsmith `0.17`, `58729936` V5 `0.18`, `58624160` Idris `0.10`, and `58527796` reference `0.15`; all `COMPLETE`; no private score exposed.
- Submission limits: `0` today, `5` lifetime, `1` remaining today. The selected pair remains V5 `58729936` and Patchsmith `58883031`.
- Quota: GPU `24.43h` used / `5.57h` remaining; TPU `0.00h` used / `20.00h` remaining; refresh `2026-12-05 00:00 UTC`.
- Active code audit: `ziadsamer/fork-of-generation-all-shards-gpu` is still `KernelWorkerStatus.RUNNING`; a fresh output pull produced no files, so the ignored research directory still contains only its source notebook. Do not restart it.
- The competition topic list still shows only the previously audited queue, extension, timeout, checklist, byte-check, and harness discussions; no organizer ruling or score-bearing replacement appeared. The model search still returns generic Gemma/LoRA cards without a paired repository-repair result.

Decision: retain the explicit V5/Patchsmith selection and wait for a terminal kernel artifact or the private leaderboard. No upload or retune is justified by this recheck.

## Latest leaderboard recheck — 2026-11-29 22:22 UTC

- Public leaderboard: 7,082 teams; Accelra rank 2,111 at 0.18; public top 0.24 (20 teams at 0.24, 154 at 0.22, 750 at 0.20, 1,398 at 0.18).
- Archive: data/local/leaderboard-2026-11-29-2222utc/gemma-4-developer-agent.zip; SHA-256 5f0a8d399541436cbfaf4fa6e957ed0286631b2e3b632d489330ab7797b9d8e6.
- No submission, private-score, quota, or final-selection state changed.

## Code-listing follow-up — 2026-11-29 22:16 UTC

- Newest kernel: Evgen's gemma-4-httpx-19-24-24-24, run 22:08:51 UTC, status COMPLETE.
- Output: V24/P18 submission.zip, SHA-256 63da26ab6658e95e1d839565a05734e2979342b2e9c9cd891138096a6366181f, identical to the prior package-only audit.
- Notebook claim: local CPU HTTPX verification recovered 24/24 after an import-path correction; the author reports public 0.17 but does not attribute it to a new package.
- Decision: no official evaluator artifact or submission ID; retain V5 58729936 and Patchsmith 58883031, with no new upload.

## Latest live recheck — 2026-11-29 22:05 UTC

- Public leaderboard: `7,081` teams; `Accelra` rank `2,111`, public score `0.18`; public top `0.24` (`20` teams at `0.24`, `154` at `0.22`, `750` at `0.20`, `1,397` at `0.18`).
- Archive: `data/local/leaderboard-2026-11-29-2202utc/gemma-4-developer-agent.zip`; SHA-256 `43b5aeb023b0f3eae131eb05d616873476344f63a9042eb2925c517b0e53c4e0`.
- Submissions: `58965387` E4B `0.06`, `58883031` Patchsmith `0.17`, `58729936` V5 `0.18`, `58624160` Idris `0.10`, and `58527796` reference `0.15`; all `COMPLETE`; no private score exposed.
- Submission limits: `5` lifetime submissions recorded and `1` remaining today. The final-selection pair remains V5 `58729936` and Patchsmith `58883031`.
- Quota: GPU `5.57h` remaining and TPU `20.00h` remaining; refresh `2026-12-05 00:00 UTC`.
- Code/models/discussion: Ziad's `fork-of-generation-all-shards-gpu` remains `RUNNING` with no output files beyond its source notebook; no model card or discussion post supplies a verified paired replacement candidate. The deadline remains `2026-12-02 23:59 UTC`.

No upload, retune, or candidate change is justified by this recheck.

## Latest live recheck — 2026-11-29 21:42 UTC

- Public leaderboard: `7,079` teams; `Accelra` rank `2,111`, public score `0.18`; public top `0.24` (`20` teams at `0.24`, `154` at `0.22`, `750` at `0.20`, `1,396` at `0.18`).
- Archive: `data/local/leaderboard-2026-11-29-2139utc/gemma-4-developer-agent.zip`; SHA-256 `453BC40D6E2FB2326627CD1BEFD3FC106B94499A70BCB3701DEB6A25455D051A`.
- Submissions: all five remain `COMPLETE`; public scores are unchanged and private scores are not exposed. The selected pair remains V5 `58729936` and Patchsmith `58883031`.
- Submission limits: `5` total used, `1` currently allowed; raw SDK `limitedByTotal=false` (no lifetime-cap signal). Quota: GPU `5.57h` remaining and TPU `20.00h` remaining; refresh `2026-12-05 00:00 UTC`.
- Competition listing: deadline remains `2026-12-02 23:59 UTC`. No upload or candidate change is justified.

## Latest live recheck — 2026-11-29 21:12 UTC

- Public leaderboard: `7,079` teams; `Accelra` rank `2,111`, public score `0.18`; public top `0.24` (`20` teams at the top score, `154` at `0.22`, `750` at `0.20`, `1,396` at `0.18`).
- Archive: `data/local/leaderboard-2026-11-29-2111utc/gemma-4-developer-agent.zip`; SHA-256 `538F3435320032113CA24D587244573E13FE4C4A69BEC467DCBE87A412B04221`.
- Submissions: all five remain `COMPLETE`; no private score is exposed. The explicit final-selection pair remains V5 `58729936` and Patchsmith `58883031`.
- Quota: GPU `5.57h` remaining and TPU `20.00h` remaining; refresh `2026-12-05 00:00 UTC`.
- Competition listing still reports the final deadline as `2026-12-02 23:59 UTC`; no upload or candidate change is justified.

Checked with the authenticated Kaggle CLI and browser session through `2026-11-29 20:23 UTC`.

## Latest live recheck — 2026-11-29 20:23 UTC

- Final selection is explicit: Kaggle's Submissions page shows `2/2`, with V5 `58729936` and Patchsmith `58883031` checked.
- The vendored SDK query for `SUBMISSION_GROUP_SELECTED` returns exactly `58883031` and `58729936`.
- All five submissions remain `COMPLETE`; public scores are unchanged and private scores are not exposed.
- No new archive or submission was created. The selection evidence is in [`final-selection-2026-11-29.md`](final-selection-2026-11-29.md).

## Latest live recheck — 2026-11-29 20:05 UTC

- Public leaderboard: `7,078` teams; `Accelra` rank `2,110`, public score `0.18`; public top `0.24` (`20` teams at the top score, `154` at `0.22`).
- Archive: `data/local/leaderboard-2026-11-29-2005utc/gemma-4-developer-agent.zip`; SHA-256 `9F7AD56C9C8671CEB9F1173E79D1998204A940EF163A56DE49414E8127E4C290`.
- Submissions and quota are unchanged: five submissions `COMPLETE`, GPU `5.57h` remaining, TPU `20.00h` remaining, and no private score exposed.
- The V5/Patchsmith paired evidence and disabled local runner state are unchanged; this row-count increase creates no new candidate or submission action.

## Latest live recheck — 2026-11-29 19:40 UTC

- Public leaderboard: `7,077` teams; `Accelra` rank `2,110`, public score `0.18`; public top `0.24` (`20` teams at the top score, `154` at `0.22`).
- Archive: `data/local/leaderboard-2026-11-29-1940utc/gemma-4-developer-agent.zip`; SHA-256 `628BD5A190D6F5B6D979B9BDBC03E381473C5CDDA28348EA62D15D23A56C889D`.
- Submissions: `58965387` E4B `0.06`, `58883031` Patchsmith `0.17`, `58729936` V5 `0.18`, `58624160` Idris `0.10`, and `58527796` reference `0.15`; all `COMPLETE`; no private score exposed.
- Quota: GPU `5.57h` remaining and TPU `20.00h` remaining; refresh `2026-12-05 00:00 UTC`. Five submissions are recorded; the raw SDK does not report a lifetime cap. No replacement upload is warranted from the available evidence.
- Paired local evidence remains V5 `20/53` core and `9/18` holdout versus Patchsmith `18/53` and `10/18`; retain both final-selection candidates.
- Model screen: the WSP rank-32 adapter has no verified competition score or paired evaluator result; see [`kingdamon-wsp-adapter-audit-2026-11-29.md`](kingdamon-wsp-adapter-audit-2026-11-29.md).
- Operational cleanup: both paired kernels are `COMPLETE`, validated outputs were collected, and the local `CodexKaggleCore53Reset` / `CodexKaggleHoldoutIfCorePassed` scheduled tasks were disabled after collection. No active reset, GPU run, TPU run, or polling remains.

## Latest live recheck — 2026-11-29 18:49 UTC

- Public leaderboard: `7,071` teams; `Accelra` rank `2,109`, public score `0.18`; public top `0.24`.
- Archive: `data/local/leaderboard-2026-11-29-1849utc/gemma-4-developer-agent.zip`; SHA-256 `EB4CDD299317E2D38EBE5BDB7505EC4BF105196F046F5F61A548DBC5CB83306A`.
- The new row does not change submissions, quota, private-score visibility, or the V5/Patchsmith final-selection decision.

## Latest live recheck — 2026-11-29 18:20 UTC

- Public leaderboard: `7,070` teams; `Accelra` rank `2,109`, public score `0.18`; public top `0.24`.
- Archive: `data/local/leaderboard-2026-11-29-1820utc/gemma-4-developer-agent.zip`; SHA-256 `AF005B046433C61B8599E5E59F4D2D6AE2922C6D81C01DEDC42CEDD055D55AEF`.
- Submissions: `58965387` E4B `0.06`, `58883031` Patchsmith `0.17`, `58729936` V5 `0.18`, `58624160` Idris `0.10`, and `58527796` reference `0.15`; all `COMPLETE`; no private score exposed.
- Quota: GPU `5.57h` remaining, TPU `20.00h` remaining; refresh `2026-12-05 00:00 UTC`; submission allowance `1` today and `5` submissions recorded. The raw SDK reports no lifetime cap.
- Paired local evidence remains V5 `20/53` core and `9/18` holdout versus Patchsmith `18/53` and `10/18`; retain both final-selection candidates.
- The new code follow-up and discussion topic `762916` add queue/runtime context only. No new candidate has a verified score plus paired local evidence, so no submission was made.

## Follow-up live recheck — 2026-11-29 17:00 UTC

The public leaderboard grew to `7,068` teams. `Accelra` is rank `2,108` at public score `0.18`; the public top remains `0.24`. The downloaded archive is `data/local/leaderboard-2026-11-29-1648utc/gemma-4-developer-agent.zip` with SHA-256 `764FD42A5683CD60610243C8A97E405CCACDE8E1440653FE01E6B781652A0082`. The five submissions, quota, and final-selection decision below are unchanged; no private score is visible.

## Latest live recheck — 2026-11-29 17:48 UTC

The public leaderboard now contains `7,069` teams. `Accelra` is rank `2,109` at public score `0.18`; the public top remains `0.24`. The archive is `data/local/leaderboard-2026-11-29-1748utc/gemma-4-developer-agent.zip` with SHA-256 `643FA726B8AED9303126042BF292DDA300BC1BBCA3DC39F8C36CFDD5C9F30CA6`. All five submissions remain `COMPLETE`, the GPU/TPU quota is unchanged, and no private score is visible.

## Canonical competition surfaces

- [Overview](https://www.kaggle.com/competitions/gemma-4-developer-agent)
- [Data](https://www.kaggle.com/competitions/gemma-4-developer-agent/data)
- [Code](https://www.kaggle.com/competitions/gemma-4-developer-agent/code)
- [Models](https://www.kaggle.com/competitions/gemma-4-developer-agent/models)
- [Discussion](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion)

## Current status — leaderboard snapshot 2026-11-29 20:05 UTC

- Competition deadline: `2026-12-02 23:59 UTC`.
- Team count: `7,078`; `Accelra` is rank `2,110` at public score `0.18`.
- Public top score: `0.24`.
- No private score is exposed before the competition closes; rank 1 is not verified.
- Public leaderboard archive: `data/local/leaderboard-2026-11-29-2005utc/gemma-4-developer-agent.zip`.
- Archive SHA-256: `9F7AD56C9C8671CEB9F1173E79D1998204A940EF163A56DE49414E8127E4C290`.

## Submission state

| Submission | Candidate | Status | Public score |
| ---: | --- | --- | ---: |
| `58965387` | E4B distilled LoRA | `COMPLETE` | `0.06` |
| `58883031` | Patchsmith exp021 | `COMPLETE` | `0.17` |
| `58729936` | Budget-Fit V5 | `COMPLETE` | `0.18` |
| `58624160` | Idris v24 | `COMPLETE` | `0.10` |
| `58527796` | Reference budget v2 | `COMPLETE` | `0.15` |

No submission has a visible private score. The final-selection candidates remain V5 (`58729936`) and Patchsmith (`58883031`) because their paired 53-task and 18-task local evidence is documented in [`paired-reset-results-2026-11-28.md`](paired-reset-results-2026-11-28.md).

## Resource state

- GPU: `24.43h` used, `5.57h` remaining.
- TPU: `0.00h` used, `20.00h` remaining.
- Quota refresh: `2026-12-05 00:00 UTC`.
- Submission limit: `0` submitted today, `1` remaining today, `5` lifetime submissions.

The remaining GPU budget is not enough to justify another full paired 31B evaluation before the final-upload buffer. Keep the two scored 31B submissions unchanged and check the private leaderboard after closure.
