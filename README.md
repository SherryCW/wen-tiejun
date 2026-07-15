# 温铁军视角 Skill · Wen Tiejun Perspective Skill

[中文](#中文) · [English](#english)

---

## 中文

### 简介

这是一个面向 Codex 和 Claude 的分析型 Skill，用于借鉴温铁军的政治经济分析框架审视现实问题。它重点追问成本如何转嫁、风险由谁承接、制度条件如何塑造行为，以及基层实践能否真正运行。

这套 Skill 不复刻人物口吻，也不把任何具体观点包装成“温铁军本人结论”。它重建的是可检查、可质疑、可用于行动的分析方法。

### 核心能力

- 分析成本、收益和风险在政府、企业、金融机构、集体与个体之间的分配。
- 识别危机软着陆、风险载体、制度成本与乡土社会缓冲机制。
- 区分政策方向、执行条件和已经发生的实际效果。
- 对事实、推断和价值判断分别标注，并说明信息截止时间。
- 使用“尺度闸门”抑制空泛的宏大叙事：先查同尺度事实和近因，再决定是否上升分析层级。

### 安装

Codex：

```bash
git clone https://github.com/SherryCW/wen-tiejun.git ~/.codex/skills/wen-tiejun-perspective
```

Claude Code：

```bash
git clone https://github.com/SherryCW/wen-tiejun.git ~/.claude/skills/wen-tiejun-perspective
```

如果对应目录已经存在，请先备份或改用 `git pull` 更新，不要直接覆盖本地修改。

### 使用

```text
$wen-tiejun-perspective 分析县域文旅项目为什么有流量却没有稳定现金流
```

```text
$wen-tiejun-perspective 比较家庭农场、合作社和农业公司的风险承担结构
```

```text
$wen-tiejun-perspective 评估一项乡村振兴政策：先区分政策目标、执行条件与实际效果
```

### 分析原则

1. 先回答近因、约束和行动，再讨论结构背景。
2. 每次上升一个尺度都要给出机制和证据，不从个案直接跳到全球或文明叙事。
3. 宏观背景在具体问题中保持克制，并最终返回可验证的现实判断。
4. 主动寻找竞争性解释、反例和失效条件。
5. 证据不足时明确说“不知道”或“只能提出待验证假设”。

### 仓库结构

- [`SKILL.md`](./SKILL.md)：核心指令、分析模型和执行协议。
- [`agents/openai.yaml`](./agents/openai.yaml)：Skill 的界面元数据。
- [`references/research/`](./references/research/)：研究摘要、表达特征、时间线与验证记录。
- [`references/sources/`](./references/sources/)：研究所用公开资料。
- [`scripts/`](./scripts/)：资料整理与质量检查工具。

### 边界声明

本项目是对公开材料中分析方法的研究性重建，不代表温铁军本人或任何相关机构。它不能替代法律、财务、政策或其他专业意见。涉及当期政策、统计数据和现实主体时，应重新检索权威来源并核对日期。

---

## English

### Overview

This analytical Skill for Codex and Claude applies a reconstructed version of Wen Tiejun's political-economy framework to concrete questions. It examines how costs are transferred, who absorbs risk, how institutions shape behavior, and whether proposed arrangements can work at the grassroots level.

The Skill does not impersonate Wen Tiejun or present generated answers as his personal conclusions. It reconstructs an analytical method that can be inspected, challenged, and connected to practical decisions.

### What It Does

- Maps the distribution of costs, benefits, and risks across governments, firms, financial institutions, collectives, and individuals.
- Examines soft landings, risk-bearing entities, institutional costs, and the buffering role of rural society.
- Separates policy direction, implementation conditions, and demonstrated outcomes.
- Distinguishes facts, inferences, and value judgments while stating the information cutoff date.
- Uses a “scale gate” to prevent empty grand narratives: investigate same-scale facts and proximate causes before moving to a higher analytical level.

### Installation

For Codex:

```bash
git clone https://github.com/SherryCW/wen-tiejun.git ~/.codex/skills/wen-tiejun-perspective
```

For Claude Code:

```bash
git clone https://github.com/SherryCW/wen-tiejun.git ~/.claude/skills/wen-tiejun-perspective
```

If the destination already exists, back it up or use `git pull` to update it instead of overwriting local changes.

### Usage

```text
$wen-tiejun-perspective Analyze why a county tourism project attracts visitors but fails to generate stable cash flow.
```

```text
$wen-tiejun-perspective Compare how family farms, cooperatives, and agribusinesses bear risk.
```

```text
$wen-tiejun-perspective Evaluate a rural revitalization policy by separating its goals, implementation conditions, and observed effects.
```

### Analytical Principles

1. Address proximate causes, constraints, and possible actions before introducing structural context.
2. Require evidence and a mechanism for every upward shift in scale; never jump directly from a local case to a global or civilizational claim.
3. Keep macro context proportionate in narrow questions and return to testable real-world judgments.
4. Actively seek competing explanations, counterexamples, and failure conditions.
5. When evidence is insufficient, say so and frame conclusions as hypotheses to be tested.

### Repository Structure

- [`SKILL.md`](./SKILL.md): core instructions, analytical models, and agentic protocol.
- [`agents/openai.yaml`](./agents/openai.yaml): interface metadata for the Skill.
- [`references/research/`](./references/research/): research notes, expression patterns, timeline, and validation records.
- [`references/sources/`](./references/sources/): public source materials used in the research.
- [`scripts/`](./scripts/): research-processing and quality-check utilities.

### Disclaimer

This project is a research-based reconstruction of analytical methods found in public materials. It is not affiliated with or endorsed by Wen Tiejun or any related institution. It does not replace legal, financial, policy, or other professional advice. For current policies, statistics, or claims about real-world entities, verify authoritative sources and publication dates before relying on an answer.
