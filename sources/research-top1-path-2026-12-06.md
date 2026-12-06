# Exact Kaggle path toward rank 1 — read-only audit (2026-12-06)

**Research timestamp:** 2026-12-06 16:41:58 UTC (Kaggle CLI/API checks; no external mutation)

**Scope:** The exact competition slug `gemma-4-developer-agent` only. No submission, comment, team-selection change, upload, or kernel restart was made. No evaluator exploit was used.

## Executive finding

There is no legitimate participant action currently available that can turn this team into rank 1. The competition deadline was 2026-12-02 23:59 UTC and the terminal board is published. The authenticated `leaderboard --show` view reports Yurnero first at `0.34`, followed by `0.22`; the full public export captured at 2026-12-06 15:43:51 UTC reports Yurnero at `0.25` followed by `0.24` ties. This is an endpoint/snapshot discrepancy, not evidence that our team reached first place. The exact competition metadata reports 7,142 teams and this account at rank 2,521.

The only rule-based route that could change a closed final row is a sponsor-led compliance or integrity decision. The foundational rules say the private leaderboard determines final standing; the sponsor may disqualify for cheating, deception, or other unfair practices, remove a disqualified participant from the leaderboard, and cancel/modify a competition when integrity is compromised. Sponsor determinations are final and binding. No such ruling, regrade, reopened window, or ranking change was published in the checked official surfaces.

## Official competition state

- [Competition overview](https://www.kaggle.com/competitions/gemma-4-developer-agent/overview) — exact metadata snapshot: deadline `2026-12-02T23:59:00`, team count `7142`, current user rank `2521`.
- [Official rules](https://www.kaggle.com/competitions/gemma-4-developer-agent/rules) — one submission/day, up to two final submissions; sponsor disqualification/removal and final/binding determinations are in the foundational rules incorporated by this page.
- [Evaluation page](https://www.kaggle.com/competitions/gemma-4-developer-agent/overview/evaluation) — requires a `submission.zip` with root `agent.yaml`; score is the pass rate of validation tests over patched repositories; total generation budget is 12 hours.
- [Timeline](https://www.kaggle.com/competitions/gemma-4-developer-agent/overview/timeline) — final submission deadline is 2 December 2026 at 23:59 UTC; the page says organizers may update the timeline, but no update was visible in this audit.
- [Leaderboard](https://www.kaggle.com/competitions/gemma-4-developer-agent/leaderboard) — live/terminal board surface.
- [Submissions](https://www.kaggle.com/competitions/gemma-4-developer-agent/submissions) — account submission surface.
- [Discussion list](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion) — post-closure topics checked below.

Raw API/page captures are in `data/local/research/research-top1-20261206/` (ignored).

### Leaderboard endpoint discrepancy

1. `kaggle competitions leaderboard gemma-4-developer-agent --show --page-size 20` returned:
   - Yurnero, team `16948405`, `0.34` (submission date 2026-12-01 19:37:03 UTC).
   - Next visible scores: `0.22`, `0.22`, `0.22`, then `0.20`.
2. `kaggle competitions leaderboard gemma-4-developer-agent --download` produced a 7,142-row public CSV (captured archive SHA-256 `AAB42754A989AEB26345633C550BAAF5CBC2A01D60DB7A927889406758EC2CEB`; extracted CSV SHA-256 `E62E01E790A3F5F96CBBF71DC4BF371D32BDAB79DBF43D03231F05287B5B25FB`). Its first rows are Yurnero `0.25`, then eleven public `0.24` rows. Treat the two views as distinct Kaggle snapshots; neither supplies a reproducible rank-1 artifact for this team.

### Account submissions

`kaggle competitions submissions gemma-4-developer-agent --format json` returned:

| Submission | Status | Public | Private | Evidence |
|---:|---|---:|---:|---|
| `59216796` | COMPLETE; runtime-limit error | blank | blank | No score and not selectable for a final row. |
| `58965387` | COMPLETE | 0.06 | 0.03 | E4B LoRA trial. |
| `58883031` | COMPLETE | 0.17 | 0.15 | Patchsmith exp021. |
| `58729936` | COMPLETE | 0.18 | 0.15 | Budget-Fit V5; current team public selection. |
| `58624160` | COMPLETE | 0.10 | 0.15 | Idris v24 replay. |
| `58527796` | COMPLETE | 0.15 | 0.15 | Reference-budget-v2. |

`kaggle competitions team-submissions 17349154` still exposes only `58729936` as the selected public submission. No post-deadline selection mutation was attempted.

## Attributable public write-ups/kernels and lawful reproducibility

The links below are all under the exact competition. A score is called **attributable** only when a Kaggle submission/team ID is available; a self-reported private score without an ID is not treated as a verified leaderboard result.

### 1. Yurnero first-place write-up — highest score, archive unavailable

- [Topic 764384: “[1st place solution] On the Robustness and Integrity of SWE Benchmarks”](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/764384).
- Leaderboard team `16948405` maps through the authenticated team endpoint to submission `59220551`, public `0.25` (the terminal `--show` endpoint reports `0.34`).
- `kaggle competitions submission-download 59220551` returned HTTP 403 (“You don't have access to this resource”). No winner archive, hash, or complete source bundle is available to reproduce.
- The write-up and comments describe a scorer-oriented test manipulation rather than a normal bug-fixing agent. This audit did not implement, test, or operationalize that method.

**Status:** Not lawfully reproducible from the available official artifact; no post-closure participant action can use it to change rank.

### 2. Davis v19 public baseline — reproducible research artifact, not rank 1

- [Public kernel `davis0178/gemma-4-agent-baseline`](https://www.kaggle.com/code/davis0178/gemma-4-agent-baseline), kernel ID `139582253`, competition attachment `gemma-4-developer-agent`.
- Public leaderboard team `16957585` (`davis0178`) maps to submission `57131592`, public `0.22`.
- The pulled v19 payload was rebuilt byte-faithfully in ignored research storage: original archive SHA-256 `4ff3ee29c06394861804030519ec57cbf99114d3f1ed36640deb175093d6bd00`; rebuilt archive SHA-256 `e387ba9b5c7e69bb3ceb4848329c4c6f47574907ebf806596c4de1fdbc1fdc7d`. The notebook explicitly records `score_rerun_in_this_notebook: false`; the 0.22 is the historical submission result, not a fresh rerun.
- The four-file bundle has no explicit LICENSE file in the pulled archive. Keep it as read-only provenance/research material; do not redistribute it as an owned candidate without license/attribution review.

**Status:** Highest score-bearing public artifact that was locally reproducible for inspection, but it cannot alter the closed board and is not proven private-score rank 1.

### 3. Korokke3 baseline write-up — private score self-report is unattributed

- [Topic 765409: “13th place: unmodified public baseline + 11 ablations that didn't help”](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/765409).
- Team `17202392` maps to submission `58408648`, public `0.20`.
- The topic reports a private `0.24`, but no private submission ID is exposed by the authenticated team endpoint. The linked baseline payload is therefore useful research evidence only; it is not a verified private leaderboard result.

**Status:** Not sufficient for promotion or rank-1 reproduction.

### 4. KO Ho Tin post-closure candidate — attributable topic claim, not final-selected

- [Topic 765392: “Reaching 0.17 private from 0.13 with single-retest and a 28-call, 7-min budget”](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/765392).
- The topic reports submission `59254576`, public `0.15`, private `0.17`, and archive SHA-256 `797bb5445cec8b210302976e14e272ae5ff56136fbc30c8a3bc2f0c16f50c8b3`.
- [Linked public kernel](https://www.kaggle.com/code/b14ckc4tmr/g4-gate1c-w105-28c7m-4xl4-20261202), kernel ID `149079499`, attached to the exact competition, ran the embedded archive on four NVIDIA L4 GPUs. Its captured certification summary reports 8/8 tasks completed, 7/8 resolved, 4/4 guard tasks passed, zero crashes/runtime errors/empty patches, and `gate_1c_passed: true`.
- The team endpoint for author `b14ckc4tmr` (team `16988111`) exposes selected submission `58784131` at public `0.18`, not `59254576`; the latter was reported as pending at closure and was not final-selected. The package includes Apache-2.0 `LICENSE.txt` and `NOTICE.txt`, so its source can be inspected/reproduced subject to those license terms and Kaggle model/data rules.

**Status:** Lawfully inspectable/reproducible as a lower-scoring research candidate; no path to rank 1 after closure.

### 5. Chandru/tamiltechno post-closure configuration report — inaccessible and unscored

- [Topic 765447: “Gemma 4 Developer Agent: a budget-aware SWE agent built with prompt and config”](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/765447).
- The post reports best public `0.15` / private `0.20` and links two kernel versions. Authenticated kernel pulls returned HTTP 403 for both; the post contains no attributable submission ID or archive hash.

**Status:** Unverified, inaccessible, and far below the terminal top; do not promote or copy into tracked submission code.

### Other screened public kernel

`jorgerome/gemmagraph-agent` ([kernel page](https://www.kaggle.com/code/jorgerome/gemmagraph-agent)) has no score or submission ID. Its observed run terminated with `NameError: name 'Dict' is not defined`; no output artifact was produced. It supplies no candidate evidence.

## Sponsor-review and reopening check

- [Topic 764490: host review request](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/764490) has one author follow-up (“silence”) and no organizer comment.
- Topic 764384 has many participant comments alleging that the first-place write-up games the evaluator. No comment is authored by the competition organizers. One participant comment (ID `3564039`) says “organizers have patched the scoring bug,” but this is an unverified participant statement, not an official ruling, regrade notice, or board update.
- [Topic 764835: “Never trust the public leaderboard”](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/764835), [Topic 765174](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/765174), and the newer topics `765389`, `765392`, `765409`, and `765447` contain no organizer ruling that reopens submissions or changes ranking.
- No official API/page checked in this audit exposed a reopened evaluation window, regrade result, disqualification, or final-board mutation.

## Recommended action

1. Treat the competition as closed. Do not upload, comment, change final selection, or alter `module/agents/current/` based on these unpaired public reports.
2. Preserve the current account evidence and the raw captures in `data/local/research/research-top1-20261206/`.
3. Monitor only the exact competition’s official rules, leaderboard, submissions, and discussion pages for a sponsor-authored state change. A sponsor-led disqualification/regrade/reopen is the only rule-supported route that could alter the published row.
4. If a sponsor explicitly reopens scoring, require a new official submission ID and score before considering either the Apache-licensed KO Ho Tin package or the Davis v19 provenance bundle. Neither currently supports a rank-1 claim.

**Conclusion:** As of the timestamp above, rank 1 is not lawfully reachable through participant action. The winner archive is inaccessible, the only high-score reproducible public artifact is 0.22, and no sponsor-led regrade/reopen has been published.
