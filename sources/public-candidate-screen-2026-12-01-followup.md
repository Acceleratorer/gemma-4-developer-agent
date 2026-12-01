# Public candidate follow-up — 2026-12-01

This screen was scoped to the `gemma-4-developer-agent` search results and used only ignored `data/local/research/` files.

## Asterios — false positive from another competition

- Notebook: `asteriospanoras/gga-the-0-36-agent-explained-in-pictures`
- Its `kernel-metadata.json` declares `competition_sources: ["generalist-gaming-agent"]`, not Gemma 4 Developer Agent.
- The 0.36 board is a 32-game real-time gaming benchmark with Qwen and scripted game solvers. It has no Gemma repository-repair bundle.

**Decision:** exclude it completely. It is unrelated competition evidence and was not copied, evaluated, submitted, or added to the candidate set.

## Lucifer — same-bytes audit, no new scored candidate

- Notebook: `lucifer19/same-bytes-two-scores-gemma-4-agent-lab`
- Its metadata does attach `gemma-4-developer-agent` and the output contains source ZIPs plus an experiment card.
- The selected V8 bundle hash is `3e84a4b47de1d61f278c3d6c118f3610fd01528dac3bf992b3c26788079eecd5`; it changes only `prompts/system.md` relative to its V5 sample.
- The notebook explicitly records `model_inference_ran: false`, `new_paired_agent_runs: 0`, and no V8 score. Its 0.22/0.24 values are historical author or parent-bundle records; the locally validated sample recipe is `0.17` and its anchor is `0.13`.
- The notebook's own public score spread for identical bytes is `0.09`, so a single historical public draw is not a reliable promotion gate.

**Decision:** retain as provenance about score noise, but do not promote or submit V8. No model inference, paired evaluator matrix, or attributable new submission exists.

## Current board snapshot

The authenticated leaderboard download at `2026-12-01 14:19:24 UTC` has `7,164` rows. The public top is `0.24`; Accelra is team `17349154`, rank `2,131`, at `0.18`. The archive SHA-256 is `9a9c9768f10393b3fc171286cbfebb8e73413c3ba7ab8111b46cd89cd05690c6`.

The five Accelra submissions remain `COMPLETE`, with private scores blank. V5 `58729936` and Patchsmith `58883031` remain the selected final pair.
