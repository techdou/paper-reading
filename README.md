# Paper Reading Skill

<!-- techdou-show:begin -->

[English](README.en.md)

![Paper Reading Skill 项目配图](.github/readme/techdou-show.webp)

<!-- techdou-show:end -->

围绕一篇已确定的论文做循证精读，解释它解决了什么问题、方法怎么运作、实验支持哪些结论。也可比较少量已点名的论文，或整理成组会讲解、教学笔记和复现清单。

## 适用范围

提供 PDF、论文标题、数字对象标识符（DOI）、arXiv 页面或官方论文页，并说明想看哪一部分。可快速判断是否值得精读，也可深入看指定图、公式、训练目标、基线、消融或复现风险。

> 帮我读这篇论文的 Figure 2，按输入到输出解释每一步，再指出哪组实验验证了这部分设计。

涉及检索、精读和写作的复合任务，由 [research-paper-hub](https://github.com/techdou-cli/research-paper-hub) 统一组织。泛文献搜索、批量收集、独立的引用核验、全文翻译、通用写作、独立代码审查、正式审稿和普通网页开发各有对应流程。

## 阅读方法

优先读论文正文，必要时核对图表页面和补充材料。官方代码只用于确认设置、预处理、实现或复现细节。注明所读版本，把作者主张、论文中的证据、代码确认的事实与推断分开，缺失的信息明确标记。根据问题选择速读、精读或专项核查。

## 安装

将整个目录放入宿主支持的 Agent Skills 目录，以 [SKILL.md](SKILL.md) 为入口。阅读本身需要明确的论文内容或来源。可选的验证脚本和本地 HTML bridge 需要 Python 3。

## 目录结构

- [阅读流程](references/reading-workflow.md)、[输出规范](references/output-contracts.md)和[证据质量检查](references/evidence-quality.md)
- [遥感任务专项检查](references/remote-sensing.md)
- [最小 HTML 示例](assets/minimal-paper.html)、[HTML 合约](references/html-contract.md)与[布局](references/html-layout.md)
- [KaTeX 公式](references/katex.md)与 [Mermaid 图](references/mermaid.md)
- [宿主元数据](agents/openai.yaml)和[路由回归示例](evals/evals.json)

## 验证

在技能根目录运行：

~~~bash
python scripts/validate_skill.py . --json
python tests/smoke_test.py
python scripts/validate_paper_html.py assets/minimal-paper.html --contract --strict --json
~~~

已安装 Agent Skills 参考验证器时，也可运行 `skills-ref validate .`。

## HTML bridge

需要 HTML 阅读稿时，以 [最小示例](assets/minimal-paper.html) 为起点。把下列命令中的路径和本地令牌占位替换为实际值。

~~~bash
python scripts/bridge.py \
  --page /absolute/path/to/paper.html \
  --log /absolute/path/to/requests.jsonl \
  --token <local-token>
~~~

Bridge 默认监听 `127.0.0.1`。绑定非回环地址时必须配置本地令牌。浏览器 Origin 默认限于 `null` 和当前端口的 `127.0.0.1`、`localhost`。Bridge 把标注请求记录到本地日志，解释内容由 Agent 另行处理。HTML 中不得放入 API 密钥。

## 版本

当前版本 **1.1.0**，见[版本记录](CHANGELOG.md)。

## 许可证与来源

本项目基于成峰 / AI产品自由的 [Agentchengfeng/paper-reading-skills](https://github.com/Agentchengfeng/paper-reading-skills) 改编，采用 [Apache-2.0](LICENSE)。再分发时保留许可证及 [NOTICE](NOTICE.md) 中的署名。
