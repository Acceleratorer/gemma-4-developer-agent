# Scope boundary — 2026-11-30

This workspace is only for the Kaggle competition **Gemma 4 Developer Agent**:

`D:\Code\Kaggle\competitions\Gemma 4 Developer Agent`

No files outside that directory were modified during the cleanup or documentation work.

## Sibling competition folders found

These folders are separate workspaces and remain untouched:

| Folder | Evidence from inventory | Action |
| --- | --- | --- |
| `AI Mathematical Olympiad - Progress Prize 3` | Git repository with AIMO notebooks | None; owner action required separately |
| `AI-UIT-competition` | Git repository with Chinese Translate and Sign Language projects | None |
| `arg-agi` | Git repository with ARC-AGI-3 agents, scripts, and tests | None |
| `Enveda CASMI 2026` | Separate eval/module/research workspace | None |
| `Google Quantum AI` | QCC workspace with `.venv`, experiments, and Kaggle assets | None |
| `Google%20Quantum%20AI` | One audit notebook; likely an accidental duplicate/URL-encoded folder | Owner should inspect before deleting |
| `NVIDIA Nemotron Model Reasoning Challenge` | Standalone notebooks and discussion notes | None |
| `Santa 2026 - The Elf Calculator` | Git repository with data/evals/module/research/src/tests | None |
| `Stanford RNA 3D Folding Part 2` | Git repository with RNA folding notebooks and README | None |
| `exp102-kernel` / `exp102-output*` | QCC experiment kernel and output folders; `exp102` metadata points to `google-verifiable-quantum-circuit-compilation` | Owner should archive or consolidate separately |

The screenshot also showed `Google Quantum AI` and `Google%20Quantum%20AI`; the latter is not part of Gemma and was deliberately not merged or cleaned.

## Inventory recheck — 2026-11-30

The sibling directory inventory was rechecked after the Gemma cleanup. The same non-Gemma folders remain outside this repository, including the URL-encoded `Google%20Quantum%20AI` duplicate and the `exp102-output*` QCC outputs. No files in those folders were changed; inspect or archive them separately if desired.

The read-only Git/status check also found pre-existing changes outside Gemma: `Santa 2026 - The Elf Calculator` has six modified/untracked paths, and `Stanford RNA 3D Folding Part 2` has one untracked photo. The QCC folders contain large local artifacts (`Google Quantum AI` is about `1.77 GB`; `exp102-output-final` is about `1.53 GB`). These are owner actions for their respective competitions; this workspace did not modify them.

## Gemma cleanup performed

Only Gemma-local scratch was removed: `.pytest_cache`, the aborted short-contract probe directory, empty output pulls, and an accidentally imported `exp-104` source audit. Tracked evidence, the official leaderboard archive, package sources, tests, and selected submissions were preserved.

## Retention manifest — 2026-12-01

The later cleanup removed only ignored scratch/cache trees and preserved the competition inputs, selected submission checks, latest leaderboard export, staged runner inputs, and tracked evidence. Historical notes may still mention deleted `data/local/research/` paths for provenance; see [`artifact-retention-2026-12-01.md`](artifact-retention-2026-12-01.md) for the exact retained categories and cleanup list.
