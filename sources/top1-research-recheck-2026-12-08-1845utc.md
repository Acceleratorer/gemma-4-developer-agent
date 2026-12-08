# Exact-competition top-1 research recheck — 2026-12-08 18:45 UTC

**Scope:** `gemma-4-developer-agent` only. The paper competition was not queried. This was a read-only audit; no submission, selection, or tracked candidate changed.

## Current official state

Authenticated Kaggle API calls still report the exact deadline as `2026-12-02 23:59 UTC`, `7,142` teams, and Accelra rank `2,521`. The final leaderboard view is unchanged: Yurnero is first at `0.34`, followed by `0.22`. Accelra's selected submissions are `58729936` (`0.18` public / `0.15` private) and `58883031` (`0.17` public / `0.15` private). Submission `59216796` is `COMPLETE` with a runtime-limit error and no score.

The current competition topic list has 484 topics. The newest exact-competition posts are participant write-ups `766063` (published `2026-12-08 16:26 UTC`) and `766054` (published `2026-12-08 16:07 UTC`). The host-review topic `764490` still has only participant comments through `2026-12-07 08:46 UTC`; the first-place write-up topic `764384` has participant comments through `2026-12-07 15:48 UTC`. Neither has a Kaggle Staff response, regrade, disqualification, or reopening announcement.

## New code screen

- `orel1986/auto-gemma-4-de-lb-0-22-3-tweaks-4-20261208` is an exact-competition, package-only notebook. It proposes 40 calls, an early exit after `submit_patch`, and task text pinned in the system prompt. Its two-cell notebook only builds a bundle; it has no execution output, official score, or submission ID. The embedded bundle digest is `a6c6460094d8` and is credited to the Apache-2.0 Budget-Fit baseline. This is a lawful research lead, not a promotion candidate.
- `navyadevadiga/gemma-4-agent-post-mortem-public-0-20-was-luck` is an exact-competition analysis notebook. It reports repeated-draw variance and a best public `0.20` / private `0.13`, but publishes no stronger scored bundle. It is useful evidence about noise, not a submission candidate.
- `vucongaaa/dar-unified-qa3-qa4-merged-train-half-epoch` appeared in the competition code listing but is a video QA training notebook with no Gemma agent or competition evaluator. It is an unrelated false positive and was excluded.

## Decision

The board is closed and no legitimate path can alter the rank today. Keep `module/agents/current/`, the selected submissions, and the final-selection records unchanged. Do not implement the winner's disclosed grader-spoof method. A future top-1 attempt would require an official reopen/regrade plus a licensed, paired, score-bearing candidate and a current official submission result; none exists now.

## Verification

- `KaggleApi.competition_leaderboard_view('gemma-4-developer-agent', page_size=100)`
- `KaggleApi.competitions_list(search='gemma-4-developer-agent')`
- `KaggleApi.competition_submissions('gemma-4-developer-agent', group=ALL/SELECTED/SUCCESSFUL)`
- `KaggleApi.competition_list_topics('gemma-4-developer-agent', sort_by='new', page=1)`
- `KaggleApi.competition_list_topic_messages(...)` and `forums_topic_show(...)` for `764384`, `764490`, and the newest topics
- `py -3.12 -m kaggle kernels list --competition gemma-4-developer-agent --sort-by dateCreated`
- Read-only pulls of the three newest surfaced notebooks into ignored `data/local/research/live-recheck-20261209/`
