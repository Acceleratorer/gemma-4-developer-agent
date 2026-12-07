# Public kernel screen — 2026-12-07 09:03 UTC

This screen stays within the exact `gemma-4-developer-agent` competition. The separate paper track was not queried.

## Fresh terminal state

- Authenticated `leaderboard --show` still returns Yurnero first at `0.34`, followed by `0.22`.
- Accelra submissions remain unchanged: `58729936` public `0.18` / private `0.15`, `58883031` public `0.17` / private `0.15`, and `59216796` complete with blank scores after the runtime-limit failure.
- No new submission ID, score, final-selection mutation, regrade, or reopened window appeared.

## New exact-competition kernels

### Orel — 40-call/task-pinning configuration

`orel1986/auto-gemma-4-de-lb-0-22-3-tweaks-4-20261206` is attached to the exact competition and is `COMPLETE`. Its pulled notebook describes three configuration changes: 40 tool calls, immediate exit after `submit_patch`, and appending the full task statement so it survives context compaction. The embedded four-file archive contains no score, submission ID, or evaluator output; the notebook credits the Budget-Fit public source and does not provide an explicit redistribution license. Keep it as read-only research under `data/local/research/live-recheck-20261207/kernel-screen-correct/`; do not copy it into `module/agents/current/`.

### Tuyen — live run

`tuyennguyen21pt/mainmainmain` is attached to the exact competition and remained `KernelWorkerStatus.RUNNING` at this check. No output, score, or submission ID was exposed. Do not restart it; poll the same handle only if a later state check is needed.

### Akshay — failed E4B diagnostic

`akshbhu/e4b-ranked-chunk-search-a-fix-check` is attached to the exact competition but is `KernelWorkerStatus.ERROR`. Its source is a 46-task E4B ranked-chunk diagnostic, not an attributable scored submission; no score or submission ID is present.

### Navya — post-mortem only

`navyadevadiga/gemma-4-agent-post-mortem-public-0-20-was-luck` is a CPU analysis notebook about public/private variance and budget logs. It contains no agent bundle or new competition score.

## Decision

The Orel configuration is a useful hypothesis for a future evaluator, but it has no score-bearing provenance and the competition is closed. Keep the current candidate and final selection unchanged. The Tuyen run remains the only live handle; no participant action can change the closed final rank without an official sponsor regrade or reopening.
