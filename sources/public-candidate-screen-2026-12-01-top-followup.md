# Fresh top-kernel evidence screen — 2026-12-01

This read-only screen covered six public entries returned by the authenticated `gemma-4-developer-agent` code search. Pulled notebooks and outputs remain under ignored `data/local/research/followup-20261201-top/`; no sibling competition was opened or modified.

| Entry | Evidence | Decision |
| --- | --- | --- |
| `coltondowning/the-0-24-config-is-below-median` | Analysis of historical config variance; the locally resolved `34.8%` result is not a new official agent score | Analysis-only |
| `sankalpsthakur/gemma-4-agent-a-setting-change-looks-like-a-rerun` | 582 runs / 291 paired comparisons; unchanged bundles show score variation, but no attributable improved bundle or new submission | Score-noise evidence; do not promote |
| `kawh1111/g4-e4b-v3b` | 3,989-byte E4B package, SHA-256 `E2E2E830AD8C6B1BD7AB12BB2DEBA8C2B3FCD893F0C511C19E3A7454C4D0379F`; notebook says it is byte-identical to an older `0.08` config | Unscored rerun/package |
| `ranjeet258/gemma-4-forty-call-repair-with-edit-lora` | 42,542,592-byte adapter, SHA-256 `18D5E283824CEB2B85909EBDFD100166B79D4AA4205AD85A78BAD9EAF1CC4E53`; training evidence only, with no official evaluator matrix or submission ID | Research-only; do not submit |
| `purnimapathak15/score-gemma-4-agent-on-72-scorable-tasks` | CPU self-test and package compilation only; no GPU inference or competition score | Self-test only |
| `jnliang/gemma4-envfix-020x3` | Kernel fails because `scored_manifest.json` is missing | Failed run |

None of these entries clears the promotion gate: an official evaluator artifact or attributable competition submission is missing. Keep V5 `58729936` and Patchsmith `58883031` selected, and preserve the remaining submission slot.
