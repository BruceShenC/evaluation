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

## 延伸阅读

- [测试充分性准则综述](https://dl.acm.org/doi/10.1145/267580.267590)与[覆盖率和检错能力的实证研究](https://dl.acm.org/doi/10.1145/2568225.2568271)解释为什么要分别观察范围与效果。
- [测试预言综述](https://ieeexplore.ieee.org/document/6963470)与 [Checked Coverage](https://onlinelibrary.wiley.com/doi/10.1002/stvr.1497)帮助区分操作到达、观察状态与判断错误。
- [测试集缩减的成本与效果](https://onlinelibrary.wiley.com/doi/10.1002/stvr.256)讨论减少测试投入可能牺牲的检错能力。
- [Defects4REST](https://mmotwani.com/publications/publication_sources/Mehta26icse.pdf)、[WebTestPilot](https://arxiv.org/abs/2602.11724) 和 [Google 增量变异测试](https://research.google/pubs/practical-mutation-testing-at-scale-a-view-from-google/)分别提供真实样本、定向注入、变异分析的研究案例。
