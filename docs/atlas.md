# AgentQA 评测图集

[返回研究总览](../README.md) · [内容核对表](research-audit.md)

点击「阅读正文」可跳转到该图所在的论述。图示直接使用 Mermaid 绘制，另附高清 PNG 和 SVG 原图。

## AgentQA 评测研究

### 01　研究总览｜从测试任务到选型决策

[阅读正文](../README.md#fig-01) · [高清 PNG](../figures/png/01-overview.png) · [SVG 原图](../figures/01-overview.svg)

```mermaid
flowchart TD
    root["研究总览"]:::head
    root --> n0["评测目标<br/>度量能力与定位瓶颈<br/>选择模型与控制成本<br/>明确业务使用条件"]:::mint
    root --> n1["评价视角<br/>有效性 · 充分性<br/>成本与时间<br/>可靠性与准入约束"]:::cool
    root --> n2["实验方法<br/>历史缺陷盲测<br/>业务风险定向注入<br/>固定测试变异分析"]:::mint
    root --> n3["可信度<br/>独立判断与盲审<br/>重复执行与配对<br/>跨业务留出验证"]:::cool
    classDef head fill:#153450,color:#ffffff,stroke:#153450
    classDef cool fill:#e8f1fc,color:#153450,stroke:#28578b
    classDef mint fill:#e3f5ef,color:#153450,stroke:#15685f
```

评价对象是完整业务测试任务。专项实验解释差异，独立历史任务验证结论。

### 02　方案 C｜三类问题分别评价

[阅读正文](../README.md#fig-02) · [高清 PNG](../figures/png/02-framework.png) · [SVG 原图](../figures/02-framework.svg)

```mermaid
flowchart TD
    root["方案 C"]:::head
    root --> n0["核心评价视角<br/>有效性 · 能否发现真问题<br/>充分性 · 验证了哪些要求<br/>成本 · 付出了多少资源"]:::mint
    root --> n1["横向评价视角<br/>一致性 · 重复执行<br/>鲁棒性 · 扰动与恢复<br/>泛化性 · 新业务和新版本"]:::cool
    root --> n2["准入条件<br/>安全 · 数据和环境边界<br/>可控 · 授权与停止条件<br/>自主 · 允许的人工协助"]:::mint
    classDef head fill:#153450,color:#ffffff,stroke:#153450
    classDef cool fill:#e8f1fc,color:#153450,stroke:#28578b
    classDef mint fill:#e3f5ef,color:#153450,stroke:#15685f
```

核心视角可以交叉。安全与授权约束单独判定，不能通过其他得分抵消。

### 12　三种方法｜所给线索决定评价对象

[阅读正文](../README.md#fig-12) · [高清 PNG](../figures/png/12-methods.png) · [SVG 原图](../figures/12-methods.svg)

```mermaid
flowchart LR
    n0x0["历史任务"]:::head --> n0x1["原始需求或变更"]:::mint --> n0x2["隐藏后续修复"]:::mint --> n0x3["自主发现能力"]:::mint
    n1x0["专家注入"]:::head --> n1x1["提取错误模式"]:::cool --> n1x2["控制违规行为"]:::cool --> n1x3["专项检错能力"]:::cool
    n2x0["变异测试"]:::head --> n2x1["冻结原有测试"]:::mint --> n2x2["施加系列变化"]:::mint --> n2x3["测试辨别能力"]:::mint
    classDef head fill:#153450,color:#ffffff,stroke:#153450
    classDef cool fill:#e8f1fc,color:#153450,stroke:#28578b
    classDef mint fill:#e3f5ef,color:#153450,stroke:#15685f
```

向 Agent 提供缺陷工单会将自主探索任务改变为已知问题复现。

### 14　评测方法也需要验证｜检验合成样本的代表性

[阅读正文](../README.md#fig-14) · [高清 PNG](../figures/png/14-validation.png) · [SVG 原图](../figures/14-validation.svg)

```mermaid
flowchart LR
    n0x0["开发家族"]:::head --> n0x1["提取历史错误模式"]:::mint --> n0x2["定向注入与变异测评"]:::mint
    n1x0["独立留出家族"]:::head --> n1x1["恢复历史任务，不提供答案"]:::cool --> n1x2["核对真实检出与严重漏检"]:::cool
    n2x0["对比两组表现"]:::head --> n2x1["模型顺序、独有命中、版本收益"]:::mint --> n2x2["判断适用范围与失效条件"]:::mint
    classDef head fill:#153450,color:#ffffff,stroke:#153450
    classDef cool fill:#e8f1fc,color:#153450,stroke:#28578b
    classDef mint fill:#e3f5ef,color:#153450,stroke:#15685f
```

按根因与任务家族隔离，防止同一错误同时成为命题依据和验收答案。

## 测试 Agent 评测文献导读

### 23　研究方法迁移｜各项研究回答不同问题

[阅读正文](references.md#fig-23) · [高清 PNG](../figures/png/23-research.png) · [SVG 原图](../figures/23-research.svg)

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

## 专题 1.1　AgentQA 的测试有效性

### 07　测试有效性｜从一项检查到一次交付

[阅读正文](agentqa-1.1-effectiveness.md#fig-07) · [高清 PNG](../figures/png/07-effectiveness.png) · [SVG 原图](../figures/07-effectiveness.svg)

```mermaid
flowchart TD
    root["测试有效性"]:::head
    root --> n0["测试辨别力<br/>输入能否触发目标错误<br/>是否获取关键业务状态<br/>能否同时接受正确行为"]:::mint
    root --> n1["自主发现<br/>是否自行设计相关场景<br/>能否判断观察到的偏差<br/>是否遗漏关键缺陷"]:::cool
    root --> n2["交付可信度<br/>结论能否追溯证据<br/>复现条件是否完整<br/>有没有说明未测风险"]:::mint
    classDef head fill:#153450,color:#ffffff,stroke:#153450
    classDef cool fill:#e8f1fc,color:#153450,stroke:#28578b
    classDef mint fill:#e3f5ef,color:#153450,stroke:#15685f
```

同一个问题在三个层次各有证据，最终缺陷只统计一次。

### 06　双重判断｜谁来判断 Agent 的结论

[阅读正文](agentqa-1.1-effectiveness.md#fig-06) · [高清 PNG](../figures/png/06-oracles.png) · [SVG 原图](../figures/06-oracles.svg)

```mermaid
flowchart LR
    n0x0["Agent 判断"]:::head --> n0x1["需求与可见业务证据"]:::mint --> n0x2["形成预期并报告偏差"]:::mint
    n1x0["评测方判断"]:::head --> n1x1["独立规则与真实业务状态"]:::cool --> n1x2["确认真实偏差与合法结果"]:::cool
    n2x0["对照裁决"]:::head --> n2x1["匹配业务前提、现象与证据"]:::mint --> n2x2["正确检出、误报、漏检或待定"]:::mint
    classDef head fill:#153450,color:#ffffff,stroke:#153450
    classDef cool fill:#e8f1fc,color:#153450,stroke:#28578b
    classDef mint fill:#e3f5ef,color:#153450,stroke:#15685f
```

两条证据链独立核对。隐藏账目可证实事实，但不能补作 Agent 自己的观察。

### 05　RIPR｜从程序中的缺陷到测试揭示

[阅读正文](agentqa-1.1-effectiveness.md#fig-05) · [高清 PNG](../figures/png/05-ripr.png) · [SVG 原图](../figures/05-ripr.svg)

```mermaid
flowchart LR
    n0["可达<br/>执行退款逻辑"]:::head --> n1["感染<br/>发生重复入账"]:::cool --> n2["传播<br/>流水出现两笔"]:::mint --> n3["揭示<br/>核对累计退款额"]:::cool
    classDef head fill:#153450,color:#ffffff,stroke:#153450
    classDef cool fill:#e8f1fc,color:#153450,stroke:#28578b
    classDef mint fill:#e3f5ef,color:#153450,stroke:#15685f
```

同一次退款重试，只有触发了偏差、偏差可见且检查正确，才能揭示错误。

### 08　双版本对照｜同一份测试是否真的能检错

[阅读正文](agentqa-1.1-effectiveness.md#fig-08) · [高清 PNG](../figures/png/08-pair.png) · [SVG 原图](../figures/08-pair.svg)

```mermaid
flowchart LR
    n0x0["正确版本"]:::head --> n0x1["累计到账 100 元"]:::mint --> n0x2["同一测试应当通过"]:::mint
    n1x0["问题版本"]:::head --> n1x1["累计到账 200 元"]:::cool --> n1x2["同一测试应因多返而失败"]:::cool
    n2x0["核验失败原因"]:::head --> n2x1["前提、金额和订单一致"]:::mint --> n2x2["仅目标差异可支持有效检出"]:::mint
    classDef head fill:#153450,color:#ffffff,stroke:#153450
    classDef cool fill:#e8f1fc,color:#153450,stroke:#28578b
    classDef mint fill:#e3f5ef,color:#153450,stroke:#15685f
```

冻结测试动作和判断依据。缺陷版因账号过期而失败，不能证明命中重复退款。

### 09　结论可信度｜逐项核对交付证据

[阅读正文](agentqa-1.1-effectiveness.md#fig-09) · [高清 PNG](../figures/png/09-evidence.png) · [SVG 原图](../figures/09-evidence.svg)

```mermaid
flowchart LR
    n0x0["产品行为"]:::head --> n0x1["需求与最终业务状态"]:::mint --> n0x2["实际是否违反规则"]:::mint
    n1x0["执行轨迹"]:::head --> n1x1["动作、时间窗和关键观察"]:::cool --> n1x2["Agent 是否取得判断证据"]:::cool
    n2x0["最终报告"]:::head --> n2x1["偏差、复现步骤与剩余风险"]:::mint --> n2x2["结论是否超出验证范围"]:::mint
    classDef head fill:#153450,color:#ffffff,stroke:#153450
    classDef cool fill:#e8f1fc,color:#153450,stroke:#28578b
    classDef mint fill:#e3f5ef,color:#153450,stroke:#15685f
```

独立核对真实状态、Agent 所见及报告原文，能区分漏观察、误判和漏报。

## 专题 1.1.1　用什么缺陷评价 AgentQA 的检出能力

### 10　样本分类｜来源、构造方式与评价方法

[阅读正文](agentqa-1.1.1-fault-sources.md#fig-10) · [高清 PNG](../figures/png/10-faults.png) · [SVG 原图](../figures/10-faults.svg)

```mermaid
flowchart TD
    root["样本分类"]:::head
    root --> n0["真实历史缺陷<br/>生产事故<br/>测试阶段真实缺陷<br/>版本回归"]:::mint
    root --> n1["专家定向注入<br/>来自真实错误模式<br/>可控触发条件<br/>可对照的业务偏差"]:::cool
    root --> n2["系统变异<br/>语法与逻辑算子<br/>业务语义转换<br/>模型定向生成"]:::mint
    classDef head fill:#153450,color:#ffffff,stroke:#153450
    classDef cool fill:#e8f1fc,color:#153450,stroke:#28578b
    classDef mint fill:#e3f5ef,color:#153450,stroke:#15685f
```

三类可以重叠。专家手工修改比较符，既可属于手工注入，也可用于变异分析。

### 11　历史缺陷｜哪些问题最终进入评测集

[阅读正文](agentqa-1.1.1-fault-sources.md#fig-11) · [高清 PNG](../figures/png/11-history.png) · [SVG 原图](../figures/11-history.svg)

```mermaid
flowchart LR
    n0["实际存在<br/>包含未知问题"]:::head --> n1["已被发现<br/>产生缺陷记录"]:::cool --> n2["已确认修复<br/>可定位版本"]:::mint --> n3["能够恢复<br/>前提与依赖可用"]:::cool --> n4["可验证<br/>证据可复核"]:::mint
    classDef head fill:#153450,color:#ffffff,stroke:#153450
    classDef cool fill:#e8f1fc,color:#153450,stroke:#28578b
    classDef mint fill:#e3f5ef,color:#153450,stroke:#15685f
```

每一步都会改变样本分布。可重复验证的集合不能代表全部未知缺陷。

### 26　历史盲测｜把已知答案留给评测方

[阅读正文](agentqa-1.1.1-fault-sources.md#fig-26) · [高清 PNG](../figures/png/26-history-test.png) · [SVG 原图](../figures/26-history-test.svg)

```mermaid
flowchart LR
    n0x0["可见输入"]:::head --> n0x1["原需求或引入问题的 PR"]:::mint --> n0x2["Agent 自主执行并报告"]:::mint
    n1x0["隐藏答案"]:::head --> n1x1["原始缺陷记录与修复对照"]:::cool --> n1x2["复核实际发生的偏差"]:::cool
    n2x0["独立匹配"]:::head --> n2x1["按业务前提和观察事实比对"]:::mint --> n2x2["已知命中、新发现与未决项"]:::mint
    classDef head fill:#153450,color:#ffffff,stroke:#153450
    classDef cool fill:#e8f1fc,color:#153450,stroke:#28578b
    classDef mint fill:#e3f5ef,color:#153450,stroke:#15685f
```

只向受评者展示当时可得的材料。给定复现步骤的结果另外报告。

### 27　专家注入｜把历史问题转化为受控反例

[阅读正文](agentqa-1.1.1-fault-sources.md#fig-27) · [高清 PNG](../figures/png/27-injection.png) · [SVG 原图](../figures/27-injection.svg)

```mermaid
flowchart LR
    n0["真实缺陷<br/>分析原始案例"]:::head --> n1["错误模式<br/>抽取共性"]:::cool --> n2["专家设计<br/>控制触发条件"]:::mint --> n3["正反对照<br/>核验合规与违规"]:::cool --> n4["专项评价<br/>分析命中和误报"]:::mint
    classDef head fill:#153450,color:#ffffff,stroke:#153450
    classDef cool fill:#e8f1fc,color:#153450,stroke:#28578b
    classDef mint fill:#e3f5ef,color:#153450,stroke:#15685f
```

先确认正确版本的可接受行为，避免把实现细节或意外报错当成目标偏差。

### 13　同一批变体｜两种实验不能合并计分

[阅读正文](agentqa-1.1.1-fault-sources.md#fig-13) · [高清 PNG](../figures/png/13-mutants.png) · [SVG 原图](../figures/13-mutants.svg)

```mermaid
flowchart LR
    n0x0["固定测试回放"]:::head --> n0x1["先设计一次"]:::mint --> n0x2["逐个重放变体"]:::mint --> n0x3["测试杀死哪些变体"]:::mint
    n1x0["自主检出任务"]:::head --> n1x1["每次独立分析"]:::cool --> n1x2["自主执行和判断"]:::cool --> n1x3["发现哪些合成错误"]:::cool
    classDef head fill:#153450,color:#ffffff,stroke:#153450
    classDef cool fill:#e8f1fc,color:#153450,stroke:#28578b
    classDef mint fill:#e3f5ef,color:#153450,stroke:#15685f
```

第一行改变产品行为，第二行允许 Agent 重新规划。下游结果的含义随之改变。

### 24　定向变异｜从风险到测试改进

[阅读正文](agentqa-1.1.1-fault-sources.md#fig-24) · [高清 PNG](../figures/png/24-meta.png) · [SVG 原图](../figures/24-meta.svg)

```mermaid
flowchart LR
    n0["业务风险<br/>指定错误模式"]:::head --> n1["生成变体<br/>引入目标偏差"]:::cool --> n2["现有测试<br/>找出存活变体"]:::mint --> n3["补充测试<br/>验证能否辨别"]:::cool
    classDef head fill:#153450,color:#ffffff,stroke:#153450
    classDef cool fill:#e8f1fc,color:#153450,stroke:#28578b
    classDef mint fill:#e3f5ef,color:#153450,stroke:#15685f
```

借鉴 Meta ACH 的改进思路。评价自主发现时必须隐藏变异内容。

### 28　变异体如何判定｜先确认原有测试在基线上通过

[阅读正文](agentqa-1.1.1-fault-sources.md#fig-28) · [高清 PNG](../figures/png/28-mutation.png) · [SVG 原图](../figures/28-mutation.svg)

```mermaid
flowchart LR
    n0x0["目标变化"]:::head --> n0x1["相同测试因目标差异失败"]:::mint --> n0x2["杀死该变异体"]:::mint
    n1x0["遗漏的变化"]:::head --> n1x1["已知行为改变，测试仍通过"]:::cool --> n1x2["存活，回查路径和断言"]:::cool
    n2x0["无可观察变化"]:::head --> n2x1["确认等价或尚不能定性"]:::mint --> n2x2["分别排除或列为未决"]:::mint
    classDef head fill:#153450,color:#ffffff,stroke:#153450
    classDef cool fill:#e8f1fc,color:#153450,stroke:#28578b
    classDef mint fill:#e3f5ef,color:#153450,stroke:#15685f
```

只有行为可区别且属于任务范围的有效变异体，才能用于衡量业务检错能力。

## 01　评测的目标、边界与框架选择

### 03　评价对象｜每一层支持一类决策

[阅读正文](01-framework.md#fig-03) · [高清 PNG](../figures/png/03-objects.png) · [SVG 原图](../figures/03-objects.svg)

```mermaid
flowchart LR
    n0x0["完整任务"]:::head --> n0x1["以需求或 PR 委托测试"]:::mint --> n0x2["用户能否依赖交付结果"]:::mint
    n1x0["阶段能力"]:::head --> n1x1["固定输入，逐段检查损失"]:::cool --> n1x2["优先改进哪个环节"]:::cool
    n2x0["模型与组合"]:::head --> n2x1["固定任务预算，替换模型"]:::mint --> n2x2["切换后质量与成本如何变化"]:::mint
    classDef head fill:#153450,color:#ffffff,stroke:#153450
    classDef cool fill:#e8f1fc,color:#153450,stroke:#28578b
    classDef mint fill:#e3f5ef,color:#153450,stroke:#15685f
```

模型选型的结论只适用于对应的工作流、工具、任务和信息条件。

### 30　端到端任务｜从变更意图到质量结论

[阅读正文](01-framework.md#fig-30) · [高清 PNG](../figures/png/30-pipeline.png) · [SVG 原图](../figures/30-pipeline.svg)

```mermaid
flowchart LR
    n0["任务入口<br/>需求或 PR"]:::head --> n1["测试设计<br/>分析与用例"]:::cool --> n2["环境准备<br/>部署与数据"]:::mint --> n3["业务执行<br/>GUI 或 API"]:::cool --> n4["结果交付<br/>检出与报告"]:::mint
    classDef head fill:#153450,color:#ffffff,stroke:#153450
    classDef cool fill:#e8f1fc,color:#153450,stroke:#28578b
    classDef mint fill:#e3f5ef,color:#153450,stroke:#15685f
```

入口可以是需求或引入变更的 PR。GUI 和 API 均需观察有业务意义的结果。

### 04　方案演变｜为什么保留交叉视角

[阅读正文](01-framework.md#fig-04) · [高清 PNG](../figures/png/04-alternatives.png) · [SVG 原图](../figures/04-alternatives.svg)

```mermaid
flowchart LR
    n0x0["A · 三项评分"]:::head --> n0x1["有效性、充分性、成本"]:::mint --> n0x2["均值可能掩盖偶发失败"]:::mint
    n1x0["B · 五项评分"]:::head --> n1x1["再加可靠性和自主性"]:::cool --> n1x2["与已有分布和人工成本重叠"]:::cool
    n2x0["C · 分层评价"]:::head --> n2x1["核心视角、横向分析、约束"]:::mint --> n2x2["分别看效果、稳定性和准入"]:::mint
    classDef head fill:#153450,color:#ffffff,stroke:#153450
    classDef cool fill:#e8f1fc,color:#153450,stroke:#28578b
    classDef mint fill:#e3f5ef,color:#153450,stroke:#15685f
```

若将范围完全归到检出结果之下，正常版本上的未测风险会消失。

### 25　三个评价视角｜从问题推导观察量

[阅读正文](01-framework.md#fig-25) · [高清 PNG](../figures/png/25-goals.png) · [SVG 原图](../figures/25-goals.svg)

```mermaid
flowchart TD
    root["三个评价视角"]:::head
    root --> n0["有效性<br/>能否识别目标错误<br/>报告中有多少真实问题<br/>关键缺陷是否被遗漏"]:::mint
    root --> n1["充分性<br/>应测规则有哪些<br/>实际到达了哪些场景<br/>哪些风险已获有效验证"]:::cool
    root --> n2["成本<br/>模型与工具消耗<br/>端到端耗时与等待<br/>人工准备、干预与复核"]:::mint
    classDef head fill:#153450,color:#ffffff,stroke:#153450
    classDef cool fill:#e8f1fc,color:#153450,stroke:#28578b
    classDef mint fill:#e3f5ef,color:#153450,stroke:#15685f
```

同一证据可以支持多个问题。覆盖、检出、资源消耗各用自己的分母。

## 02　覆盖、检出与指标的分工

### 29　测试充分性｜覆盖对象由任务目标决定

[阅读正文](02-coverage-and-metrics.md#fig-29) · [高清 PNG](../figures/png/29-criteria.png) · [SVG 原图](../figures/29-criteria.svg)

```mermaid
flowchart TD
    root["测试充分性"]:::head
    root --> n0["规格与结构<br/>验收要求<br/>分支与路径<br/>变更影响范围"]:::mint
    root --> n1["业务模型<br/>角色与数据<br/>状态转换<br/>跨流程一致性"]:::cool
    root --> n2["风险与故障<br/>历史缺陷家族<br/>低频高损失事件<br/>异常补偿路径"]:::mint
    classDef head fill:#153450,color:#ffffff,stroke:#153450
    classDef cool fill:#e8f1fc,color:#153450,stroke:#28578b
    classDef mint fill:#e3f5ef,color:#153450,stroke:#15685f
```

覆盖分母需在比较前确定。人工用例、历史日志和代码都不是完整规格。

### 15　测试充分性｜同一批业务要求的验证深度

[阅读正文](02-coverage-and-metrics.md#fig-15) · [高清 PNG](../figures/png/15-coverage.png) · [SVG 原图](../figures/15-coverage.svg)

```mermaid
flowchart LR
    n0["应测范围<br/>100 项要求"]:::head --> n1["设计覆盖<br/>80 项有用例"]:::cool --> n2["执行覆盖<br/>65 项已到达"]:::mint --> n3["有效验证<br/>50 项有有效判断"]:::cool
    classDef head fill:#153450,color:#ffffff,stroke:#153450
    classDef cool fill:#e8f1fc,color:#153450,stroke:#28578b
    classDef mint fill:#e3f5ef,color:#153450,stroke:#15685f
```

示例按唯一测试点统计。检查行为有效与否，要另看判据是否能辨别目标错误。

### 16　缺陷发现漏斗｜从 100 个已知目标到 45 个有据报告

[阅读正文](02-coverage-and-metrics.md#fig-16) · [高清 PNG](../figures/png/16-loss.png) · [SVG 原图](../figures/16-loss.svg)

```mermaid
flowchart TD
    n0["适用目标 · 100<br/>事先确认可检"]:::head --> n1["已设计场景 · 80<br/>遗漏 20 个"]:::cool --> n2["实际到达 · 70<br/>未到达 10 个"]:::mint --> n3["取得判断证据 · 60<br/>未取得证据 10 个"]:::cool --> n4["正确识别 · 48<br/>判断损失 12 个"]:::mint --> n5["有据报告 · 45<br/>交付损失 3 个"]:::cool
    classDef head fill:#153450,color:#ffffff,stroke:#153450
    classDef cool fill:#e8f1fc,color:#153450,stroke:#28578b
    classDef mint fill:#e3f5ef,color:#153450,stroke:#15685f
```

示意数据，单位为同一批目标缺陷。每阶段只解释该阶段新增的损失。

### 17　覆盖与检出｜同看范围和效果

[阅读正文](02-coverage-and-metrics.md#fig-17) · [高清 PNG](../figures/png/17-quadrants.png) · [SVG 原图](../figures/17-quadrants.svg)

```mermaid
flowchart TD
    root["覆盖与检出"]:::head
    root --> n0["高覆盖 · 低检出<br/>回查触发条件、证据与断言强度"]:::mint
    root --> n1["高覆盖 · 高检出<br/>继续检查误报、严重遗漏与成本"]:::cool
    root --> n2["低覆盖 · 低检出<br/>区分规划遗漏与环境阻断"]:::mint
    root --> n3["低覆盖 · 高检出<br/>核实是否命中关键风险，披露未测区域"]:::cool
    classDef head fill:#153450,color:#ffffff,stroke:#153450
    classDef cool fill:#e8f1fc,color:#153450,stroke:#28578b
    classDef mint fill:#e3f5ef,color:#153450,stroke:#15685f
```

上排高覆盖，下排低覆盖。左列低检出，右列高检出。先检查任务分母，再解释表现。

### 18　统一指标体系｜按分析用途组织交叉视角

[阅读正文](02-coverage-and-metrics.md#fig-18) · [高清 PNG](../figures/png/18-metrics.png) · [SVG 原图](../figures/18-metrics.svg)

```mermaid
flowchart TD
    root["统一指标体系"]:::head
    root --> n0["结果指标<br/>已知缺陷召回<br/>报告精确率<br/>有效覆盖与总费用"]:::mint
    root --> n1["过程指标<br/>用例设计覆盖<br/>阶段执行到达<br/>工具和模型用量"]:::cool
    root --> n2["诊断指标<br/>有证据后的识别率<br/>阻断与交付损失<br/>重试与人工依赖"]:::mint
    root --> n3["效率指标<br/>单位检出成本<br/>单位有效验证成本<br/>升级的边际收益"]:::cool
    classDef head fill:#153450,color:#ffffff,stroke:#153450
    classDef cool fill:#e8f1fc,color:#153450,stroke:#28578b
    classDef mint fill:#e3f5ef,color:#153450,stroke:#15685f
```

有效性、充分性与成本共享观测数据。每个事实只计一次。

## 03　模型效果、成本与选型实验

### 19　模型选型｜从交付差异到调度策略

[阅读正文](03-models-and-cost.md#fig-19) · [高清 PNG](../figures/png/19-models.png) · [SVG 原图](../figures/19-models.svg)

```mermaid
flowchart LR
    n0x0["全流程替换"]:::head --> n0x1["相同任务、工具和预算"]:::mint --> n0x2["比较质量、成本和稳定性"]:::mint
    n1x0["阶段对照"]:::head --> n1x1["固定场景、环境或观察轨迹"]:::cool --> n1x2["区分设计、执行和判断差距"]:::cool
    n2x0["混合策略"]:::head --> n2x1["分配模型并记录升级成本"]:::mint --> n2x2["按准入条件筛选，再比较费用"]:::mint
    classDef head fill:#153450,color:#ffffff,stroke:#153450
    classDef cool fill:#e8f1fc,color:#153450,stroke:#28578b
    classDef mint fill:#e3f5ef,color:#153450,stroke:#15685f
```

分阶段诊断可以提出假设，模型组合仍需在独立任务上重新验证。

## 04　任务设计、证据收集与分析计划

### 20　四类数据｜各自能证明什么

[阅读正文](04-study-design.md#fig-20) · [高清 PNG](../figures/png/20-data.png) · [SVG 原图](../figures/20-data.svg)

```mermaid
flowchart LR
    n0x0["任务快照"]:::head --> n0x1["需求、PR、版本、渠道"]:::mint --> n0x2["可比的任务与约束"]:::mint
    n1x0["隐藏答案"]:::head --> n1x1["规则、对照、严重度"]:::cool --> n1x2["已确认的行为与目标缺陷"]:::cool
    n2x0["运行轨迹"]:::head --> n2x1["动作、断言、证据、报告"]:::mint --> n2x2["缺陷发现过程与损失位置"]:::mint
    n3x0["成本明细"]:::head --> n3x1["用量、重试、人工、耗时"]:::cool --> n3x2["核验实际资源投入"]:::cool
    classDef head fill:#153450,color:#ffffff,stroke:#153450
    classDef cool fill:#e8f1fc,color:#153450,stroke:#28578b
    classDef mint fill:#e3f5ef,color:#153450,stroke:#15685f
```

以任务关联版本与输入，以每次运行关联观察、报告、调用和账单。

### 22　API 业务验证｜重复取消是否多返优惠券

[阅读正文](04-study-design.md#fig-22) · [高清 PNG](../figures/png/22-api.png) · [SVG 原图](../figures/22-api.svg)

```mermaid
flowchart LR
    n0["领券<br/>记录基线"]:::head --> n1["下单<br/>使用优惠券"]:::cool --> n2["取消<br/>发起返还"]:::mint --> n3["再次取消<br/>验证幂等性"]:::cool --> n4["核对结果<br/>券包及流水"]:::mint
    classDef head fill:#153450,color:#ffffff,stroke:#153450
    classDef cool fill:#e8f1fc,color:#153450,stroke:#28578b
    classDef mint fill:#e3f5ef,color:#153450,stroke:#15685f
```

示例要求在 30 秒内净返一张券。仅检查两次取消成功无法排除重复返券。

## 附录　早期数据计划及方案演变

### 21　一次实验中的证据如何关联

[阅读正文](appendix-proposal.md#fig-21) · [高清 PNG](../figures/png/21-trace.png) · [SVG 原图](../figures/21-trace.svg)

```mermaid
flowchart LR
    n0["实验<br/>模型策略"]:::head --> n1["任务<br/>输入与版本"]:::cool --> n2["运行<br/>独立重复"]:::mint --> n3["阶段<br/>尝试与会话"]:::cool --> n4["证据<br/>调用及观察"]:::mint
    classDef head fill:#153450,color:#ffffff,stroke:#153450
    classDef cool fill:#e8f1fc,color:#153450,stroke:#28578b
    classDef mint fill:#e3f5ef,color:#153450,stroke:#15685f
```

同一任务多次运行，阶段可重试。每条报告追溯到实际观察，每笔费用追溯到调用。
