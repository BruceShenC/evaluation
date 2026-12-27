# AgentQA 评测结构图索引

[返回研究总览](../README.md) · [内容核对表](research-audit.md)

图片均为自包含 SVG，可在 GitHub 正文中阅读，也可点击图名打开原图。编号用于引用，以下按研究主题排列。

## AgentQA 评测研究

[阅读正文](../README.md)

### 1　[研究总览｜从测试任务到选型决策](../figures/01-overview.svg)

![研究总览｜从测试任务到选型决策](../figures/01-overview.svg)

### 2　[方案 C｜三类问题分别评价](../figures/02-framework.svg)

![方案 C｜三类问题分别评价](../figures/02-framework.svg)

### 14　[评测方法也需要验证｜检验合成样本的代表性](../figures/14-validation.svg)

![评测方法也需要验证｜检验合成样本的代表性](../figures/14-validation.svg)

### 12　[三种方法｜所给线索决定评价对象](../figures/12-methods.svg)

![三种方法｜所给线索决定评价对象](../figures/12-methods.svg)

## 01　评测的目标、边界与框架选择

[阅读正文](01-framework.md)

### 3　[评价对象｜每一层支持一类决策](../figures/03-objects.svg)

![评价对象｜每一层支持一类决策](../figures/03-objects.svg)

### 30　[端到端任务｜从变更意图到质量结论](../figures/30-pipeline.svg)

![端到端任务｜从变更意图到质量结论](../figures/30-pipeline.svg)

### 4　[方案演变｜为什么保留交叉视角](../figures/04-alternatives.svg)

![方案演变｜为什么保留交叉视角](../figures/04-alternatives.svg)

### 25　[三个评价视角｜从问题推导观察量](../figures/25-goals.svg)

![三个评价视角｜从问题推导观察量](../figures/25-goals.svg)

## 专题 1.1　AgentQA 的测试有效性

[阅读正文](agentqa-1.1-effectiveness.md)

### 7　[测试有效性｜从一项检查到一次交付](../figures/07-effectiveness.svg)

![测试有效性｜从一项检查到一次交付](../figures/07-effectiveness.svg)

### 5　[RIPR｜从程序中的缺陷到测试揭示](../figures/05-ripr.svg)

![RIPR｜从程序中的缺陷到测试揭示](../figures/05-ripr.svg)

### 6　[双重判断｜谁来判断 Agent 的结论](../figures/06-oracles.svg)

![双重判断｜谁来判断 Agent 的结论](../figures/06-oracles.svg)

### 8　[双版本对照｜同一份测试是否真的能检错](../figures/08-pair.svg)

![双版本对照｜同一份测试是否真的能检错](../figures/08-pair.svg)

### 9　[结论可信度｜逐项核对交付证据](../figures/09-evidence.svg)

![结论可信度｜逐项核对交付证据](../figures/09-evidence.svg)

## 专题 1.1.1　用什么缺陷评价 AgentQA 的检出能力

[阅读正文](agentqa-1.1.1-fault-sources.md)

### 10　[样本分类｜来源、构造方式与评价方法](../figures/10-faults.svg)

![样本分类｜来源、构造方式与评价方法](../figures/10-faults.svg)

### 11　[历史缺陷｜哪些问题最终进入评测集](../figures/11-history.svg)

![历史缺陷｜哪些问题最终进入评测集](../figures/11-history.svg)

### 26　[历史盲测｜把已知答案留给评测方](../figures/26-history-test.svg)

![历史盲测｜把已知答案留给评测方](../figures/26-history-test.svg)

### 27　[专家注入｜把历史问题转化为受控反例](../figures/27-injection.svg)

![专家注入｜把历史问题转化为受控反例](../figures/27-injection.svg)

### 13　[同一批变体｜两种实验不能合并计分](../figures/13-mutants.svg)

![同一批变体｜两种实验不能合并计分](../figures/13-mutants.svg)

### 24　[定向变异｜从风险到测试改进](../figures/24-meta.svg)

![定向变异｜从风险到测试改进](../figures/24-meta.svg)

### 28　[变异体如何判定｜先确认原有测试在基线上通过](../figures/28-mutation.svg)

![变异体如何判定｜先确认原有测试在基线上通过](../figures/28-mutation.svg)

## 02　覆盖、检出与指标的分工

[阅读正文](02-coverage-and-metrics.md)

### 29　[测试充分性｜覆盖对象由任务目标决定](../figures/29-criteria.svg)

![测试充分性｜覆盖对象由任务目标决定](../figures/29-criteria.svg)

### 15　[测试充分性｜同一批业务要求的验证深度](../figures/15-coverage.svg)

![测试充分性｜同一批业务要求的验证深度](../figures/15-coverage.svg)

### 16　[缺陷发现漏斗｜从 100 个已知目标到 45 个有据报告](../figures/16-loss.svg)

![缺陷发现漏斗｜从 100 个已知目标到 45 个有据报告](../figures/16-loss.svg)

### 17　[覆盖与检出｜同看范围和效果](../figures/17-quadrants.svg)

![覆盖与检出｜同看范围和效果](../figures/17-quadrants.svg)

### 18　[统一指标体系｜按分析用途组织交叉视角](../figures/18-metrics.svg)

![统一指标体系｜按分析用途组织交叉视角](../figures/18-metrics.svg)

## 03　模型效果、成本与选型实验

[阅读正文](03-models-and-cost.md)

### 19　[模型选型｜从交付差异到调度策略](../figures/19-models.svg)

![模型选型｜从交付差异到调度策略](../figures/19-models.svg)

## 04　任务设计、证据收集与分析计划

[阅读正文](04-study-design.md)

### 20　[四类数据｜各自能证明什么](../figures/20-data.svg)

![四类数据｜各自能证明什么](../figures/20-data.svg)

### 22　[API 业务验证｜重复取消是否多返优惠券](../figures/22-api.svg)

![API 业务验证｜重复取消是否多返优惠券](../figures/22-api.svg)

## 附录　早期数据计划及方案演变

[阅读正文](appendix-proposal.md)

### 21　[一次实验中的证据如何关联](../figures/21-trace.svg)

![一次实验中的证据如何关联](../figures/21-trace.svg)

## 测试 Agent 评测文献导读

[阅读正文](references.md)

### 23　[研究方法迁移｜各项研究回答不同问题](../figures/23-research.svg)

![研究方法迁移｜各项研究回答不同问题](../figures/23-research.svg)
