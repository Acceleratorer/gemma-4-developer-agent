# Public kernel screen — 2026-11-30 00:10 UTC

This is a bounded follow-up to the authenticated [competition code page](https://www.kaggle.com/competitions/gemma-4-developer-agent/code). The two search hits below were pulled with the vendored Kaggle CLI and inspected at the source, output, and archive levels. Neither supplies a score-bearing evaluator matrix or a submission ID that can be mapped to its archive.

## Hitarth Jain — What Took LB 0.12 → 0.24

Notebook: [hitarthjain0/gemma-4-agent-what-took-lb-0-12-0-24](https://www.kaggle.com/code/hitarthjain0/gemma-4-agent-what-took-lb-0-12-0-24)

- Source notebook: `17,548` bytes, SHA-256 `32c11ef211d7cbea367fa3af9f3a8542014f6441dfe219ca1480739ffca0dc20`.
- Output archive: `1,386` bytes, SHA-256 `1b7b0e901b3b81ac5668d998e59f3cfe5311d930b269689edf4a47eaad2679c5`.
- The archive is a four-file Gemma 4 31B package with six core tools, a 28-call/eight-minute budget, and a contract-first early-edit prompt. The notebook is an analysis and package builder; its output log has no evaluator summary, task matrix, submission ID, or official leaderboard result.
- The notebook's historical `0.24` discussion is therefore not attributable to this exact archive. The contract-first idea is already represented by the staged local `short-contract-v1` candidate, so this pull does not justify a duplicate candidate or a submission.

## Navya Devadiga — Gemma4 SWE Agent T8 Static

Notebook: [navyadevadiga/gemma4-swe-agent-t8-static](https://www.kaggle.com/code/navyadevadiga/gemma4-swe-agent-t8-static)

- Source notebook: `14,687` bytes, SHA-256 `0853b9e4e33621e73278236bdb630e78d19e2186c1a06622058edc53fd20e861`.
- Output archive: `3,525` bytes, SHA-256 `6df2bb545032f5ccc33dd30e5a65abaac4afe4784d30bf7317f202f06b6ddb97`.
- The notebook is a static four-file builder. Its prose reports two public draws, `0.20` and `0.15`, for the same T8 configuration, but exposes no submission ID or evaluator artifact linking either draw to this archive.
- T8 keeps 25 calls, eight minutes, 240-second command timeouts, and a 256-token thinking budget. This is useful noise/provenance evidence, not a verified replacement for the selected V5/Patchsmith pair.

## Decision

Keep V5 submission `58729936` and Patchsmith submission `58883031` selected. Do not spend the remaining submission slot on either package. The pulled files remain under ignored `data/local/research/` and are not imported into the public repository.
