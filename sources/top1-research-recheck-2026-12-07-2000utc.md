# Exact-competition top-1 research recheck — 2026-12-07 20:00 UTC

**Scope:** `gemma-4-developer-agent` only. The separate paper competition was not queried or touched. This recheck made no submission, kernel restart, candidate promotion, or final-selection change.

## Current authoritative state

The authenticated Kaggle CLI still reports the exact competition deadline as `2026-12-02 23:59 UTC`, `7,142` teams, and Accelra at rank `2,521`. The final leaderboard view remains:

- Yurnero first at `0.34`;
- the next displayed scores at `0.22`;
- Accelra submission `58729936` at public `0.18` / private `0.15`;
- Accelra submission `58883031` at public `0.17` / private `0.15`;
- Accelra submission `59216796` `COMPLETE` with blank scores after the runtime-limit failure.

The exact topic list is unchanged through the latest visible post on `2026-12-07`. Topic `764384` (Yurnero's first-place write-up) and topic `764490` (participant integrity request) have participant comments but no Kaggle Staff ruling, regrade, disqualification, or reopening announcement. The winner's disclosed grader-spoof approach is not a legitimate candidate path and was not implemented.

## Lead A — Yusuke Togashi, licensed baseline family

Topic [764419](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/764419) is authored by Yusuke Togashi. The public leaderboard export maps the author to team `17144940`, public rank `402`, public score `0.20`. The author's Apache-2.0 dataset [gemma4-developer-agent-configs](https://www.kaggle.com/datasets/yusuketogashi/gemma4-developer-agent-configs) contains:

- dataset archive SHA-256 `aabb28ed8229db153232ce2ecf204bbd2f83dda86630314116f423d3f46ea4c2`;
- an Apache-2.0 `LICENSE`;
- the four-file `02_anchor_31b_7min` candidate (`agent.yaml`, `eval_config.yaml`, `configs/sampling.yaml`, `prompts/system.md`);
- `submissions.csv`, which records self-published submission `57752956` for that candidate at public `0.20` / private `0.18`, plus the author's final-board report of rank `107 / 7,142`.

The companion Apache-2.0 [local-eval kit](https://www.kaggle.com/datasets/yusuketogashi/gemma4-developer-agent-local-eval-kit) is also available. It provides verifier/environment material, not a paired 53-task core and 18-task holdout result for this candidate. The archive is therefore a lawful future research lead, but not enough evidence to replace `module/agents/current/`, especially after competition closure.

## Lead B — Zhibo Lin, variance study and two-stage architecture

Topic [764968](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/764968) is authored by Zhibo Lin. The public leaderboard export maps the author to team `17168038`, public score `0.18`. The licensed MIT repository [gemma4-swe-agent-systems](https://github.com/LE0-Lin/gemma4-swe-agent-systems) is commit `36912ab` and contains the published declarative `two_stage_asym_v3` configuration plus aggregated results.

The repository reports `18` official runs, including a repeated `StructuredWorkflow_28Calls_Temp02` archive with prefix `451ff6833a79`, public/private values ranging from `0.12/0.13` to `0.18/0.18`, and a reported preliminary private rank of `148`. It does not publish an exact submission ID or the scored archive itself. The public `two_stage_asym_v3` source validates as an eight-file bundle; a deterministic local build has SHA-256 `7bf4cd087415cc603c157521b70dab974c96df7b245c9560a6154101f8927a27`, which does not match the reported scored archive prefix. There is no paired evaluation against our frozen 53-task core and 18-task holdout, so this remains provenance and variance evidence rather than a promotion candidate.

## Decision

Keep `module/agents/current/`, selected submissions `58729936` and `58883031`, and the repository's final-selection record unchanged. No legitimate participant action can change the closed leaderboard today. The only remaining route to a different rank would be an official sponsor-led review/regrade/reopen, and no such action is currently published.

All downloaded datasets, topic captures, the GitHub checkout, and generated comparison ZIP are under ignored `data/local/research/live-recheck-20261207/`.

## Verification

Read-only checks run:

- `py -3.12 -m kaggle competitions leaderboard gemma-4-developer-agent --show`;
- `py -3.12 -m kaggle competitions submissions gemma-4-developer-agent`;
- `py -3.12 -m kaggle competitions list -s gemma-4-developer-agent --format json`;
- authenticated topic pulls for `764384`, `764490`, `764419`, and `764968`;
- Apache-2.0 dataset extraction/license inspection;
- MIT repository clone and `validate_bundle.py` on `two_stage_asym_v3`.

