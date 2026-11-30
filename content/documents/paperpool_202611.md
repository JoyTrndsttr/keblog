# Paper Pool · 2026-11

> 2026 年 11 月精读记录。11 月 1 日为用户指定的计划外精读；其余条目按每日计划或用户加急要求归档。

## 已精读论文

### 2026-11-30

- **CCISolver: End-to-End Detection and Repair of Method-Level Code-Comment Inconsistency**
  - 简称：[CCISolver](https://38-76-161-31.sslip.io/daily-learning/?paper=261130-RenyiZhong-CCISolver)
  - Tags：`2026` `TSE` `Code Review` `Annotation Reliability` `Dataset Quality` `Code-Comment Inconsistency`
  - 作者：Renyi Zhong、Yintong Huo、Wenwei Gu、Jinxi Kuang、Zhihan Jiang、Guangba Yu、Yichen Li（通讯）、David Lo、Michael R. Lyu
  - Venue / 年份：IEEE Transactions on Software Engineering / 2026
  - DOI / 原文：[10.1109/TSE.2026.3689089](https://doi.org/10.1109/TSE.2026.3689089)；[arXiv v1](https://arxiv.org/html/2506.20558v1)
  - 主题：方法级代码与注释事实冲突、标签核验、两阶段检测与修复。
  - 一句话价值：改过注释只能提供候选；分开验证事实矛盾、检测、修复与全流程代价。

### 2026-11-29

- **Predicting Acceptance and Review Effort in Human and Agent Pull Requests**
  - 简称：[PR Review Effort](https://38-76-161-31.sslip.io/daily-learning/?paper=261129-KartikPansuriya-PRReviewEffort)
  - Tags：`2026` `Code Review` `Coding Agents` `Leakage` `Empirical SE`
  - 作者：Kartik Ghanshyambhai Pansuriya、Ehsan Ghorbani、Deepak Singh、Eman Abdullah AlOmar（Stevens Institute of Technology；阅读版本未单列通讯作者）
  - Venue / 年份：IEEE COMPSAC 2026
  - DOI / 原文：[10.1109/COMPSAC69091.2026.00052](https://doi.org/10.1109/COMPSAC69091.2026.00052)；[arXiv v1](https://arxiv.org/html/2607.12057v1)
  - 主题：开单时信息、PR 合并预测、审查开销、作者类型与多数类基线。
  - 一句话价值：PR 合并和审查负担是不同的标签；高 F1 的背后可能只有有限的排序信号。

### 2026-11-28

- **How Much Do Coding Agents Over-Edit, and Why? An Empirical Study of Unneeded Edits in Repository-Level Agent Patches**
  - 简称：[OverEdit](https://38-76-161-31.sslip.io/daily-learning/?paper=261128-AakashGoel-OverEdit)
  - Tags：`2026` `Coding Agents` `Empirical SE` `Patch Necessity` `Trajectory`
  - 作者：Aakash Goel、Benjamin Steenhoek（共同一作）、Yu Hu（Microsoft；原文未单列通讯作者）
  - Venue / 年份：arXiv 预印本，2026
  - arXiv / 原文：[2611.34875](https://arxiv.org/abs/2611.34875)
  - 主题：仓库级补丁逐块撤回、轨迹归因、任务测试与行为判据、补丁裁剪
  - 一句话价值：补丁更长不代表代码更冗余；必要性取决于显式判据，换一种判据会改变人机对比的方向。

### 2026-11-27

- **RepoEviAgent: Scalable Synthesis of Evidence-Grounded Repository-Level Question Answering Tasks**
  - 简称：[RepoEviAgent](https://38-76-161-31.sslip.io/daily-learning/?paper=261127-AoqiHu-RepoEviAgent)
  - Tags：`2026` `Repository Understanding` `Evidence` `Benchmark` `Coding Agents`
  - 作者：Aoqi Hu（新加坡国立大学）、Yueao Xing（北京邮电大学）
  - Venue / 年份：arXiv 预印本，2026
  - DOI / 原文：[arXiv:2611.31873](https://arxiv.org/abs/2611.31873)；[完整 v1](https://arxiv.org/html/2611.31873v1)
  - 主题：基于真实 PR 的可执行仓库问答合成、事实级评分和训练轨迹蒸馏。
  - 一句话价值：用逐项必需证据衡量仓库理解；可借鉴评分粒度，但不能据此推断额外上下文的因果作用。

### 2026-11-26

- **Edit-Induced Dependency Mismatch: Propagation Omissions, Recovery, and Evaluation Blind Spots in Coding Agents**
  - 简称：[Dependency Mismatch](https://38-76-161-31.sslip.io/daily-learning/?paper=261126-FeiDing-DependencyMismatch)
  - Tags：`2026` `Coding Agents` `Change Impact` `Trajectory Audit` `Evaluation`
  - 作者：Fei Ding（独立作者、通讯；Alibaba Group）
  - Venue / 年份：arXiv 预印本，2026
  - DOI / 原文：[arXiv:2611.29242](https://arxiv.org/abs/2611.29242)；[完整 v1](https://arxiv.org/html/2611.29242v1)
  - 主题：编辑后的消费者义务、盲审与范围争议、轨迹内恢复、固定补丁重放、定向复核对照。
  - 一句话价值：测试全过也能伴随下游语义缺失；同一轨迹既可能恢复一个依赖，又留下另一个终态遗漏，须分别计量。

### 2026-11-25

- **sudo L7: Can Coding Agents Act Like Staff Engineers?**
  - 简称：[sudo L7](https://38-76-161-31.sslip.io/daily-learning/?paper=261125-NickHeiner-SudoL7)
  - Tags：`2026` `Coding Agents` `Benchmark` `Rubric` `Construct Validity`
  - 作者：Nick Heiner（一作）、Ian Niebres、Suhaas Garre、Sushant Mehta、Edwin Chen；Surge AI，原文只列团队联系邮箱。
  - Venue / 年份：NeurIPS 2026 Workshop on Interpreting Agent Behavior（arXiv v1）
  - DOI / 原文：[arXiv:2611.30517](https://arxiv.org/abs/2611.30517)；[论文全文](https://arxiv.org/html/2611.30517v1)；[榜单](https://surgehq.ai/benchmarks/sudo-l7)
  - 主题：专家写题与原子规则、工程判断、严格通过口径、按任务重复、判分人与模型一致性。
  - 一句话价值：可执行测试只提供一类证据；60个任务的严格门槛可区分功能完成、对上下文的判断和如实报告，正式裁判未公开与复标直接对照。

### 2026-11-24

- **Echoes of AI: Investigating the downstream effects of AI assistants on software maintainability**
  - 简称：[Echoes of AI](https://38-76-161-31.sslip.io/daily-learning/?paper=261124-MarkusBorg-EchoesOfAI)
  - Tags：`2026` `EMSE` `AI-assisted Development` `Maintainability` `Causal DAG` `Randomized Experiment`
  - 作者：Markus Borg（一作、通讯）、Dave Hewett、Nadim Hagatulah、Noric Couderc、Emma Söderberg、Donald Graham、Uttam Kini、Dave Farley；CodeScene、隆德大学、Equal Experts、Continuous Delivery
  - Venue / 年份：Empirical Software Engineering 31:161，2026
  - DOI / 原文：[10.1007/s10664-026-10889-1](https://doi.org/10.1007/s10664-026-10889-1)；[正式刊版PDF](https://link.springer.com/content/pdf/10.1007/s10664-026-10889-1.pdf)；[分析代码](https://github.com/codescene-research/echoes-of-ai-emse-2025)
  - 主题：前阶段 AI 使用观察、后阶段随机分配代码来源、短期可维护性、DAGitty、贝叶斯先验敏感性。
  - 一句话价值：把生成者与接手者分开，第一轮观察到更快，第二轮未发现明确的平均效率和质量差异；分配图与DAG分别交代随机化和效应路径。

### 2026-11-23

- **Provenance Before Prose: Claim-Locked Reporting for Statistical Text Generation**
  - 简称：[Claim-Locked Reporting](https://38-76-161-31.sslip.io/daily-learning/?paper=261123-XiaoFan-ClaimLockedReporting)
  - Tags：`2026` `EMNLP` `Provenance` `Reproducibility` `Claim Governance` `Statistical Reporting`
  - 作者：Xiao Fan、Jingyuan Li（通讯作者）、Hongbin Guo、Yubo Han、Yi Zhang（通讯作者）；西安电子科技大学
  - Venue / 年份：EMNLP 2026 主会
  - DOI / 原文：[10.18653/2026.emnlp-main.357](https://aclanthology.org/2026.emnlp-main.357/)；[完整15页PDF](https://aclanthology.org/2026.emnlp-main.357.pdf)；[公开参考实现](https://github.com/XiuFan719/Claim-Locked-Reporting)
  - 主题：统计结论账本、单向措辞治理、确定性数值和方向、跨种子复现、盲审和数字告警校准。
  - 一句话价值：锁定结论替代模型选槽，影像和试验数值复现率分别提高37.4和20.5个百分点，但数字的稳定性不等于证据真实，且告警须核查其危害。

### 2026-11-22

- **Talking to Itself While Coding: What Makes Comments Help Code Generation?**
  - 简称：[Comment Content](https://38-76-161-31.sslip.io/daily-learning/?paper=261122-DangfengPan-CommentContent)
  - Tags：`2026` `EMNLP Findings` `Code Generation` `Context Intervention` `Prompting` `Experimental Design`
  - 作者：Dangfeng Pan、Zhensu Sun（通讯作者）、Cenyuan Zhang、David Lo、Xiaoning Du；Monash University、Singapore Management University
  - Venue / 年份：Findings of EMNLP 2026
  - DOI / 原文：[10.18653/2026.findings-emnlp.916](https://aclanthology.org/2026.findings-emnlp.916/)；[完整25页PDF](https://aclanthology.org/2026.findings-emnlp.916.pdf)；[官方数据和代码](https://github.com/pdfCN/What-Makes-Comments-Help-Code-Generation)
  - 主题：注释形态与意图的观察分析、强源前缀、同题最小语义改写、错题及等长噪声、仓库级类生成、模型自拟注释。
  - 一句话价值：在源成功匹配题上正确注释平均提高17.2个百分点，最小改错使四个模型的增益消失；同题表面对照可作为语义效应诊断，不将后见之明的优质前缀等同可部署策略。

### 2026-11-21

- **Done, But Still Working: Anytime Evaluation of When Coding Agents Should Stop**
  - 简称：[Anytime Stopping](https://38-76-161-31.sslip.io/daily-learning/?paper=261121-ZeruiYang-AnytimeStopping)
  - Tags：`2026` `arXiv` `Coding Agents` `Anytime Evaluation` `Early Stopping` `Patch Validity`
  - 作者：Zerui Yang、Quan Xue、Miaomiao Dong、Chaorui Zhang、Xuanyu Zheng、Xiyuan Wang、Haolin Ruan、Xueyan Niu、Guangcheng Song、Weixi Zhang、Wei Han、Bo Bai；通讯作者 Zerui Yang、Chaorui Zhang；Huawei Technologies Ltd.
  - Venue / 年份：arXiv 2026，未确认正式会议录用
  - DOI / 原文：[arXiv:2611.22901v1](https://arxiv.org/abs/2611.22901v1)；[完整22页PDF](https://arxiv.org/pdf/2611.22901v1)
  - 主题：可观察前缀、停止与补丁回选、固定轨迹配对、触发与净修复分解、停止蒸馏、补丁抽取及评分敏感性。
  - 一句话价值：同一补丁两次自测通过即停，386条确认运行省22.8%，但补丁评分修正后质量差−1.0点且未确立非劣；只在不改变前缀时才能复用原轨迹估计策略效果。

### 2026-11-20

- **Context Has a Price: Adding and Removing Context for LLM Coding Agents under Prefix Caching**
  - 简称：[Context Price](https://38-76-161-31.sslip.io/daily-learning/?paper=261120-ZeruiYang-ContextPrice)
  - Tags：`2026` `arXiv` `Prefix Caching` `Context Management` `Agent Cost` `Evaluation Validity`
  - 作者：Zerui Yang、Miaomiao Dong、Quan Xue、Chaorui Zhang、Xuanyu Zheng、Xiyuan Wang、Haolin Ruan、Xueyan Niu、Guangcheng Song、Weixi Zhang、Wei Han、Bo Bai；通讯作者 Zerui Yang、Chaorui Zhang；Huawei Technologies Ltd.
  - Venue / 年份：arXiv 2026，未确认正式会议录用
  - DOI / 原文：[arXiv:2611.22238v1](https://arxiv.org/abs/2611.22238v1)；[完整25页PDF](https://arxiv.org/pdf/2611.22238v1)
  - 主题：检索证据生命周期、前缀缓存回本、滚动/批量/摘要、固定动作核算与在线行为、成本蒸馏、质量补丁抽取及并发缓存偏差。
  - 一句话价值：缓存一折时滚动删除在两模型涨价116%/87%，无折扣时省19%/25%；检索少搜未建立修复增益，提示全链路费用、真实曝光与动态行为必须分开，且质量评分仍有工作区补丁抽取局限。

### 2026-11-19

- **Agents Are Systems, Not Models: Rethinking Agentic Evaluation**
  - 简称：[Agent Systems](https://38-76-161-31.sslip.io/daily-learning/?paper=261119-LuisWiedmann-AgentSystems)
  - Tags：`2026` `arXiv` `Agent Evaluation` `Factorial Design` `Run Variance` `Verification`
  - 作者：Luis Wiedmann、Leander Girrbach、Cordelia Schmid、Zeynep Akata（原文未单独标注通讯作者）
  - Venue / 年份：arXiv 2026，未确认正式会议录用
  - DOI / 原文：[arXiv:2610.01618v1](https://arxiv.org/abs/2610.01618v1)；[完整28页PDF](https://arxiv.org/pdf/2610.01618v1)；[官方代码](https://github.com/lusxvr/rethinking-agent-evaluation)
  - 主题：五轴析因、每配置五次重复、完成率与条件质量、信息和时间交互、弱工具拒绝、验证工具、自动轨迹分类及成本口径。
  - 一句话价值：三个正向任务跨门槛后的配置内方差占53.9%，信息在Qwen主实验最强但Claude预算更重要；真实标签oracle改变检查行为，提醒固定曝光、重复噪声与缓存费用须分别评估。

### 2026-11-18

- **Vulnerability Localization Benchmark: Measuring Agentic Security Analysis at Repository Scale**
  - 简称：[VLoc Bench](https://38-76-161-31.sslip.io/daily-learning/?paper=261118-AmanPriyanshu-VLocBench)
  - Tags：`2026` `arXiv` `Vulnerability Localization` `Benchmark Validity` `Patch Labels` `Agent Evaluation`
  - 作者：Aman Priyanshu、Supriti Vijay、Kimia Majd（前三位共同一作及明确通讯作者），Xuhong He、Fraser Burch、Takahiro Matsumoto、Jianliang He、Baturay Saglam、Arthur Goldblatt、Zhuoran Yang、Amin Karbasi
  - Venue / 年份：Foundation AI Technical Report 002；arXiv 2026，未核实正式会议录用
  - DOI / 原文：[arXiv:2609.15939v1](https://arxiv.org/abs/2609.15939v1)；[完整29页PDF](https://arxiv.org/pdf/2609.15939v1)；[官方代码及manifest](https://github.com/cisco-foundation-ai/vulnerability-localization-benchmark)
  - 主题：500条CWE-only仓库任务、修复前定位与修复后阴性判断、27模型和4静态工具、仓库结构回归、终态失败分类及评分审计。
  - 一句话价值：最强文件F1为0.229，但高阴性率可能包含未提交失败；公开数据19条空CWE、输入签名469组，与Antares共享基准而非独立验证，为CPI的标签、独立任务与证据传递提供直接边界。

- **SweRank: Software Issue Localization with Code Ranking**
  - 简称：[SweRank](https://38-76-161-31.sslip.io/daily-learning/?paper=261118-RevanthGangiReddy-SweRank)
  - Tags：`2026` `ICLR` `Issue Localization` `Retrieve and Rerank` `Hard Negatives` `Cost Evaluation`
  - 作者：Revanth Gangi Reddy、Tarun Suresh、JaeHyeok Doo、Ye Liu、Xuan Phi Nguyen、Yingbo Zhou、Semih Yavuz、Caiming Xiong、Heng Ji、Shafiq Joty（前三位共同一作；原文未明确指定通讯作者）
  - Venue / 年份：ICLR 2026
  - DOI / 原文：[arXiv:2505.07849v2](https://arxiv.org/abs/2505.07849v2)；[完整20页PDF](https://arxiv.org/pdf/2505.07849v2)；[ICLR正式记录](https://proceedings.iclr.cc/paper_files/paper/2026/hash/7f6901ebab786e43b21530328fc989ca-Abstract-Conference.html)；[代码](https://github.com/SalesforceAIResearch/SweRank)
  - 主题：真实PR定位监督、一致性过滤、困难负例、首位编号训练、滑窗重排、全目标覆盖与端到端费用边界。
  - 一句话价值：274例Lite上大检索器/32B重排函数Acc@10为82.12%/88.69%，提供强低交互定位基线；未改函数负例不能直接当CPI无关上下文，候选上限、粒度和累计开销须分开。

### 2026-11-17

- **GraphScent: Calibrating Directional Relevance Signals for Bounded-Context Code Localization**
  - 简称：[GraphScent](https://38-76-161-31.sslip.io/daily-learning/?paper=261117-RameshArvindNaagarajan-GraphScent)
  - Tags：`2026` `arXiv` `Code Localization` `Directional Graph` `Calibration` `Bounded Context`
  - 作者：Ramesh Arvind Naagarajan（单作者；开姆尼茨工业大学；原文未另行标注通讯作者）
  - Venue / 年份：arXiv 2026；Gemma 4 Developer Agent Paper Track 投稿，非已确认录用
  - DOI / 原文：[arXiv:2611.17527v1](https://arxiv.org/abs/2611.17527v1)；[完整18页PDF](https://arxiv.org/pdf/2611.17527v1)；[作者工件](https://www.kaggle.com/datasets/rameshln/graphscent-bench-gemma4)
  - 主题：结构方向的相关性诊断、关系条件校准、有界无状态图搜索、六候选终选、遗漏参考文件提示及工件一致性审查。
  - 一句话价值：31B词面困难集实体命中12.8%→23.4%，总体41.7%→43.6%；方向信号强于复杂组件的普遍必要性证据，适合借鉴曝光—保留—终选漏斗与配对方向诊断（加急精读）。

- **LocAgent: Graph-Guided LLM Agents for Code Localization**
  - 简称：[LocAgent](https://38-76-161-31.sslip.io/daily-learning/?paper=261117-ZhaolingChen-LocAgent)
  - Tags：`2025` `ACL` `Code Localization` `Heterogeneous Graph` `Agent Tools` `Context Representation`
  - 作者：Zhaoling Chen、Xiangru Tang、Gangda Deng、Fang Wu、Jialong Wu、Zhiwei Jiang、Viktor Prasanna、Arman Cohan、Xingyao Wang（前三位共同一作；PDF明确通讯作者：Xiangru Tang）
  - Venue / 年份：ACL 2025 Long Papers
  - DOI / 原文：[10.18653/v1/2025.acl-long.426](https://doi.org/10.18653/v1/2025.acl-long.426)；[完整17页正式PDF](https://aclanthology.org/2025.acl-long.426.pdf)；[代码](https://github.com/gersteinlab/LocAgent)
  - 主题：异构代码图、四层稀疏索引、三工具与分级可见性、成功轨迹微调、Loc-Bench及定位到修复的传导。
  - 一句话价值：同Claude下函数Acc@10为77.37%对70.07%，下游Pass@10增加4.01个百分点；为区分发现身份、源码曝光和筛选提供直接基线，原文格式/训练计数差异已核对。

- **NINJA: A Navigator–Inspector Joint Architecture for Context-Efficient Issue Localization**
  - 简称：[NINJA](https://38-76-161-31.sslip.io/daily-learning/?paper=261117-WenkaiFang-NINJA)
  - Tags：`2026` `arXiv` `Issue Localization` `Multi-Agent` `Context Isolation` `Support Locations`
  - 作者：Wenkai Fang、Shunyu Liu、Wei Luo、Zihao Wu、Yang Zhou、Tongya Zheng、Wotao Yin、Jialie Shen、Leszek Rutkowski、Mingli Song、Dacheng Tao（PDF明确通讯作者：Shunyu Liu）
  - Venue / 年份：arXiv 2026；PDF的会议页脚不作为录用确认
  - DOI / 原文：[arXiv:2611.10027v1](https://arxiv.org/abs/2611.10027v1)；[PDF](https://arxiv.org/pdf/2611.10027)；[代码](https://github.com/wantbook-book/NINJA)
  - 主题：全局导航与独立局部检查、多轮调度和状态账本、分角色后训练、等预算定位及oracle支持位置的修复效用。
  - 一句话价值：相近token下函数覆盖仍有优势但并非各指标全胜，gold支持位置带来4.6个百分点修复收益，适合对照Seer的证据管理与真实支持预测缺口（用户要求加急精读）。

- **CORE-Bench: A Comprehensive Benchmark for Code Retrieval in the Era of Agentic Coding**
  - 简称：[CORE-Bench](https://38-76-161-31.sslip.io/daily-learning/?paper=261117-FuweiZhang-COREBench)
  - Tags：`2026` `EMNLP` `Code Retrieval` `Repository Context` `Relevance Annotation` `Agentic Coding`
  - 作者：Fuwei Zhang、Yanzhao Zhang、Mingxin Li、Dingkun Long、Lexiang Hu、Pengjun Xie、Fuzhen Zhuang、Zhao Zhang（通讯作者：Fuzhen Zhuang、Zhao Zhang）
  - Venue / 年份：EMNLP 2026
  - DOI / 原文：[正式29页论文](https://aclanthology.org/2026.emnlp-main.1604.pdf)；arXiv:2606.11864；[评测代码](https://github.com/zhangfw123/CORE-Bench-Eval)
  - 主题：仓库版本内的编辑位置与支持上下文检索、轨迹候选和模型裁决、文件级白名单验证、领域微调及请求改写。
  - 一句话价值：将检索目标扩至补丁之外，提供上下文集合效用证据，同时留下等预算单块干扰与因果必要性问题，可用于校准CPI研究定位（用户要求加急精读）。

### 2026-11-16

- **SWE-Search: Enhancing Software Agents with Monte Carlo Tree Search and Iterative Refinement**
  - 简称：[SWE-Search](https://38-76-161-31.sslip.io/daily-learning/?paper=261116-AntonisAntoniades-SWESearch)
  - Tags：`2025` `ICLR` `Software Agents` `MCTS` `State Feedback` `Inference-time Compute` `Patch Selection`
  - 作者：Antonis Antoniades、Albert Örwall（共同一作、原文明示通讯联系人）、Kexun Zhang、Yuxi Xie、Anirudh Goyal、William Wang
  - Venue / 年份：ICLR 2025
  - DOI / 原文：[arXiv:2410.20285v6](https://arxiv.org/abs/2410.20285v6)；[完整31页PDF](https://arxiv.org/pdf/2410.20285v6)；[代码](https://github.com/aorwall/moatless-tree-search)
  - 主题：代码状态回退、阶段专用价值反馈、树搜索和候选补丁裁决；五模型SWE-bench Lite评估及五次基线对照。
  - 一句话价值：搜索对一次基线均有提高，但额外成本约5–14倍，五次重试后DeepSeek/Llama候选覆盖差距仅1.3/0.6个百分点，适合学习有证据的回访而非机械增加讨论。

### 2026-11-15

- **Large Language Models for In-File Vulnerability Localization Can Be “Lost in the End”**
  - 简称：[Lost in the End](https://38-76-161-31.sslip.io/daily-learning/?paper=261115-FrancescoSovrano-LostInTheEnd)
  - Tags：`2025` `FSE` `Vulnerability Localization` `Position Effect` `Context Length` `Controlled Evaluation`
  - 作者：Francesco Sovrano; Adam Bauer; Alberto Bacchelli（ETH Zurich Collegium Helveticum、University of Zurich；原文未明确标注通讯作者）
  - Venue / 年份：FSE 2025
  - DOI / 原文：[arXiv:2502.06898v1](https://arxiv.org/abs/2502.06898v1)；[完整24页PDF](https://arxiv.org/pdf/2502.06898)；[实验工件](https://doi.org/10.5281/zenodo.14840519)
  - 主题：794个漏洞的文件级定位、相同漏洞的位置与长度变体、切块召回与误报权衡、评分及统计范围审查。
  - 一句话价值：长代码后部未必出现端部优势；切块平均相对召回提升超过37%但增加误报，为区分筛选内容效应与位置、长度效应提供任务内依据。

### 2026-11-14

- **SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering**
  - 简称：[SWE-agent](https://38-76-161-31.sslip.io/daily-learning/?paper=261114-JohnYang-SWEAgent)
  - Tags：software engineering agents; agent-computer interface; tool feedback; context management
  - 作者：John Yang、Carlos E. Jimenez（共同一作、明确通讯联系人）、Alexander Wettig、Kilian Lieret、Shunyu Yao、Karthik Narasimhan、Ofir Press
  - Venue / 年份：NeurIPS 2024
  - DOI / 原文：10.52202/079017-1601；arXiv:2405.15793；https://proceedings.neurips.cc/paper_files/paper/2024/file/5a7c947568c1b1328ccc5230172e1e7c-Paper-Conference.pdf
  - 主题：以专用搜索、行范围编辑、错误恢复和历史管理改善语言模型的软件工程操作接口。
  - 一句话价值：同一 GPT-4 Turbo 在 SWE-bench Lite 上由 Shell-only 11% 提高到18%；逐条搜索反而只有12%，说明接口应帮助证据收敛而不是增加操作。

### 2026-11-13

- **Demystifying LLM-Based Software Engineering Agents**
  - 简称：[Agentless](https://38-76-161-31.sslip.io/daily-learning/?paper=261113-ChunqiuStevenXia-Agentless)
  - Tags：`2025` `FSE` `Hierarchical Localization` `Context Representation` `Patch Selection` `Benchmark Validity`
  - 作者：Chunqiu Steven Xia; Yinlin Deng; Soren Dunn; Lingming Zhang（前两位同等贡献；正式论文未明确标注通讯作者）
  - Venue / 年份：FSE 2025，Proceedings of the ACM on Software Engineering 2(FSE)，Article FSE037，24页
  - DOI / 原文：[10.1145/3715754](https://doi.org/10.1145/3715754)；[正式PDF](https://lingming.cs.illinois.edu/publications/fse2025.pdf)；[arXiv:2407.01489](https://arxiv.org/abs/2407.01489)（预印本题名：Agentless: Demystifying LLM-based Software Engineering Agents）；[代码](https://github.com/OpenAutoCoder/Agentless)
  - 主题：固定三阶段流水线、目录与向量检索结合、文件骨架、分支修复、复现/回归测试选择、SWE-bench Lite-S与Verified。
  - 一句话价值：骨架表示保留率56.67%→62%；同40补丁下独立分支修好96题、先合并上下文85题，揭示表示时机与候选汇合方式比单纯增删上下文更值得研究。

### 2026-11-12

- **OrcaLoca: An LLM Agent Framework for Software Issue Localization**
  - 简称：[OrcaLoca](https://38-76-161-31.sslip.io/daily-learning/?paper=261112-ZhongmingYu-OrcaLoca)
  - Tags：`2025` `ICML` `Issue Localization` `Code Graph` `Action Scheduling` `Context Pruning`
  - 作者：Zhongming Yu; Hejia Zhang; Yujie Zhao; Hanxian Huang; Matrix Yao; Ke Ding; Jishen Zhao（Zhongming Yu 与 Hejia Zhang 共同一作；明确通讯作者：Jishen Zhao）
  - Venue / 年份：ICML 2025，PMLR 267:73416–73436
  - DOI / 原文：[PMLR正式发表页](https://proceedings.mlr.press/v267/yu25x.html)；[arXiv:2502.00350v2](https://arxiv.org/abs/2502.00350v2)；[完整20页PDF](https://arxiv.org/pdf/2502.00350v2)；[代码](https://github.com/fishmingyu/OrcaLoca)
  - 主题：动态搜索优先级、实体去重、类/文件与歧义分解、代码图距离上下文裁剪、辅助复现器；定位/修复指标分离、93题消融与成本证据。
  - 一句话价值：同模型及修复后端下解决率由34.67%升至41.00%，搜索安排与上下文管理已有直接先例；对当前文件级定位更重要的缺口是范围证据、竞争机制和最终选择之间的传递。

### 2026-11-11

- **Issue Localization via LLM-Driven Iterative Code Graph Searching**
  - 简称：[CoSIL](https://38-76-161-31.sslip.io/daily-learning/?paper=261111-ZhonghaoJiang-CoSIL)
  - Tags：`2025` `ASE` `Issue Localization` `Code Graph` `Iterative Search` `Context Pruning`
  - 作者：Zhonghao Jiang; Xiaoxue Ren; Meng Yan; Wei Jiang; Yong Li; Zhongxin Liu（明确通讯作者：Zhongxin Liu）
  - Venue / 年份：ASE 2025 Research Papers，3034–3045
  - DOI / 原文：[10.1109/ASE63991.2025.00249](https://doi.org/10.1109/ASE63991.2025.00249)；[arXiv:2503.22424v3](https://arxiv.org/abs/2503.22424v3)；[完整17页PDF含补充材料](https://arxiv.org/pdf/2503.22424v3)；[论文工件](https://github.com/ZJU-CTAG/CoSIL)
  - 主题：文件导入关系扩展、函数级迭代搜索、相关性裁剪与短上下文反思；四个RQ、修复与定位指标分离、跨模型成本及新旧实现核对。
  - 一句话价值：32B函数Top-1比最强基线高18.6/12.0个百分点，消融以迭代搜索贡献最大；为搜索中上下文管理提供直接近邻，并将可恢复证据状态与方向提示、正文过滤区分开。

### 2026-11-10

- **Causal Agent Replay: Counterfactual Attribution for LLM-Agent Failures**
  - 简称：[Causal Agent Replay](https://38-76-161-31.sslip.io/daily-learning/?paper=261110-JaineetShah-CausalAgentReplay)
  - Tags：`2026` `arXiv` `Causal Attribution` `Counterfactual Replay` `Shapley Value` `Stochastic Policy`
  - 作者：Jaineet Shah（唯一作者；原文机构与通讯作者均未明确标注）
  - Venue / 年份：arXiv cs.LG / cs.AI，2026；未核实正式发表 venue
  - DOI / 原文：[arXiv:2606.08275v1](https://arxiv.org/abs/2606.08275v1)；[完整5页PDF](https://arxiv.org/pdf/2606.08275v1)；[固定版本工件](https://github.com/jaineet17/causal-agent-replay/tree/db90fa28b97164c35e7c524e4597b8cbdb3035af)
  - 主题：五类Agent步骤干预、同策略重采样、最后可救援点、Monte Carlo Shapley交互分配、合成验证与回放/语义对齐边界。
  - 一句话价值：为GraphLocator同状态分叉区分救援位置、内容处理效应与交互归因；合成机制的0.91总效果不证明真实Agent唯一根因，绝对步骤对齐也不保证状态一致。

### 2026-11-09

- **Attributing Agent Failures to Their History Needs an Executed Counterfactual: Toward a Reporting Standard**
  - 简称：[Executed Counterfactual](https://38-76-161-31.sslip.io/daily-learning/?paper=261109-EgorPakhomov-ExecutedCounterfactual)
  - Tags：`2026` `IAB Workshop` `Causal Attribution` `Counterfactual Replay` `History Intervention` `Measurement Validity`
  - 作者：Egor Pakhomov; Erik Nijkamp（Salesforce AI Research；原文未明确标注通讯作者）
  - Venue / 年份：NeurIPS 2026 Interpreting Agent Behavior（IAB）Workshop，非归档
  - DOI / 原文：[arXiv:2611.05650v1](https://arxiv.org/abs/2611.05650v1)；[完整20页PDF](https://arxiv.org/pdf/2611.05650v1)；[完整HTML](https://arxiv.org/html/2611.05650v1)
  - 主题：历史因果归因的回放验证标准；载体分类混杂、快照遗漏随机流、原运行对照、TRACE复现、未执行八臂设计与二手文献编码边界。
  - 一句话价值：把“分支彼此一致”与“恢复忠实于原轨迹”分开，为GraphLocator同状态决策分叉提供前置验证依据；模型无关警示测量不证明真实Agent历史污染的效应。

### 2026-11-08

- **Separating Semantic Competition from Context Length in RAG Reading**
  - 简称：[Semantic Competition](https://38-76-161-31.sslip.io/daily-learning/?paper=261108-VyzantinosRepantis-SemanticCompetition)
  - Tags：`2026` `arXiv` `RAG` `Controlled Evaluation` `Semantic Competition` `Matched Context`
  - 作者：Vyzantinos Repantis; Ameya Gawde; Harshvardhan Singh; Rohit Alekar; Cien Zhang; Svetlana Karslioglu; Akash Vishwakarma（Meta Platforms；原文未明确标注通讯作者）
  - Venue / 年份：arXiv cs.CL / cs.IR，2026；未核实正式发表 venue
  - DOI / 原文：[arXiv:2605.27294v1](https://arxiv.org/abs/2605.27294v1)；[完整 PDF](https://arxiv.org/pdf/2605.27294v1)；[作者实验工件](https://github.com/repantis-ai/rag-semantic-competition)
  - 主题：固定二十片段与近似平均输入长度，用真实远排名材料替换高排名负例；覆盖保留率、右删失半衰点、配对统计、片段设置敏感性及公开工件审计。
  - 一句话价值：给 token 与材料数量分离提供直接对照先例；工件揭示 gold 位置未配对固定、跨长度解码与评分变化，不能夸为纯语义竞争的完整因果识别。

### 2026-11-07

- **Right for the Wrong Reasons: Diagnosing Syntactic Heuristics in Natural Language Inference**
  - 简称：[HANS](https://38-76-161-31.sslip.io/daily-learning/?paper=261107-RThomasMcCoy-HANS)
  - Tags：`2019` `ACL` `Controlled Evaluation` `NLI` `Shortcut Learning` `Generalization`
  - 作者：R. Thomas McCoy; Ellie Pavlick; Tal Linzen（Johns Hopkins University、Brown University；原文未明确标注通讯作者）
  - Venue / 年份：ACL 2019，3428–3448
  - DOI / 原文：[10.18653/v1/P19-1334](https://doi.org/10.18653/v1/P19-1334)；[正式21页PDF](https://aclanthology.org/P19-1334.pdf)；[数据与代码](https://github.com/tommccoy1/hans)
  - 主题：三种句法捷径的受控挑战、正反例、人类检验、训练增强、五组类别留出与外部迁移。
  - 一句话价值：用能区分替代解释的对照审查高分，避免把模板记忆或新捷径当作鲁棒理解；为盲化输入与答案空间控制提供方法论参照，不直接证明代码上下文的因果效应。

### 2026-11-06

- **The Powerless Noise: How Experimental Settings Shape the Reported Power of Noise**
  - 简称：[Powerless Noise](https://38-76-161-31.sslip.io/daily-learning/?paper=261106-MichalMazuryk-PowerlessNoise)
  - Tags：`2026` `SIGIR` `Reproducibility` `RAG` `Noise` `Prompting` `Evaluation`
  - 作者：Michał Mazuryk; Fleur Dolmans; Louis Gehringer; Ina Klaric; Jia-Huei Ju; Mohammad Aliannejadi（University of Amsterdam；原文未明确指定通讯作者）
  - Venue / 年份：SIGIR 2026 Reproducibility Track
  - DOI / 原文：[10.1145/3805712.3808556](https://doi.org/10.1145/3805712.3808556)；[arXiv:2607.03615v2](https://arxiv.org/abs/2607.03615v2)；[完整 HTML](https://arxiv.org/html/2607.03615v2)；[复现代码](https://github.com/ina0105/The-Power-of-Noise-Reproduction)
  - 主题：复现随机检索噪声收益，分离量化、模型、聊天模板、输出上限与任务指令的影响；覆盖附录输出错误及跨表报告不一致。
  - 一句话价值：先核查短输出截断和评分协议，再解释上下文干扰曲线；噪声收益对配置敏感，但不能据此断言随机上下文永远无用。

### 2026-11-05

- **Making Retrieval-Augmented Language Models Robust to Irrelevant Context**
  - 简称：[Retrieval Robustness](https://38-76-161-31.sslip.io/daily-learning/?paper=261105-OriYoran-RetrievalRobustness)
  - Tags：`2024` `ICLR` `RAG` `Irrelevant Context` `NLI` `Multi-hop Reasoning` `Robustness`
  - 作者：Ori Yoran; Tomer Wolfson; Ori Ram; Jonathan Berant（Tel Aviv University、Allen Institute for AI；原文未明确指定通讯作者）
  - Venue / 年份：ICLR 2024
  - DOI / 原文：[arXiv:2310.01558v2](https://arxiv.org/abs/2310.01558v2)；[完整 HTML](https://arxiv.org/html/2310.01558v2)；[代码、数据与模型](https://github.com/oriyor/ret-robust)
  - 主题：五类问答任务中的检索干扰、NLI回退与混合噪声微调；覆盖附录中的跨任务泛化、错误分析及提示配置。
  - 一句话价值：把“检索看起来相关”“能直接推出答案”和“实际上帮助回答”分开；小规模混合训练增强鲁棒性，但不能据此认证仓库Core充分或断言P普遍有害。

### 2026-11-04

- **Lost in the Middle: How Language Models Use Long Contexts**
  - 简称：[Lost in the Middle](https://38-76-161-31.sslip.io/daily-learning/?paper=261104-NelsonFLiu-LostInTheMiddle)
  - Tags：`2024` `TACL` `Long Context` `RAG` `Position Bias` `Controlled Evaluation`
  - 作者：Nelson F. Liu; Kevin Lin; John Hewitt; Ashwin Paranjape; Michele Bevilacqua; Fabio Petroni; Percy Liang（Stanford University、Samaya AI；原文未明确指定通讯作者）
  - Venue / 年份：Transactions of the Association for Computational Linguistics 12:157–173, 2024
  - DOI / 原文：[正式全文](https://aclanthology.org/2024.tacl-1.9.pdf)；[书目信息](https://aclanthology.org/2024.tacl-1.9/)；[代码与数据](https://github.com/nelson-liu/lost-in-the-middle)
  - 主题：多文档问答与随机键值检索中的证据位置效应、上下文长度、干扰类型和查询感知提示；完整覆盖附录 A–E。
  - 一句话价值：以正确证据始终在场的受控实验区分“能容纳”与“会利用”上下文；为位置匹配的 P/I 对照提供设计参照，但不证明仓库任务中的 P 必然比 I 更有害。

### 2026-11-01

- **The Agent in the Middle: A Security and Privacy Analysis of Android AppFunctions**
  - 简称：[AppFunctions Security](https://38-76-161-31.sslip.io/daily-learning/?paper=261101-TautvydasJackevicius-AppFunctionsSecurity)
  - Tags：`2027` `PETS` `Android` `AppFunctions` `Agent Security` `Permissions` `Cross-App Collusion` `Prompt Injection`
  - 作者：Tautvydas Jackevičius; Aniketh Girish; Vinuri Bandara; Guillermo Suarez-Tangil; Juan Tapiador; Narseo Vallina-Rodriguez（IMDEA Networks、Universidad Carlos III de Madrid；原文未标注通讯作者）
  - Venue / 年份：Proceedings on Privacy Enhancing Technologies 2027(1)
  - DOI / 原文：[机构论文](https://dspace.networks.imdea.org/handle/20.500.12761/2072)；[实验工件](https://github.com/appfunc/app-functions-security-analysis)
  - 主题：Android AppFunctions 的信任边界、权限再委托、七类攻击、商业设备验证及 APK 生态测量（计划外精读）
  - 一句话价值：作者验证七种代表性攻击（其中三种在受约束商业部署中复现），扫描 248,557 个 APK，并明确将多恶意 Provider 共谋留作未研究问题；有助于区分现有权限传递攻击与尚待验证的新组合攻击。

## 待精读论文

- 暂无。
