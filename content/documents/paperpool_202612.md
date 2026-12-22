# Paper Pool · 2026-12

## 已精读论文

### 2026-12-22

- [Interpreting Coding Agents](../daily-learning/261222-IbragimBadertdinov-AgentTrajectories/README.md) · Tags：编码智能体、轨迹量化、同题配对、A/A 对照 · Ibragim Badertdinov（一作兼通讯）与 Alexander Golubev · NeurIPS 2026 IAB Workshop · [2611.17440v1](https://arxiv.org/html/2611.17440v1) · 主题：准确率相近的配置可有不同工作流 · 价值：用同配置拆半校准过程差异，而不是让通过率代理执行过程。

### 2026-12-21

- [First Come First Served](../daily-learning/261221-EnricoFregnan-FilePosition/README.md) · Tags：代码审查、文件顺序、随机实验 · Enrico Fregnan 等（未单列通讯） · ESEC/FSE 2022 · [DOI](https://doi.org/10.1145/3540250.3549177) · 主题：观察评论活动并随机对照缺陷检出 · 价值：把位置、真实检出与评论数量分开。

### 2026-12-20

- [Few-Shot Design Matters](../daily-learning/261220-SyrineKhelifi-FewShotDesign/README.md) · Tags：少样本示例、顺序、配对、输入成本 · Syrine Khelifi 等（未标通讯） · arXiv / 2026 · [2612.23213v1](https://arxiv.org/html/2612.23213v1) · 主题：拆开测 GitHub issue 分类示例的数量、身份与顺序 · 价值：区分最佳跨度、典型收益和 token 开销。

### 2026-12-19

- [Talking in Code](../daily-learning/261219-MahyarMoghaddam-TalkingInCode/README.md) · Tags：人机对话、代码审查、实验构念、过程指标 · Mahyar T. Moghaddam（通讯）与 Torben Worm · arXiv / 2026 · [2612.25272v1](https://arxiv.org/html/2612.25272v1) · 主题：人机编程与评审对话的失败和验证 · 价值：把固定反馈的产物成功与真人协作的核验负担分开。

### 2026-12-18

- [Same Issues, Different Fixes](../daily-learning/261218-IssamOukhay-SameIssuesDifferentFixes/README.md) · Tags：同题配对、代码质量、补丁复杂度、Pylint · Issam Oukhay 等（未标明通讯） · arXiv / 2026 · [2612.23351v1](https://arxiv.org/html/2612.23351v1) · 主题：比较同题且测试通过的人写和模型补丁 · 价值：用共同基线分离改动范围、控制流和规范诊断。

### 2026-12-17

- [Auditing the Winner](../daily-learning/261217-JosephMorante-SilentFailBench/README.md) · Tags：编码智能体、选择后验证、评审分歧、仓库留出 · Joseph Morante（未单列通讯） · arXiv / 2026 · [2612.22849v1](https://arxiv.org/abs/2612.22849v1) · 主题：比较评审分歧与现有选择分数的增量预测 · 价值：在真正入选的同批结果上用执行标签核对新信号价值。

### 2026-12-16

- [Roblox Code Review](../daily-learning/261216-KushanMehta-RobloxCodeReview/README.md) · Tags：代码审查、生产评估、仓库上下文、缓存 · Kushan Mehta 等（未标明通讯） · arXiv / 2026 · [2612.17494v1](https://arxiv.org/html/2612.17494v1) · 主题：生产审查、分层合并权限与服务成本 · 价值：把早期可见的证据、产出质量和实际使用成本分开验证。

### 2026-12-15

- [Agent Cost Pitfalls](../daily-learning/261215-MaxReischl-AgentCostPitfalls/README.md) · Tags：编码智能体、缓存计量、顺序平衡、配对复现 · Max Reischl、Alexander Feurer（未标明通讯） · arXiv / 2026 · [2612.15434v1](https://arxiv.org/html/2612.15434v1) · 主题：以框架内程序化工具调用对照量化六类成本测量误差 · 价值：把用量、费用、质量和实验顺序分开，用配对复测校准结论。

### 2026-12-14

- [Localization Granularity](../daily-learning/261214-AntoninoCoppola-LocalizationGranularity/README.md) · Tags：问题定位、代码智能体、粒度、构念效度 · Antonino Coppola（通讯）等 · ESEM 2026 Emerging Results · [DOI](https://doi.org/10.4230/LIPIcs.ESEM.2026.59) · 主题：在同一组代理补丁上对比包、类、方法的参考变更重合 · 价值：把结构命中、细粒度遗漏与功能正确性分开解释。

### 2026-12-13

- [Agent Skill Ablation](../daily-learning/261213-MdJuhaerAdittyaPasha-AgentSkillAblation/README.md) · Tags：编码智能体、留一消融、过程指标 · Md Juhaer Adittya Pasha 等（原稿未标通讯作者） · arXiv / 2026 · [2612.12725v1](https://arxiv.org/html/2612.12725v1) · 主题：固定任务后删去 Skill 的单一部分，并比较首次目标编辑与最终修复 · 价值：把看到证据、据此行动与最终正确分开测量。

### 2026-12-12

- [LLM Shelf Life](../daily-learning/261212-OwenQueen-LLMShelfLife/README.md) · Tags：纵向复测、模型异质性、配对抽样 · Owen Queen、James Zou · arXiv / 2026 · [2612.14811v1](https://arxiv.org/abs/2612.14811v1) · 主题：旧有模型效应随版本如何变化 · 价值：分开记录测量协议、模型版本和效应区间，保留可复核的完整对照。

### 2026-12-11

- [AdhereBench](../daily-learning/261211-ZipengLing-AdhereBench/README.md) · Tags：编码智能体、过程遵循、指令干预 · Zipeng Ling 等（通讯 Zhou Yang） · arXiv / 2026 · [2612.12229v1](https://arxiv.org/abs/2612.12229v1) · 主题：逐条改变流程规则并评估轨迹 · 价值：区分结果正确、要求已触发和过程遵循。

### 2026-12-10

- [Agentic-Grep](../daily-learning/261210-YichengTao-AgenticGrep/README.md) · Tags：缺陷定位、轨迹反馈、上下文管理 · Yicheng Tao、Jun Araki、Lukas Lange（原稿未标通讯作者） · arXiv / 2026 · [2612.13150v1](https://arxiv.org/abs/2612.13150v1) · 主题：按搜索轨迹重排、裁剪和去重 · 价值：分离原始候选、可见证据与下游定位成本。

### 2026-12-06

- [Gemma Code Graph Audit](../daily-learning/261206-AyeshaShahzad-GemmaCodeGraph/README.md) · Tags：缺陷定位、代码图、语义检索 · Ayesha Shahzad（单作者） · arXiv / 2026 · [2612.04270v1](https://arxiv.org/abs/2612.04270v1) · 主题：相同任务下比较词法、传播和语义检索 · 价值：区分新增来源带来的独有命中、排名挤出与任务线索差异。

### 2026-12-05

- [FineCR](../daily-learning/261205-TaufiqulIslamKhan-FineCR/README.md) · Tags：代码审查、测试有效性、审查评价 · Taufiqul Islam Khan 等（原稿未标通讯作者） · arXiv / 2026 · [2612.01019v1](https://arxiv.org/html/2612.01019v1) · 主题：同一审查轮次的发现与落实 · 价值：将参考问题覆盖、测试证据与补丁要求满足度分开衡量。

### 2026-12-04

- [Context Language Models](../daily-learning/261204-RulinShao-ContextLanguageModels/README.md) · Tags：上下文管理、Agent、缓存、强化学习 · Rulin Shao 等（一作兼通讯） · arXiv / 2026 · [2609.37725v1](https://arxiv.org/html/2609.37725v1) · 主题：把实时上下文变成下一轮输入的可编辑状态 · 价值：分开检验状态管理、学习策略与重新计算的成本。

### 2026-12-03

- [CIVER](../daily-learning/261203-XinyuanSong-CIVER/README.md) · Tags：代码审查、目标修复、负对照 · Xinyuan Song 等（原稿未标通讯作者） · arXiv / 2026 · [2610.36010v1](https://arxiv.org/html/2610.36010v1) · 主题：配对验证评论有效性 · 价值：分离目标修复、无关编辑与等价变换，检验审查结论为何改变。

### 2026-12-02

- [Fragmented Markers, Mixed Results](../daily-learning/261202-AnnemarieWittig-ProductivityMarkers/README.md) · Tags：AI 编码助手、生产力、构念效度 · Annemarie Wittig、Alina Mailach、Norbert Siegmund · ASE 2026 · [DOI](https://doi.org/10.1145/3832783.3834386) · 主题：两阶段系统综述 · 价值：先区分测量对象和报告口径，再解释生产力结果的方向。

### 2026-12-01

- [Diffs Are Cheap](../daily-learning/261201-ZijianLuo-TrajectoryReview/README.md) · Tags：代码审查、开发轨迹、证据组织 · Zijian Luo 等（通讯 Pengfei Gao） · arXiv / 2026 · [2611.31316v1](https://arxiv.org/html/2611.31316v1) · 主题：固定补丁比较轨迹审查方式 · 价值：对比证据组织、参考召回与全审查成本，并提示需求描述需要配平。

## 待精读论文

（暂无已排期）
