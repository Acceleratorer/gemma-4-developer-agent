# Fresh public candidate screen — 2026-12-02 12:51 UTC

Scope: the **Gemma 4 Developer Agent** competition only. The screen used the authenticated Kaggle CLI competition-code listing and downloaded outputs into ignored `data/local/research/fresh-20261202-1251/`. No sibling competition was opened or modified.

## Results

| Kernel | Fresh output | Decision |
| --- | --- | --- |
| `ppksamy/getting-started-gemma-4-developer-agent-37765b` | Notebook conversion output only | No evaluator or score |
| `praneethkajjam/gemma-4-developer-agent-submission` | Papermill execution failed with `NameError: arrow_upwardarrow_downwarddelete` | Not a usable candidate |
| `allankipruto/getting-started-gemma-4-developer-agent` | Notebook conversion output only | No evaluator or score |
| `evgendvorkin/gemma-4-3-agents-33-experiments` | Nine-file archive, SHA-256 `9053722b005d220e61839b49d24c83cfa7ba6e7c8ed1df251892ae6633cea221` | Package/experiment evidence only; no official evaluator matrix or attributable submission |
| `matterhorn3838/gemma-4-superagent` | Four-file archive, SHA-256 `7a21fb83169eab1457e1273bd97436bec3fe9bf73edaaf43cf4bf8080a101010` | Build completed after `adk-submission` install failed; runtime unverified |
| `adilshamim8/the-gemma-4-developer-agent-101` | Four-file archive, SHA-256 `d7ebd12b69b3fa56bd782a3a9d3b250cabae2322594b76c1bbfe1623101ccfca`; static checks `33/33` | Static package verification only; report explicitly says Kaggle score not claimed |

The `matterhorn3838` hash is recorded exactly as returned by the local SHA-256 command; its archive contains only `agent.yaml`, `configs/sampling.yaml`, `eval_config.yaml`, and `prompts/system.md`. The `evgendvorkin` archive contains `LICENSE.txt`, `NOTICE.md`, `agent.yaml`, `configs/sampling.yaml`, `contrast.yaml`, `eval_config.yaml`, `prompts/contrast.md`, `prompts/system.md`, and `repair.yaml`.

## Decision

None of these fresh entries clears the promotion gate: an attributable official score or evaluator matrix plus comparable 31B evidence. Keep V5 submission `58729936` and Patchsmith submission `58883031` selected. Do not spend the remaining upload allowance on these unscored packages. Submission `59216796` remains the only pending score-bearing experiment under direct observation.
