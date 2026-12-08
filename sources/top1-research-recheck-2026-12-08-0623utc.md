# Exact-competition top-1 research recheck — 2026-12-08 06:23 UTC

**Scope:** `gemma-4-developer-agent` only. The paper competition was not queried. This was a read-only audit; no submission, selection, kernel, or candidate source changed.

## Current board and reopening status

Authenticated Kaggle checks still show the exact competition deadline as `2026-12-02 23:59 UTC`, `7,142` teams, Accelra rank `2,521`, and the final view led by Yurnero at `0.34`, followed by `0.22`. Accelra's scored submissions remain `58729936` public `0.18` / private `0.15` and `58883031` public `0.17` / private `0.15`; `59216796` is `COMPLETE` with blank scores after its runtime-limit failure.

The latest visible messages in topic `764384` are participant comments through `2026-12-07 15:48 UTC`; topic `764490` has participant comments through `2026-12-07 08:46 UTC`. Neither topic has a Kaggle Staff ruling, regrade, disqualification, or reopening announcement.

## Final-runner archive screen

The authenticated `team-submissions` endpoint maps the final-view rows to these public submission IDs:

| Final-view team | Final-view score | Public submission | Public score | Archive download |
| ---: | ---: | ---: | ---: | --- |
| `16948405` Yurnero | `0.34` | `59220551` | `0.25` | HTTP `403` |
| `16986834` zegggg | `0.22` | `57541748` | `0.17` | HTTP `403` |
| `17360747` Frank G. | `0.22` | `58462149` | `0.15` | HTTP `403` |
| `17347550` SkyeWalk | `0.22` | `58740003` | `0.18` | HTTP `403` |
| `17022901` Neo Juan | `0.20` | `56894584` | `0.13` | HTTP `403` |

This screen removes the remaining direct archive route for the terminal top rows. The public/private score differences are expected from the two leaderboard views; they do not identify a reproducible private candidate. No legitimate replacement can be submitted after the closed deadline.

## Decision

Keep `module/agents/current/`, selected submissions `58729936` and `58883031`, and all final-selection records unchanged. Do not use the winner's disclosed grader-spoof method. Rank 1 remains unattained and cannot be claimed from the current evidence.

## Verification

- `py -3.12 -m kaggle competitions leaderboard gemma-4-developer-agent --show`
- `py -3.12 -m kaggle competitions submissions gemma-4-developer-agent`
- `py -3.12 -m kaggle competitions list -s gemma-4-developer-agent --format json`
- `py -3.12 -m kaggle competitions team-submissions <team-id> --format json` for the five final-view teams above
- `py -3.12 -m kaggle competitions submission-download <submission-id>` for all five mapped IDs and winner `59220551` (each returned HTTP `403 Forbidden`)
- authenticated topic pulls for `764384` and `764490`

