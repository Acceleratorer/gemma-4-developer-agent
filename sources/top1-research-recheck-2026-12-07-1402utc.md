# Exact-competition top-1 research recheck — 2026-12-07 14:02 UTC

**Scope:** gemma-4-developer-agent only. The separate paper competition was not queried. This recheck made no submission, final-selection change, comment, kernel restart, or candidate promotion.

## Current authoritative state

- kaggle competitions leaderboard --show still reports Yurnero first at 0.34, followed by 0.22.
- Accelra remains below the terminal leader: submission 58729936 is public 0.18 / private 0.15; 58883031 is public 0.17 / private 0.15; 59216796 is complete with blank scores after the runtime-limit failure.
- The public export captured at this recheck has 7,142 rows. The account row is rank 2,521 in the authenticated competition metadata.
- tuyennguyen21pt/mainmainmain remains KernelWorkerStatus.RUNNING. It has no exposed score, submission ID, or evaluator output; it was not restarted.
- The submission deadline remains 2026-12-02 23:59 UTC. The checked topic list has no organizer-authored reopen, regrade, disqualification, or leaderboard mutation.

## New score-bearing research leads

### Jessersant — licensed and reproducible

Topic 765599 reports a stable single-agent configuration:

- public best 0.18, final private 0.17;
- eight-minute task budget, 28 tool calls, 300-second command timeout;
- temperature 0.7, thinking budget 2048;
- no graph tools; early edit discipline; six standard harness tools;
- the complete configuration and ablations are published in the Apache-2.0 dataset [Gemma 4 Developer Agent — 527th Bronze Solution](https://www.kaggle.com/datasets/jessersant/gemma4-dev-agent-bronze-solution).

Authenticated leaderboard evidence maps jessersant to team 17040395, public row 0.18, and submission 58510416. The downloaded dataset is stored only under ignored research storage:

- dataset archive SHA-256: 1d9a66e01af5a65308e56ab7cd1840050150a4be7002dfc0c4e2139e3ea902e3;
- agents/cortex-budget8/ is a four-file candidate;
- the archive includes LICENSE with Apache-2.0 terms.

This is the strongest lawful new candidate signal in this recheck, but it is still an external single-team report without a paired local evaluation against our frozen 53-task core and 18-task holdout. The competition is closed, so it cannot change the current leaderboard. Do not copy it into module/agents/current/ or select it as a final submission.

### Narenthira Balaji — higher reported private score, no redistribution license

Topic 765616 reports a v14-based configuration at public 0.17, private 0.18, rank 247/7,142. Authenticated leaderboard evidence maps the author to team 17176355, public submission 58946754 at 0.17.

The public kernel narenthirabalaji/gemma4-submission packages a four-file archive with SHA-256 1c75934281f0bebc75ca0638e55e32da4b85021ca9ca97a10092d452e6be2b50, but its log says official model compilation and leaderboard scoring were not run. The pulled source has no explicit redistribution license. Keep it as read-only provenance; do not copy it into the tracked candidate pool.

## Other exact-competition screens

- orel1986/auto-gemma-4-de-lb-0-22-3-tweaks-4-20261207: package-only archive, no score or evaluator output. Authenticated mapping is team 17415514, submission 59047629, public 0.17; no explicit license in the bundle.
- habanwer/gemma4-deva-l3-h17-race52: diagnostic run around an embedded late V5.2 archive; it includes repeated context-limit errors and no new attributable score. The author’s public row is team 16959355, submission 57182692, public 0.18.
- coltondowning/the-0-24-config-is-below-median: analysis-only notebook. The author’s authenticated row is team 17409956, submission 59089814, public 0.18; the notebook does not supply a new agent score or archive.
- mobeenfatimah/gemma-4-budget-aware-coding-agent: package-only output explicitly says official compilation and leaderboard scoring were not run. Its public row is team 16952642, submission 59199584, public 0.15.
- praneethkajjam/gemma-4-developer-agent-submission: execution fails with NameError: name 'arrow_upwardarrow_downwarddelete' is not defined.
- yarravivek/gemma-4-agent-anatomy-of-the-129-practice-tasks: analysis of published runs, with no candidate archive or new leaderboard score.

All pulled notebooks, outputs, topic captures, and the Apache-licensed dataset are under ignored data/local/research/live-recheck-20261207/.

## Integrity and reopening check

The latest discussion list includes new participant write-ups (765493, 765536, 765538, 765599, 765616) and a user report of an unranked late submission (765586). None is an organizer decision. The host-review topic 764490 still has no organizer response, and the first-place discussion 764384 contains participant comments only. The only legitimate route that could alter the closed rank is a sponsor-led review/regrade/reopen; no such action is published.

## Decision

Keep module/agents/current/, the selected IDs 58729936 and 58883031, and the repository’s final-selection record unchanged. The Apache-2.0 Jessersant bundle is a future research lead if the sponsor reopens scoring, but it does not provide a path to rank 1 today.

**Verified conclusion:** rank 1 has not been achieved, and no legitimate participant action is currently available to obtain it after closure.

## Final live poll — 2026-12-07 15:46 UTC

The same authenticated commands were rerun after the research screen: Yurnero remains first at 0.34, Accelra's six submissions and scores are unchanged, and tuyennguyen21pt/mainmainmain remains KernelWorkerStatus.RUNNING. No regrade, reopening, final-selection mutation, or new score appeared.

