# Prompt Template for LLM-Based Resource Scaling of Telco Applications in Cloud-Fog Computing

This repository accompanies the paper *A Self-Adaptive and Autonomous System with Prompt Engineering for Telco Applications in Cloud-Fog Computing*. It contains the prompt template listed in **Appendix A** of the paper, an explanation of each of its eight blocks, and pseudocode of the MAPE-K components that use the template.

## Contents

| Path | Description |
|---|---|
| [`prompt/prompt_template.txt`](prompt/prompt_template.txt) | Complete prompt template, identical to Appendix A |
| [`docs/`](docs/) | One page per block: the block's prompt text and its explanation |
| [`pseudocode/MAPE-K.md`](pseudocode/MAPE-K.md) | Pseudocode of the MAPE-K components |

## Template structure

The blocks follow the same order and division as Sections 3.3.1–3.3.8 of the paper.

| # | Block | Paper section | Template lines | Explanation |
|:-:|---|:-:|:-:|---|
| 1 | `<<<FINAL_ENFORCEMENT>>>` | 3.3.1 | [L1–L13](prompt/prompt_template.txt#L1-L13) | [01_final_enforcement.md](docs/01_final_enforcement.md) |
| 2 | `<system_role>` | 3.3.2 | [L16–L18](prompt/prompt_template.txt#L16-L18) | [02_system_role.md](docs/02_system_role.md) |
| 3 | `<primary_objective>` | 3.3.3 | [L20–L24](prompt/prompt_template.txt#L20-L24) | [03_primary_objective.md](docs/03_primary_objective.md) |
| 4 | `<applications_domain_knowledge>` | 3.3.4 | [L26–L43](prompt/prompt_template.txt#L26-L43) | [04_applications_domain_knowledge.md](docs/04_applications_domain_knowledge.md) |
| 5 | `<scaling_decision_framework>` | 3.3.5 | [L45–L52](prompt/prompt_template.txt#L45-L52) | [05_scaling_decision_framework.md](docs/05_scaling_decision_framework.md) |
| 6 | `<analysis_data>` | 3.3.6 | [L54–L64](prompt/prompt_template.txt#L54-L64) | [06_analysis_data.md](docs/06_analysis_data.md) |
| 7 | `<<<ABSOLUTE_OUTPUT_CONSTRAINTS>>>` | 3.3.7 | [L66–L81](prompt/prompt_template.txt#L66-L81) | [07_absolute_output_constraints.md](docs/07_absolute_output_constraints.md) |
| 8 | `<valid_examples>` | 3.3.8 | [L83–L96](prompt/prompt_template.txt#L83-L96) | [08_valid_examples.md](docs/08_valid_examples.md) |

## Citation

Citation details will be added after the paper is published.

## License

This work is licensed under the [Creative Commons Attribution-NonCommercial 4.0 International License](https://creativecommons.org/licenses/by-nc/4.0/) (CC BY-NC 4.0). See [LICENSE](LICENSE) for the full text.
