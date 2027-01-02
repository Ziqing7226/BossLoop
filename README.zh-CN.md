<div align="center">

# BossLoop

**一支在长周期任务上持续自主迭代的 AI 团队——每轮独立验证，中断后从断点续跑，并向你如实汇报。**

*无论你的员工有多强，你都需要一个好的组织——模型进化给你更强的员工，好的组织让长程任务行稳致远。*

[![Version](https://img.shields.io/badge/version-v1.1.1-blue)](CITATION.cff)
[![License](https://img.shields.io/badge/license-CC%20BY%204.0%20%2F%20Apache--2.0-green)](LICENSE)
![已在 ZCode 验证](https://img.shields.io/badge/%E5%B7%B2%E5%9C%A8%20ZCode%20%E9%AA%8C%E8%AF%81-orange)
[![English](https://img.shields.io/badge/docs-English-blue)](README.md)

![BossLoop —— 在长周期任务上持续自主迭代的 AI 团队](assets/hero-banner.jpg)

</div>

bossloop 是两个开源 Agent 工作流，为一个会话装不下的长任务而做。工作分有界的轮次推进，每轮结束前都有一道对照你原话的独立检查，通过才算完成——这道检查让长跑保持诚实。进展写入账本，运行中断后从下一轮续跑，不必从头再来。你像团队 leader 带团队一样用它：用自己的话提出要求，运行中往一个邮件文件里写指令，到每个停点决定是否继续。每个成员接什么模型由你配置；设计哲学见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 工作流

| 工作流 | 它做什么 | 协议 |
|---|---|---|
| **观点验证与科研迭代** | 每轮在你选定的模式下运行——分析、实验、撰写——模式切换处盲审。几轮快速判断一个想法、多轮辨析一个方向、端到端跑完一个小项目、写一篇综述，或在项目中期接管实验推进、接手写稿环节。 | [科研迭代循环](research-iteration-loop/SPEC.md) |
| **工程开发** | 给它一条开发要求，还你一份已测试、零警告、已推送的实现——每一轮都诚实地推进。 | [鲁棒工程循环](robust-engineering-loop/SPEC.md) |

### 科研迭代循环的三种模式

每一轮都在一种模式下运行，三种模式共用同一套轮内流程（发卡→执行→独立验证→门禁→记账）：

- **分析**：调研员检索文献、认清事实（以搜索日志为证）；研究员结合调研事实形成观点、回应你的任务——批判首先落在自己形成的观点上，对论文结论保持默认怀疑——点出值得你亲自读的论文。
- **实验**：研究员做实验，数字只出自完整对比；测试工程师独立验证。
- **撰写**：修订稿件；上一轮审稿意见需要新实验才能回答的，由总工对照你的原话裁决是否做实验答复。

用 `modes` 参数指定逐轮序列；单模式按你要的轮数重复，`rounds` 不传时等于序列长度。序列即用途：`analysis,experiment,experiment` 几轮快速判断一个想法行不行；多轮 `analysis` 辨析一个研究方向；`analysis,experiment,writing` 拉长轮数端到端完成一个小项目；`analysis` 配 `writing` 多轮写一篇综述；纯 `experiment` 多轮在项目中期接管实验推进；纯 `writing` 多轮接手写稿环节。模式切换处盲审开庭。

**验证不是终点。**当评估报告说「继续」，带着你的决策重跑即可——循环继续推进你的研究。

![BossLoop：老板把想法或要求交给循环，汇报回到老板手中](assets/two-loops.jpg)

## 为什么是 bossloop

把一条命令交给 AI，你换来一份没测过的产出和一夜的督促；把要求交给 bossloop，你收获一份已测试、有文档、已推送的交付。

- **低成本。** 模型按角色自由配置——随附默认让更便宜的模型承担动手的活，廉价档也可以是本地部署的开源模型（例如在自己的 GPU 上跑 Qwen3.8）；廉价档提出的危险操作由强档裁决，未经批准的写法过不了门禁。省 token，办大事。
- **高质量。** 循环自我对抗：每轮都有冷启动检查者按六条判断轴对照老板原话与客观规律评判作品（绝不见作者自述）、逐条行为声称在代码与运行时双验、渲染产物以眼判、门禁全部机械化并埋必须失败的金丝雀、任务卡必须逐字携带老板原话（机械对拍拒绝转述引用）、问题必须附复现证据、返修迭代到全绿或如实披露的停点。
- **少人工。** 全流程工作流化：有界轮次、账本断点、初级→高级自动升级（工程循环）；你只在老板该出场的地方出场——给要求、裁决打断、读汇报。

![没有 bossloop：彻夜盯屏；有 bossloop：读报告](assets/before-after.jpg)

省 token，自迭代，好产出。

## 快速开始

- **选循环**：拿不定哪个循环合适？把任务交给 AI Agent，让它对照协议判断——最终决定由你做。
- **部署**：让 AI 编码 Agent 来做；建议在提示词里说明任务的**核心目标**与**建议手段**。
- **模型**：每个成员接什么模型由你配置；默认分档只是建议——由你自行判断。
- **看汇报**：交付汇报以邮件形式出现在**要开发的仓库**的 `LoopMail/ToBoss.md`，新邮件在顶部。
- **运行中指挥**：运行中的指令写进**同一仓库**的 `LoopMail/FromBoss.md`（可让 Agent 代写；不打断运行），下一轮总工程师读取执行，应用记入账本；也可打断运行直接下指令。
- **找交付物**：交付物本体在 `docs/`（如 REPORT.ipynb、论文稿件）；全部脚手架在 `Agents/` 下，你不需要打开它。
- **提交推送**：每轮本地提交，只推送到你指定的 remote（默认为 [GitCoffer](https://github.com/Ziqing7226/GitCoffer) 本地加密备份）。

### 给 Agent

先读对应工作流的 `SPEC.md`——它是核心协议，按引擎可移植设计（已在 ZCode 验证）。使用 ZCode 时，把工作流装入用户的 workflow 目录：

```bash
cp research-iteration-loop/implementations/zcode/research-iteration-loop.dwf.ts ~/.zcode/workflows/
cp robust-engineering-loop/implementations/zcode/robust-engineering-loop.dwf.ts ~/.zcode/workflows/
```

不使用 ZCode 时，依据这份协议为所用客户端编写对应的工作流。在要开发的仓库内运行工作流。部署完成后，**把「给 Agent」标题之前的使用要点原话转述给用户，不得省略或概括。**

**要改这个仓库？** 这些循环背后的开发原则与设计哲学——以及修改它们的规程——见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 致谢

科研迭代循环提炼自以下科研智能体系统——感谢它们的作者：

- [SakanaAI/ai-scientist](https://github.com/sakanaai/ai-scientist) 与 [AI-Scientist-v2](https://github.com/sakanaai/ai-scientist-v2)——评审 rubric 与 ensemble；沙箱逃逸警示塑造了我们的安全姿态
- [allenai/codescientist](https://github.com/allenai/codescientist)——分级执行（pilot → full）与结论计数
- [llnl/open-ai-co-scientist](https://github.com/llnl/open-ai-co-scientist)——假设排名与相似度分析
- [Ahren09/AgentReview](https://github.com/Ahren09/AgentReview)——量化的审稿偏差，促成盲审纪律
- [gulucaptain/Best-Paper-Writing-Skill](https://github.com/gulucaptain/Best-Paper-Writing-Skill)——约束撰稿人角色的获奖论文写作规则
- [ScientistTwo](https://scientist-two.github.io/)（[arXiv:2609.19644](https://arxiv.org/abs/2609.19644)）——科研迭代循环的证据归因纪律（区分性证据、协议面指纹、失败三分类、以证据闭环的审稿回应）借鉴自 ScientistTwo 论文
- [leanprover/skills](https://github.com/leanprover/skills) 与 [cameronfreer/lean4-skills](https://github.com/cameronfreer/lean4-skills)——机器验证的数学证明：math-proof skill 背后的一步一验证明纪律与公理教义（零 sorry 且仅标准公理才算证明）
- [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills)——research-integrity skill 背后的七类科研失效模式扫描：科研失效看起来像合格的工作，所以逐类显式排除
- [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills)——experiment-discipline skill 设计半背后的动手前设计纪律：对象区分、对手指名、重复层级对齐随机化层级、诚实功效的对比
- [HKUSTDial/Supervisor-Skills](https://github.com/HKUSTDial/Supervisor-Skills)——idea-evaluation skill 背后的承诺前评估纪律：致命缺陷审计先于任何打分、五维价值检验，以及「核心机制被数据打败＝被否证的前提，绝不是再多跑几次就能成立」的规则
- [Spark-To-Paper-Skills/paperjury](https://github.com/Spark-To-Paper-Skills/paperjury)——review-adjudication skill 背后的意见裁定纪律：每条评审意见的三档裁定（成立可修带修复标准／须作者或老板定夺／不成立经独立对质记录在案）与防漂移修订（冻结主张锚句的四态含义审计）
- [fcakyon/labrat](https://github.com/fcakyon/labrat)——experiment-discipline skill 运行半背后的执行期运行纪律：长运行的发射前检查单（配置逐行对照参考运行、路径用真实列表核验、代码已提交且记录哈希）、同进度点对比（代理与下游指标分两行分开报，不报进度点的差距不构成发现）与探针-假设-冒烟-对照-断言的诊断顺序
- [lingzhi227/agent-research-skills](https://github.com/lingzhi227/agent-research-skills)——survey-operations skill 背后的调研作业过程纪律：阶段门（调研只在产物落盘且过预先写明的门槛后推进）、摘要级总结绝不喂综合的红线、来源分级向下引用并标注预印本状态、多轮新颖性检索循环与视角铺展检索
- [ShZhao27208/Aut_Sci_Write](https://github.com/ShZhao27208/Aut_Sci_Write)——paper-extraction skill 背后的深读捕获纪律：证据与判断以两份永不合并的产物落盘、先分类论文类型再选框架（综述族文献绝不被硬塞进研究框架）、第一人称归因标记与只出自本轮实跑检索的外引、诚实覆盖徽章＋出处块、有序全文回退——并取 [Future-House/paper-qa](https://github.com/Future-House/paper-qa) 的引用落证（引用键对照证据映射剥离、引用格式反例随问句携带）
- [xf686/Meet-Reviewer-2](https://github.com/xf686/Meet-Reviewer-2)——review-redteam skill 背后的判决前评审形态：批评钉死稿件位置、缺失/未定位双态、绝不裸批评，不正当批评黑名单的公正性防火墙（命中即删或降级为温和建议），三色分级绝不把实质粉饰成打磨，对抗面板保留分歧、预测结局标注「模拟，非判决」，修补清单按影响×成本排序＋可行性三档诚实标注

ScientistTwo 论文的 Limitations 一节自述该系统 "does not yet consistently achieve the caliber of spotlight or oral presentations that introduce paradigm-shifting conceptual breakthroughs"（尚未能稳定达到引入范式级概念突破的 spotlight 或 oral 水准）——对自主科研循环，包括 bossloop，都宜保持适度预期。

## 许可与引用

文档：CC BY 4.0（根 `LICENSE`），须署名；代码：Apache-2.0（`*/implementations/zcode/LICENSE-Apache-2.0`）。见 [CITATION.cff](CITATION.cff)。

例外：`skills/idea-evaluation.md` 提炼自 [HKUSTDial/Supervisor-Skills](https://github.com/HKUSTDial/Supervisor-Skills)，按 CC BY-NC-SA 4.0（非商业使用、相同方式共享）分发，不受上述许可覆盖。
