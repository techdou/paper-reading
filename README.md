# Paper Reading Skill | 论文协作阅读 Skill

[English](#english) | [中文](#中文)

---

<a id="english"></a>
## English

A portable Agent Skill for **purpose-first paper interpretation** and structured long-form HTML generation. Point it at a concrete paper (PDF / arXiv / repo / report) and it produces an annotated, navigable HTML dashboard with formula cards, SVG/Mermaid diagrams, and an annotation write-back bridge.

### What it does

- Interprets a specific paper into a purpose-first explanation (not a literature search tool)
- Renders structured long-form HTML with KaTeX formulas and Mermaid diagrams
- Supports annotation write-back via a local bridge script
- Validates output HTML against a strict contract before delivery

### When to use

- "Help me read this paper"
- "Explain this arXiv preprint"
- "Turn this repo's README into a paper-style explainer"
- You have a concrete paper/material in hand and want structured understanding

### Project structure

```text
paper-reading/
├── SKILL.md                         Routing rules and hard constraints
├── agents/openai.yaml               OpenAI/Codex display and default prompt
├── docs/01-paper-prompt.md          Paper interpretation methodology
├── docs/02-html-contract.md         HTML collaboration contract
├── docs/03-layout-standard.md       Page layout standard
├── docs/04-katex-setup.md           KaTeX formula rendering integration
├── docs/05-mermaid-diagrams.md      Mermaid UML diagram integration
├── examples/minimal-paper.html      Minimal runnable HTML example
└── scripts/
    ├── bridge.py                    Local annotation write-back script
    └── validate_paper_html.py       HTML quality validation script
```

---

<a id="中文"></a>
## 中文

可移植 Agent Skill，用于**目的导向的论文解读**与结构化长文 HTML 生成。指向一篇具体论文（PDF / arXiv / repo / 报告），产出带批注、可导航的 HTML 看板，包含公式卡片、SVG/Mermaid 图，以及标注回写桥接。

### 核心功能

- 把具体论文解读为目的优先的解释（不是文献检索工具）
- 渲染结构化长文 HTML，支持 KaTeX 公式与 Mermaid 图
- 通过本地桥接脚本支持标注写回
- 交付前按严格契约校验输出 HTML

### 触发场景

- "帮我读这篇论文"
- "解释一下这个 arXiv 预印本"
- "把这个 repo 的 README 做成论文式讲解"
- 手头有具体论文/材料，想要结构化理解

---

## Provenance & License | 来源与协议

This skill is **forked and adapted** from [`Agentchengfeng/paper-reading-skills`](https://github.com/Agentchengfeng/paper-reading-skills) by **成峰 / AI产品自由**, licensed under **Apache License 2.0**.

本 skill **fork 并改编自** [`Agentchengfeng/paper-reading-skills`](https://github.com/Agentchengfeng/paper-reading-skills)，原作者 **成峰 / AI产品自由**，遵循 **Apache License 2.0** 协议。

See [LICENSE](./LICENSE) and [NOTICE.md](./NOTICE.md) for full terms.
