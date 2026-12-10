# Exact-competition top-1 research recheck — 2026-12-10

**Scope:** `gemma-4-developer-agent` only. The paper competition was not queried. This was a read-only recheck; no submission, kernel restart, candidate promotion, or final-selection change was made.

## Official state at 2026-12-10 07:10 UTC

- Competition metadata still reports the final deadline as `2026-12-02 23:59 UTC`, `7,142` teams, and Accelra at rank `2,521`.
- The final leaderboard is unchanged: Yurnero (`16948405`) is first at `0.34`; the next displayed score is `0.22`.
- Accelra's scored submissions remain `58729936` (`0.18` public / `0.15` private) and `58883031` (`0.17` public / `0.15` private). `59216796` is `COMPLETE` with blank scores after the runtime-limit failure.
- `competition submission-limits --json` returns `numTotal: 6` and `numAllowedNow: 100`. This is quota metadata, not evidence that the closed competition has reopened.

## Organizer and participant activity

The exact-competition topic list now includes new participant write-ups (`766595`, `766445`, `766206`, `766114`, `766063`, and `766054`), but none supplies an attributable new scored archive. The first-place topic `764384` has participant comments through 7 December and no host ruling. The integrity request `764490` still has only two participant comments and no Kaggle Staff regrade, disqualification, reopening, or rank change.

## Newest code screen

| Kernel | Current status | Evidence | Promotion decision |
|---|---|---|---|
| `oporstone/e4b040-sys-submit` | `COMPLETE` | CPU notebook with one unexecuted cell; no output, score, or submission ID | Package-only; reject |
| `jorgerome/gemma-4-developer-agent` | `ERROR` | Exact competition source, but all notebook outputs are empty and no scored archive is present | Failed/unscored; reject |
| `mayakaripel/graphgemma-rl-fixed` | `ERROR` | Exact competition source and model inputs, but no execution output or attributable score | Failed/unscored; reject |
| `belalemadhussein/dis-chem` | `CANCEL_ACKNOWLEDGED` | Metadata points to `generalist-gaming-agent`, not this competition | Out of scope; reject |
| `orel1986/auto-gemma-4-de-lb-0-22-3-tweaks-4-20261209` | `COMPLETE` | 40-call/task-pinning bundle only; no official score or submission ID | Package-only; reject |
| `xuhorace/gemma-4-31b-bronze-agent-team-17146987` | `COMPLETE` | Apache-2.0, hash-matched archive tied to public submission `57401727` at `0.17` | Lawful reference, still far below `0.34` |

## Decision

The board is closed and no new lawful, score-bearing artifact or organizer action can change the rank. Keep `module/agents/current/`, selected submissions `58729936` and `58883031`, and the final-selection records unchanged. Do not implement the disclosed grader-spoof approach and do not claim top 1.

## Verification

- `py -3.12 -m kaggle competitions list -s gemma-4-developer-agent --csv`
- `py -3.12 -m kaggle competitions leaderboard gemma-4-developer-agent --show --csv`
- `py -3.12 -m kaggle competitions submissions gemma-4-developer-agent --csv`
- `py -3.12 -m kaggle competitions submission-limits gemma-4-developer-agent --json`
- `py -3.12 -m kaggle competitions topics list gemma-4-developer-agent --sort-by recent --format json`
- `py -3.12 -m kaggle competitions topics show 764384 --format json` and `764490`
- Status and metadata pulls for the four newest exact-code entries; source/output scan under ignored `data/local/research/live-recheck-20261210/`
