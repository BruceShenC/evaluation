# AgentQA 评测图集

[返回研究总览](../README.md) · [内容核对表](research-audit.md)

点击「阅读正文」可跳转到该图所在的论述。图片使用高清 PNG，保留可缩放的 SVG 原图。

## AgentQA 评测研究

### 01　研究总览｜从测试任务到选型决策

[阅读正文](../README.md#fig-01) · [放大查看](../figures/png/01-overview.png) · [矢量原图](../figures/01-overview.svg)

![研究总览｜从测试任务到选型决策。评价对象是完整业务测试任务。专项实验解释差异，独立历史任务验证结论。](../figures/png/01-overview.png)

### 02　方案 C｜三类问题分别评价

[阅读正文](../README.md#fig-02) · [放大查看](../figures/png/02-framework.png) · [矢量原图](../figures/02-framework.svg)

![方案 C｜三类问题分别评价。核心视角可以交叉。安全与授权约束单独判定，不能通过其他得分抵消。](../figures/png/02-framework.png)

### 12　三种方法｜所给线索决定评价对象

[阅读正文](../README.md#fig-12) · [放大查看](../figures/png/12-methods.png) · [矢量原图](../figures/12-methods.svg)

![三种方法｜所给线索决定评价对象。向 Agent 提供缺陷工单会将自主探索任务改变为已知问题复现。](../figures/png/12-methods.png)

### 14　评测方法也需要验证｜检验合成样本的代表性

[阅读正文](../README.md#fig-14) · [放大查看](../figures/png/14-validation.png) · [矢量原图](../figures/14-validation.svg)

![评测方法也需要验证｜检验合成样本的代表性。按根因与任务家族隔离，防止同一错误同时成为命题依据和验收答案。](../figures/png/14-validation.png)

## 测试 Agent 评测文献导读

### 23　研究方法迁移｜各项研究回答不同问题

[阅读正文](references.md#fig-23) · [放大查看](../figures/png/23-research.png) · [矢量原图](../figures/23-research.svg)

![研究方法迁移｜各项研究回答不同问题。比较前先核对评价单元、可见信息、参考答案和样本分布。](../figures/png/23-research.png)

## 专题 1.1　AgentQA 的测试有效性

### 07　测试有效性｜从一项检查到一次交付

[阅读正文](agentqa-1.1-effectiveness.md#fig-07) · [放大查看](../figures/png/07-effectiveness.png) · [矢量原图](../figures/07-effectiveness.svg)

![测试有效性｜从一项检查到一次交付。同一个问题在三个层次各有证据，最终缺陷只统计一次。](../figures/png/07-effectiveness.png)

### 06　双重判断｜谁来判断 Agent 的结论

[阅读正文](agentqa-1.1-effectiveness.md#fig-06) · [放大查看](../figures/png/06-oracles.png) · [矢量原图](../figures/06-oracles.svg)

![双重判断｜谁来判断 Agent 的结论。两条证据链独立核对。隐藏账目可证实事实，但不能补作 Agent 自己的观察。](../figures/png/06-oracles.png)

### 05　RIPR｜从程序中的缺陷到测试揭示

[阅读正文](agentqa-1.1-effectiveness.md#fig-05) · [放大查看](../figures/png/05-ripr.png) · [矢量原图](../figures/05-ripr.svg)

![RIPR｜从程序中的缺陷到测试揭示。同一次退款重试，只有触发了偏差、偏差可见且检查正确，才能揭示错误。](../figures/png/05-ripr.png)

### 08　双版本对照｜同一份测试是否真的能检错

[阅读正文](agentqa-1.1-effectiveness.md#fig-08) · [放大查看](../figures/png/08-pair.png) · [矢量原图](../figures/08-pair.svg)

![双版本对照｜同一份测试是否真的能检错。冻结测试动作和判断依据。缺陷版因账号过期而失败，不能证明命中重复退款。](../figures/png/08-pair.png)

### 09　结论可信度｜逐项核对交付证据

[阅读正文](agentqa-1.1-effectiveness.md#fig-09) · [放大查看](../figures/png/09-evidence.png) · [矢量原图](../figures/09-evidence.svg)

![结论可信度｜逐项核对交付证据。独立核对真实状态、Agent 所见及报告原文，能区分漏观察、误判和漏报。](../figures/png/09-evidence.png)

## 专题 1.1.1　用什么缺陷评价 AgentQA 的检出能力

### 10　样本分类｜来源、构造方式与评价方法

[阅读正文](agentqa-1.1.1-fault-sources.md#fig-10) · [放大查看](../figures/png/10-faults.png) · [矢量原图](../figures/10-faults.svg)

![样本分类｜来源、构造方式与评价方法。三类可以重叠。专家手工修改比较符，既可属于手工注入，也可用于变异分析。](../figures/png/10-faults.png)

### 11　历史缺陷｜哪些问题最终进入评测集

[阅读正文](agentqa-1.1.1-fault-sources.md#fig-11) · [放大查看](../figures/png/11-history.png) · [矢量原图](../figures/11-history.svg)

![历史缺陷｜哪些问题最终进入评测集。每一步都会改变样本分布。可重复验证的集合不能代表全部未知缺陷。](../figures/png/11-history.png)

### 26　历史盲测｜把已知答案留给评测方

[阅读正文](agentqa-1.1.1-fault-sources.md#fig-26) · [放大查看](../figures/png/26-history-test.png) · [矢量原图](../figures/26-history-test.svg)

![历史盲测｜把已知答案留给评测方。只向受评者展示当时可得的材料。给定复现步骤的结果另外报告。](../figures/png/26-history-test.png)

### 27　专家注入｜把历史问题转化为受控反例

[阅读正文](agentqa-1.1.1-fault-sources.md#fig-27) · [放大查看](../figures/png/27-injection.png) · [矢量原图](../figures/27-injection.svg)

![专家注入｜把历史问题转化为受控反例。先确认正确版本的可接受行为，避免把实现细节或意外报错当成目标偏差。](../figures/png/27-injection.png)

### 13　同一批变体｜两种实验不能合并计分

[阅读正文](agentqa-1.1.1-fault-sources.md#fig-13) · [放大查看](../figures/png/13-mutants.png) · [矢量原图](../figures/13-mutants.svg)

![同一批变体｜两种实验不能合并计分。第一行改变产品行为，第二行允许 Agent 重新规划。下游结果的含义随之改变。](../figures/png/13-mutants.png)

### 24　定向变异｜从风险到测试改进

[阅读正文](agentqa-1.1.1-fault-sources.md#fig-24) · [放大查看](../figures/png/24-meta.png) · [矢量原图](../figures/24-meta.svg)

![定向变异｜从风险到测试改进。借鉴 Meta ACH 的改进思路。评价自主发现时必须隐藏变异内容。](../figures/png/24-meta.png)

### 28　变异体如何判定｜先确认原有测试在基线上通过

[阅读正文](agentqa-1.1.1-fault-sources.md#fig-28) · [放大查看](../figures/png/28-mutation.png) · [矢量原图](../figures/28-mutation.svg)

![变异体如何判定｜先确认原有测试在基线上通过。只有行为可区别且属于任务范围的有效变异体，才能用于衡量业务检错能力。](../figures/png/28-mutation.png)

## 01　评测的目标、边界与框架选择

### 03　评价对象｜每一层支持一类决策

[阅读正文](01-framework.md#fig-03) · [放大查看](../figures/png/03-objects.png) · [矢量原图](../figures/03-objects.svg)

![评价对象｜每一层支持一类决策。模型选型的结论只适用于对应的工作流、工具、任务和信息条件。](../figures/png/03-objects.png)

### 30　端到端任务｜从变更意图到质量结论

[阅读正文](01-framework.md#fig-30) · [放大查看](../figures/png/30-pipeline.png) · [矢量原图](../figures/30-pipeline.svg)

![端到端任务｜从变更意图到质量结论。入口可以是需求或引入变更的 PR。GUI 和 API 均需观察有业务意义的结果。](../figures/png/30-pipeline.png)

### 04　方案演变｜为什么保留交叉视角

[阅读正文](01-framework.md#fig-04) · [放大查看](../figures/png/04-alternatives.png) · [矢量原图](../figures/04-alternatives.svg)

![方案演变｜为什么保留交叉视角。若将范围完全归到检出结果之下，正常版本上的未测风险会消失。](../figures/png/04-alternatives.png)

### 25　三个评价视角｜从问题推导观察量

[阅读正文](01-framework.md#fig-25) · [放大查看](../figures/png/25-goals.png) · [矢量原图](../figures/25-goals.svg)

![三个评价视角｜从问题推导观察量。同一证据可以支持多个问题。覆盖、检出、资源消耗各用自己的分母。](../figures/png/25-goals.png)

## 02　覆盖、检出与指标的分工

### 29　测试充分性｜覆盖对象由任务目标决定

[阅读正文](02-coverage-and-metrics.md#fig-29) · [放大查看](../figures/png/29-criteria.png) · [矢量原图](../figures/29-criteria.svg)

![测试充分性｜覆盖对象由任务目标决定。覆盖分母需在比较前确定。人工用例、历史日志和代码都不是完整规格。](../figures/png/29-criteria.png)

### 15　测试充分性｜同一批业务要求的验证深度

[阅读正文](02-coverage-and-metrics.md#fig-15) · [放大查看](../figures/png/15-coverage.png) · [矢量原图](../figures/15-coverage.svg)

![测试充分性｜同一批业务要求的验证深度。示例按唯一测试点统计。检查行为有效与否，要另看判据是否能辨别目标错误。](../figures/png/15-coverage.png)

### 16　缺陷发现漏斗｜从 100 个已知目标到 45 个有据报告

[阅读正文](02-coverage-and-metrics.md#fig-16) · [放大查看](../figures/png/16-loss.png) · [矢量原图](../figures/16-loss.svg)

![缺陷发现漏斗｜从 100 个已知目标到 45 个有据报告。示意数据，单位为同一批目标缺陷。每阶段只解释该阶段新增的损失。](../figures/png/16-loss.png)

### 17　覆盖与检出｜同看范围和效果

[阅读正文](02-coverage-and-metrics.md#fig-17) · [放大查看](../figures/png/17-quadrants.png) · [矢量原图](../figures/17-quadrants.svg)

![覆盖与检出｜同看范围和效果。上排高覆盖，下排低覆盖。左列低检出，右列高检出。先检查任务分母，再解释表现。](../figures/png/17-quadrants.png)

### 18　统一指标体系｜按分析用途组织交叉视角

[阅读正文](02-coverage-and-metrics.md#fig-18) · [放大查看](../figures/png/18-metrics.png) · [矢量原图](../figures/18-metrics.svg)

![统一指标体系｜按分析用途组织交叉视角。有效性、充分性与成本共享观测数据。每个事实只计一次。](../figures/png/18-metrics.png)

## 03　模型效果、成本与选型实验

### 19　模型选型｜从交付差异到调度策略

[阅读正文](03-models-and-cost.md#fig-19) · [放大查看](../figures/png/19-models.png) · [矢量原图](../figures/19-models.svg)

![模型选型｜从交付差异到调度策略。分阶段诊断可以提出假设，模型组合仍需在独立任务上重新验证。](../figures/png/19-models.png)

## 04　任务设计、证据收集与分析计划

### 20　四类数据｜各自能证明什么

[阅读正文](04-study-design.md#fig-20) · [放大查看](../figures/png/20-data.png) · [矢量原图](../figures/20-data.svg)

![四类数据｜各自能证明什么。以任务关联版本与输入，以每次运行关联观察、报告、调用和账单。](../figures/png/20-data.png)

### 22　API 业务验证｜重复取消是否多返优惠券

[阅读正文](04-study-design.md#fig-22) · [放大查看](../figures/png/22-api.png) · [矢量原图](../figures/22-api.svg)

![API 业务验证｜重复取消是否多返优惠券。示例要求在 30 秒内净返一张券。仅检查两次取消成功无法排除重复返券。](../figures/png/22-api.png)

## 附录　早期数据计划及方案演变

### 21　一次实验中的证据如何关联

[阅读正文](appendix-proposal.md#fig-21) · [放大查看](../figures/png/21-trace.png) · [矢量原图](../figures/21-trace.svg)

![一次实验中的证据如何关联。同一任务多次运行，阶段可重试。每条报告追溯到实际观察，每笔费用追溯到调用。](../figures/png/21-trace.png)
