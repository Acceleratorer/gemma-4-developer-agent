# Exact-competition top-1 research recheck — 2026-12-08 20:30 UTC

**Scope:** `gemma-4-developer-agent` only. The paper competition was not queried. This was a read-only audit; no submission, selection, or tracked candidate changed.

## Official state

Kaggle still reports deadline `2026-12-02 23:59 UTC`, `7,142` teams, Accelra rank `2,521`, and the same final leaderboard top: Yurnero `0.34`, then `0.22`. Accelra's selected submissions remain `58729936` (`0.18` public / `0.15` private) and `58883031` (`0.17` public / `0.15` private). `59216796` is complete with a runtime-limit error and no score.

The competition topic list increased to 485. New topic `766114` is Aditya Chauhan's post-mortem (best public `0.18`, final private `0.15`, and two unselected runs reported at `0.18` private). New topics `766063` and `766054` are an open repair-task release and a 251st-place write-up. None is an organizer decision. Topic `764490` still ends with participant comments on `2026-12-07 08:46 UTC`; topic `764384` still ends with participant comments on `2026-12-07 15:48 UTC`. There is no host response, regrade, disqualification, or reopened window.

## New code and write-up screen

- `bahadirkusat/gemma-4-when-public-leaderboards-mislead` is an exact-competition audit notebook. It uses two author-reported E4B rows (`0.06` public / `0.12` private and `0.06` / `0.01`) and explicitly says they are not independently audited. It contains no stronger bundle, official submission ID, or reproducible score.
- `habanwer/4deva-race-s34-v53` is a diagnostic notebook embedding the existing race v5.3 package (`submission_sha256=cb47c65f53ca772e5403fd02423889769fe5b1ed42b263203908a1c4bbfa1a2c`). It contains no execution output or leaderboard score and does not improve the candidate.
- Tanjil's topic `766054` reports an unmodified public baseline at `0.18` public / `0.18` private and a prompt variant at `0.20` / `0.15`, but supplies no submission ID or archive. Treat the private `0.18` as self-reported evidence only.

The pulled notebook hashes are preserved under ignored `data/local/research/live-recheck-20261209/`: Bahadir `db43c443415ccc756c60b328013c73c5c4f0d92bab9aad5a11a9751be92f7853`; Shehab `bfc1ab3a673af8be18c5fcab7e9700a90e0ab26f0e08d2f007944cc21b85e983`.

## Decision

The same closed-board blocker remains. These reports add research context but no lawful, score-bearing replacement and no route to alter the final rank. Keep the current agent and selected submissions unchanged. Do not implement the disclosed grader-spoof approach.

## Verification

- `KaggleApi.competitions_list(search='gemma-4-developer-agent')`
- `KaggleApi.competition_leaderboard_view('gemma-4-developer-agent', page_size=20)`
- `KaggleApi.competition_submissions('gemma-4-developer-agent', group=ALL)`
- `KaggleApi.competition_list_topics('gemma-4-developer-agent', sort_by='new', page=1)`
- `forums_topic_show(764384)`, `forums_topic_show(764490)`, and `forums_topic_show(766114)`
- `py -3.12 -m kaggle kernels list --competition gemma-4-developer-agent --sort-by dateCreated --page-size 20`
- Read-only pulls of Bahadir and Shehab notebooks into ignored `data/local/research/live-recheck-20261209/`
