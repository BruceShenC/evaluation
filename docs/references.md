# 测试 Agent 评测文献导读

| 一手资料 | 研究方法与值得借鉴的部分 | 本项目如何使用及限制 |
|---|---|---|
| [WebTestBench §4](https://arxiv.org/pdf/2603.25226) | 将 Web 测试拆成检查项生成与缺陷判断。把预测映射到标准检查项，未匹配的标准项按通过处理，因此遗漏异常会损失召回 | 保留其端到端漏检惩罚，另存未计划、未执行、未判定。增加提供标准检查项的对照实验，判断瓶颈在规划还是执行。未匹配报告单独复核，防止遗漏误报 |
| [SWT-Bench](https://swtbench.com/) | 已知 issue，生成测试，在修复前失败、修复后通过，并排查修复后仍失败的测试 | 借鉴双版本验证。发现任务只展示原需求或引入问题的 PR，修复 PR 和 bug 单对 Agent 隐藏。给定 bug 单的复现任务单列，避免高估发现能力 |
| [LoBREST](https://arxiv.org/pdf/2604.08007) | 从历史调用日志切出业务序列并补齐资源依赖，在 17 个服务上评估操作、行覆盖及 5xx 缺陷 | 用脱敏日志找高频路径、对象关联和前置条件。日志描述已发生行为，无法证明行为正确。额外设计逆序、重复、越界和异常补偿场景 |
| [MASTOR](https://arxiv.org/pdf/2606.10465) | 区分单操作返回值断言和跨操作行为一致性断言 | 用跨操作关系设计判定规则。源码可帮助定位观察点，业务期望由需求和产品评审确认，避免代码里的错误也进入答案 |
| [τ-bench](https://arxiv.org/pdf/2406.12045) | 用数据库终态核验任务，并用 pass^k 衡量连续多次均成功的可靠性 | 使用独立读回和副作用检查，另留过程事件捕捉短暂错误。三次全成功和三次至少成功一次分开报告。原论文评的是工具任务完成，不能直接当作找错能力 |
| [AI Agents That Matter](https://arxiv.org/pdf/2407.01502) | 联合考察成本和准确性，强调独立留出集及复现条件 | 固定预算比较检出，固定质量比较成本。模型调参和最终验收分开，保留价格版本和原始用量 |
| [Anthropic 工程实践](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) | 区分任务、重复试验、执行轨迹、真实结果和评分器，结合程序、模型及人工判定 | 人工盲审校准评分器，逐条回读争议轨迹。报告措辞不能替代环境证据 |

以上研究解决的是不同子问题。预印本作为方法参考，各自榜单分数不可跨数据集比较。

## 研究材料如何转成评测问题

对每篇论文依次记录研究问题、评价单元、样本筛选、标准答案和判断依据，再看指标公式、对照条件、主要发现、效度威胁和迁移范围。以下是前期讨论里的三个关键例子。

1. **检查项匹配**。WebTestBench 将预测映射到标准项。若同一标准项有多个匹配，任一预测失败即可使聚合结果为失败。无匹配时按通过聚合。这样能惩罚遗漏的异常项，也可能让未测的正常项看起来正确。AgentQA 应在结果之外保留未测状态，并独立复核未匹配报告。
2. **给出已知问题后的复现**。SWT-Bench 检查是否至少有一项原版失败而修复版通过的测试，同时排查修复后仍失败的测试。它支持评价特定问题的复现，不能由此证明 Agent 会在原需求中自行发现风险。
3. **业务日志与跨操作断言**。LoBREST 从调用关系识别资源前提和顺序。MASTOR 区分单操作字段检查与跨操作行为关系。前者有助于找出“怎样到达”，后者有助于确定“到达后检查什么”。日志和实现都可能包含历史错误，预期仍需规格、领域不变量或独立裁决。

## 延伸阅读

- [测试充分性准则综述](https://dl.acm.org/doi/10.1145/267580.267590)与[覆盖率和检错能力的实证研究](https://dl.acm.org/doi/10.1145/2568225.2568271)解释为什么要分别观察范围与效果。
- [测试预言综述](https://ieeexplore.ieee.org/document/6963470)与 [Checked Coverage](https://onlinelibrary.wiley.com/doi/10.1002/stvr.1497)帮助区分操作到达、观察状态与判断错误。
- [测试集缩减的成本与效果](https://onlinelibrary.wiley.com/doi/10.1002/stvr.256)讨论减少测试投入可能牺牲的检错能力。
- [Defects4REST](https://mmotwani.com/publications/publication_sources/Mehta26icse.pdf)、[WebTestPilot](https://arxiv.org/abs/2602.11724) 和 [Google 增量变异测试](https://research.google/pubs/practical-mutation-testing-at-scale-a-view-from-google/)分别提供真实样本、定向注入、变异分析的研究案例。

## 论文的结论如何迁移

阅读每项研究时先记录问题、最小单元、数据选择、标准答案、判据和指标，再看对照条件、结果、局限与可迁移性。论文结果与本项目建议分开记录。新预印本用于形成假设，不作生产准入阈值。

<a id="fig-23"></a>

```mermaid
flowchart LR
    n0x0["WebTestBench"]:::head --> n0x1["检查项生成与缺陷判断"]:::mint --> n0x2["区分遗漏场景与判断错误"]:::mint
    n1x0["SWT-Bench"]:::head --> n1x1["给定已知问题做双版本验证"]:::cool --> n1x2["确认复现能力的适用范围"]:::cool
    n2x0["LoBREST 与 MASTOR"]:::head --> n2x1["业务序列与跨接口判据"]:::mint --> n2x2["从调用到验证业务结果"]:::mint
    n3x0["τ-bench"]:::head --> n3x1["核对终态与多轮表现"]:::cool --> n3x2["检查可靠性和持久副作用"]:::cool
    classDef head fill:#153450,color:#ffffff,stroke:#153450
    classDef cool fill:#e8f1fc,color:#153450,stroke:#28578b
    classDef mint fill:#e3f5ef,color:#153450,stroke:#15685f
```

比较前先核对评价单元、可见信息、参考答案和样本分布。

*图 23　研究方法迁移｜各项研究回答不同问题* · [高清 PNG](../figures/png/23-research.png) · [SVG 原图](../figures/23-research.svg)

| 研究 | 证据与研究结果 | AgentQA 应避免的推断 |
|---|---|---|
| [WebTestBench](https://arxiv.org/pdf/2603.25226) | 论文所测模型在该基准缺陷判断 F1 低于 30%，并暴露规划遗漏和长链操作问题 | 不能把该分数当作任意 Web 产品的能力上限 |
| [SWE-sweep-GUI](https://arxiv.org/abs/2612.23840) | 预印本报告 110 个桌面应用、2,312 个历史问题，自主发现最好结果 13.06%。诊断实验提供功能区域和具体触发场景时分别约 25% 与 92% | 诊断条件、样本与完整任务不同，不能直接相减为规划贡献 |
| [Meta TestGen-LLM](https://arxiv.org/abs/2402.09171) | 筛选能给现有单元测试带来可测改进的生成内容 | 能构建、通过和新增覆盖均不能独自证明业务检错 |
| [Defects4REST 论文表 8](https://mmotwani.com/publications/publication_sources/Mehta26icse.pdf)及[复现实验](https://github.com/ANSWER-OSU/Defects4REST-ReplicationPackage) | Schemathesis、RESTler、EvoMaster、AutoRestTest 在选取的 30 个缺陷上合计检出 3 个 | 不能把 3/30 当成全部历史库或 AgentQA 表现 |
| [WebTestPilot §5](https://arxiv.org/pdf/2602.11724) | 在步骤层面观察检查条件何时拒绝错误、何时拒绝正常行为 | 不等于面对整份需求自主发现未知错误 |
| [Google 变异测试回顾](https://testing.googleblog.com/2021/04/mutation-testing.html)及 [Meta ACH](https://engineering.fb.com/2025/02/05/security/revolutionizing-software-testing-llm-powered-bug-catchers-meta-ach/) | 工程团队关注变异是否值得增加测试以及如何围绕指定风险改进 | 不能直接作为不同模型的端到端排行榜 |

变异研究中相互制约的证据与原始论文详见[缺陷来源专题](agentqa-1.1.1-fault-sources.md)。从业务判断到独立评分的理论见[测试有效性](agentqa-1.1-effectiveness.md)。

[返回阶段性结论与研究地图](../README.md)
