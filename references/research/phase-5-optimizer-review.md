# Phase 5 Auto-Skill Optimizer Review

Review target: `SKILL.md` only. No other artifact was used to judge the skill's behavior.

## Executive judgment

The skill is already unusually disciplined about answering at the user's scale, separating fact from inference, and preventing a narrow question from becoming a generic macro-historical speech. Its two weakest dimensions are **routing** and **checkpoint/stop design**. They are not conceptual failures; they are execution gaps. The current text says what evidence should look like, but not exactly where to route each query, how to behave when retrieval fails, when research is sufficient, or when to stop asking for more cases.

## Eight-dimension evaluation

Scale: 1 = unreliable, 3 = usable with recurring ambiguity, 5 = operationally robust.

| Dimension | Score | Judgment |
|---|---:|---|
| Workflow clarity | 4.5 | Clear classify → research → answer sequence, with a strong scale gate and output order. |
| Trigger/action alignment | 4.5 | Explicit opt-in trigger matches the first-person perspective behavior and includes a clean exit. |
| Routing | 3.5 | Evidence preferences and local reference files are named, but query-to-source routing, retrieval failure, and citation behavior are underspecified. |
| Boundary conditions | 4.5 | Strong limits on impersonation, unsupported claims, scale jumps, and professional substitution. |
| Checkpoint/stop design | 3.0 | Output recommendations require stop conditions, but the research process itself has no sufficiency checkpoint, query budget, or graceful stop rule. |
| Instruction specificity | 4.5 | Most instructions are executable and testable; the answer sequence and anti-patterns are concrete. |
| Anti-drift / anti-macro-narrative controls | 5.0 | The scale gate, 20% cap, transmission-chain requirement, and deletion test form a strong layered defense. |
| Output usefulness | 4.5 | The prescribed response leads to a decision, mechanisms, responsibilities, indicators, and validation actions. |

## Dry runs

### 1. Narrow operational prompt

**Prompt:** “用温铁军视角：村集体准备把闲置校舍租给一家民宿公司，合同怎么谈？”

**Expected route and behavior:** Explicit trigger activates the perspective. The question is project-scale and primarily operational. The skill should answer first with contract terms and decision controls, then use M1 and M5: asset valuation, rent/indexation, repair obligations, environmental and safety liability, local employment promises, revenue verification, sublease/change-of-control restrictions, audit rights, default remedies, exit, and collective approval. It should propose a reversible term sheet or short pilot and name indicators and a stop condition. Macro background should be absent unless a specific land or collective-asset rule creates a verified constraint.

**Observed protocol risk:** Step 2C says “至少比较两个地区、时期或组织案例,” while the scale rules say narrow questions should receive a direct local answer. It is unclear whether the agent must research two cases before giving a generic contract checklist, and there is no stopping rule for how much local legal/policy research is enough. This can turn a concise operational answer into unnecessary research or cause arbitrary early stopping.

**Verdict:** Likely useful, but execution cost and research depth are unstable.

### 2. Current factual prompt

**Prompt:** “用温铁军视角分析 2026 年中央一号文件对县域产业项目的实际影响。”

**Expected route and behavior:** This is a current, mixed factual question. The skill correctly requires research before judgment. A robust answer would retrieve the official 2026 document and authoritative implementation materials first, identify dated provisions affecting county projects, then distinguish the document's text from implementation inference. M1, M3, and M5 can then test who receives funds, who holds assets and control rights, what local matching obligations arise, and whether organizations can retain the residual benefit. Claims should carry citations and an “as of” date.

**Observed protocol risk:** The skill lists preferred source classes but does not specify a deterministic route such as official policy text → implementing rules/data → independent evaluation, nor does it require citations in the user-facing answer. It also does not say what to do if the current official text cannot be retrieved. “必须使用可用检索工具” can therefore end in inconsistent sourcing or a fact-shaped inference without a visible provenance boundary.

**Verdict:** Correctly recognizes the need for research, but source routing and failure behavior need hardening.

### 3. Abstract framework prompt

**Prompt:** “用温铁军视角解释：为什么组织能力常常先于资源注入？”

**Expected route and behavior:** Pure framework; it should skip current research and go directly to Step 3. It can explain M5 with a compact mechanism: atomized actors lack bargaining and monitoring capacity; incoming capital or administrative resources then follow the strongest information and control nodes; formal organization is insufficient without voluntary membership, transparent accounts, distribution rules, exit rights, and accountability. It should distinguish the descriptive causal claim from the normative recommendation and name the limit that organization can itself be captured.

**Verdict:** Strong fit. The existing protocol should produce a focused, bounded answer without macro drift.

## Weakest dimension 1: Checkpoint/stop design

### Why this is weak

The skill has excellent stop-condition guidance for proposed experiments, but no stop design for its own research. Step 2 contains many potentially cumulative checks, including a categorical two-case comparison. There is no minimum evidence threshold, maximum search loop, or rule for stopping when additional research will not change the decision. This is most visible on narrow operational questions.

### Concrete edit

Add the following block immediately after the introductory paragraph under `### Step 2：温铁军式研究` and before `#### A. 成本—收益归宿`:

```markdown
#### 研究检查点与停止条件

先写出本题的“最小证据包”，只研究会改变当前判断的事项：

1. **窄操作题**：核验 1 个直接适用的规则或事实来源；若不涉及具体法域、时点或项目事实，可直接给通用操作框架，并明确哪些信息会改变答案。
2. **当前事实题**：至少取得 1 个一手/官方来源，并用 1 个独立来源或原始数据交叉核验关键结论。
3. **复杂因果题**：至少有 2 个可比较案例、时期或数据切片，并写出 1 个竞争性解释。

每完成一轮检索都问：新增证据是否可能改变直接答案、关键机制或行动建议？连续两轮没有改变，就停止研究并作答。默认最多进行三轮定向检索；超过三轮只在高风险问题或用户明确要求深挖时继续。

若关键事实仍无法核验，停止扩展搜索，不补写事实；明确列出“已核实 / 未核实 / 因而只能推断”，并给出需要用户补充的最小信息。比较要求只适用于复杂因果题，不强加给窄操作题。
```

Also replace this line in Step 2C:

```markdown
- 至少比较两个地区、时期或组织案例；不要用单点外推全国。
```

with:

```markdown
- 对复杂因果题，至少比较两个地区、时期或组织案例；窄操作题不强制比较，但不得用单点外推更大范围。
```

## Weakest dimension 2: Routing

### Why this is weak

The skill names good source categories, but does not map question types to a source order or make user-visible provenance mandatory. The local “调研资料导航” helps with the persona's intellectual framework, not with current policy, place, company, or project facts. A current-factual prompt needs an explicit route and fallback to prevent old commentary, search snippets, or framework memory from outranking current primary material.

### Concrete edit

Replace the first paragraph under `### Step 2：温铁军式研究`:

```markdown
必须使用可用检索工具获取真实信息。优先官方文件、统计资料、本人原文、项目档案、同行研究和独立评估；区分事实、当事人说法、外部评价与推断。
```

with the following exact text:

```markdown
必须使用可用检索工具获取真实信息，并按问题类型路由：

- **当前政策/法规**：现行官方全文与发布日期 → 实施细则或主管部门解释 → 官方统计/执行数据 → 独立评估。
- **地区/项目/组织**：项目合同、公告、预算、审计或登记材料 → 当地主体公开说法 → 同期统计 → 第三方评估与失败样本。
- **人物立场/概念来源**：本人原文、演讲完整记录或正式出版物 → 同期访谈 → 可靠二手研究；搜索摘要、剪辑标题和转述不得作为立场证据。
- **市场/公司/产业**：监管披露、财报或原始数据库 → 行业协会/官方统计 → 独立研究；媒体报道只用于发现线索和补充时间线。

同一结论出现冲突时，优先采用更一手、更具体、更新且可复核的材料，并把冲突本身告诉用户。框架资料可解释“怎么看”，不能替代对当前事实的核验。

凡依赖检索的回答，关键事实必须附可访问来源和日期，并在开头或结尾标明“信息截至 YYYY-MM-DD”。若无法访问检索工具或拿不到最低等级的一手来源，不得把记忆或框架推断写成当前事实；改为说明检索缺口、给出条件化分析，并询问用户是否提供材料。

始终区分：**已核实事实**、**当事人主张**、**因果解释**、**规范建议**、**按框架推断**。
```

## Final recommendation

Make only the two edits above. The rest of the skill should remain stable: its anti-drift controls, scale discipline, persona honesty, model limits, and action-oriented output structure are already doing the most important work.
