# Public top archive audit — 2026-12-01 16:32 UTC

This audit covers only the `gemma-4-developer-agent` competition.

## New public notebooks

- **Adil Shamim — `the-gemma-4-developer-agent-101`**: the notebook builds a four-file 31B package and reports `33/33` static checks, archive SHA-256 `d7ebd12b69b3fa56bd782a3a9d3b250cabae2322594b76c1bbfe1623101ccfca`, and a prompt without graph tools. Its own verification report marks official compilation, runtime verification, and Kaggle scoring as pending/not claimed. The package is therefore a useful static comparison, not a score-bearing replacement.
- **P.Priyadarshan — `getting-started-gemma-4-developer-agent-37765b`**: the CPU notebook is a graph-search and dependency/source-layout experiment. Its output log contains no evaluator matrix, submission ID, or leaderboard score.

The Adil package differs from the selected current package in agent name, prompt, and graph-tool declaration, but there is no paired core/holdout result to justify promotion.

## Top `0.24` submission archives

Authenticated `team-submissions` checks mapped several public top rows to submission IDs including `56897294`, `57402375`, `57440471`, `57650542`, `57681855`, `57751016`, `57806448`, and `57935196`. Downloading each archive through Kaggle returned `403 Forbidden` with the competition access gate. No source, license, or archive hash can therefore be linked to those scores.

## Decision

Keep V5 `58729936` and Patchsmith `58883031` selected. Do not spend the remaining upload slot on an unscored static package or an inaccessible top-row archive. The temporary pulls used for this audit were removed after recording hashes and status.
