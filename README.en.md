# Paper Reading Skill

<!-- techdou-show:begin -->

[简体中文](README.md)

![Paper Reading Skill project illustration](.github/readme/techdou-show.webp)

<!-- techdou-show:end -->

Read a specific research paper with its evidence in view. Explain the problem, the method, and the claims supported by the experiments. Compare a small set of named papers, or turn the reading into a lab-meeting explanation, teaching notes, or a reproduction checklist.

## Scope

Provide a PDF, paper title, digital object identifier (DOI), arXiv page, or official paper page and say what you want to understand. Ask for a quick assessment or a close look at a figure, equation, training objective, baseline, ablation, or reproducibility risk.

> Explain Figure 2 from input to output, then point me to the experiment that tests this part of the design.

Use [research-paper-hub](https://github.com/techdou-cli/research-paper-hub) for multi-step workflows spanning search, close reading, and writing. Broad discovery, batch collection, standalone citation verification, full-paper translation, general writing, standalone code review, formal peer-review drafting, and general web development have separate workflows.

## Reading method

Start with the paper and check page renders and supplements where needed. Consult the official code to confirm configuration, preprocessing, implementation, or reproducibility details. State which version you read and distinguish author claims, evidence in the paper, facts confirmed in the code, and inference. Mark what cannot be verified. Choose a quick assessment, close reading, or focused audit according to the question.

## Installation

Copy the complete directory into a skill location recognized by your Agent Skills client and use [SKILL.md](SKILL.md) as the entry point. Reading requires a specific paper or source. Python 3 is needed for the optional validators and local HTML bridge.

## Repository layout

- [Reading workflow](references/reading-workflow.md), [output contracts](references/output-contracts.md), and [evidence quality](references/evidence-quality.md)
- [Remote sensing checks](references/remote-sensing.md)
- [Minimal HTML example](assets/minimal-paper.html), [HTML contract](references/html-contract.md), and [layout](references/html-layout.md)
- [KaTeX formulas](references/katex.md) and [Mermaid diagrams](references/mermaid.md)
- [Agent metadata](agents/openai.yaml) and [routing regression cases](evals/evals.json)

## Validation

Run from the skill root:

~~~bash
python scripts/validate_skill.py . --json
python tests/smoke_test.py
python scripts/validate_paper_html.py assets/minimal-paper.html --contract --strict --json
~~~

If you already have the Agent Skills reference validator, you can also run `skills-ref validate .`.

## HTML bridge

To deliver a reading page, start with the [minimal example](assets/minimal-paper.html). Replace the paths and local token placeholder with your own values.

~~~bash
python scripts/bridge.py \
  --page /absolute/path/to/paper.html \
  --log /absolute/path/to/requests.jsonl \
  --token <local-token>
~~~

The bridge binds to `127.0.0.1` by default. A local token is required when binding outside loopback. Browser origins default to `null` and the current port on `127.0.0.1` or `localhost`. The bridge records annotation requests in a local log. The agent handles explanations separately. Keep API keys out of the HTML.

## Version

Current version **1.1.0**. See the [changelog](CHANGELOG.md).

## License and attribution

Adapted from [Agentchengfeng/paper-reading-skills](https://github.com/Agentchengfeng/paper-reading-skills) by 成峰 / AI产品自由. Licensed under [Apache-2.0](LICENSE). Keep the license and attribution in [NOTICE](NOTICE.md) when redistributing.
