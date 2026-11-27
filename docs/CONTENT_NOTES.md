# 原稿整理与待核对事项

当前内容以你最新上传的《王煜祥简历.pdf》为准，共两页。本轮对比上一份《王煜祥简历（AI4S) (1).pdf》后按差异同步；正文沿用既有模板的字体和视觉层级。后续根据你指定的 Holon 仓库核对评测定义并修正任务名称，量化结果按你后续要求保留原稿口径，未新增个人经历、论文或实验数值。

页眉研究方向采用 `content/profile.tex` 当前的本地编辑。默认版、宋体版与楷体版均读取这份个人信息和相同的分板块正文。

## 本次原稿差异

- AutoResearch 项目说明改为科学 Harbor 任务合成，面向 Qwen 后训练；新版同步到项目标题和副标题，删去旧副标题中的 `TB-sci /`。
- 规模化生产从“2,000+ 个 Harbor v2 任务包”改为“2,000+ 个 Harbor 任务包”，仅移除版本限定，数量保持不变。
- 新原稿修正教育栏的“数课程：学建模国二”笔误；现有 LaTeX 已整理为“数学建模国赛二等奖”，无需再次改写。
- Holon 指令微调段落保留原稿 15.3% → 21.2%（+5.9 pp）及 IFEval +29.02 个百分点；按指定仓库将 P3 的任务名称明确为“蛋白质位点坐标判别”。任务定义、原稿结果与仓库核对范围见文末。
- 其他经历、论文、技能和量化结果与上一份原稿一致，沿用上一轮的内容整理与分页。

## 上一轮已同步内容

- 字节跳动经历改为三条工作链路：专业软件训练环境构建与验证、GUI 训练数据质检与 Badcase 归因、真实回流环境复建与 RL 任务转化。
- 新增 Setup—GUI Rollout—Verify—Reset、Trace 回放与产物审计、独立 Oracle 的正负例校验、SFT/RL 差异化准入、冻结初始条件与干净 VM 重放、资产和动作双重校验等具体表述。
- 新增“复核 9,641 个 Trace 事件”，明确其单位为事件，不改写为任务数、样本数或用户数。
- ProtAgent 按新稿改为三点，保留真实工具交互、重复调用惩罚、工具执行校验、reward-to-go 与对应响应 token 的策略梯度更新。
- 删除新稿中已取消的 20 个高优软件、24 个通用 App，以及三随机种子 42.7% → 61.4% 的对照结果。
- 技能按新稿保留训练与推理、后训练与 Agent、工程与平台、编程与基础四类；删除旧版独立的多模态架构技能清单。

## 改写原则

- 三段实习按时间倒序组织，天翼交通科技放在第二页的“其他实习经历”。
- 第一页完整展示字节跳动三条工作链路，阿里巴巴先作概览，再在第二页集中展开三个项目，避免项目中途跨页。
- 保留“负责”“设计”“参与”等原始贡献边界，没有把“参与”改成“主导”。
- 修复“数课程：学建模国二”这一明显排版 / 文本错误，按原图语义整理为“数学建模国赛二等奖”。
- 技术术语保留必要英文，其余说明改为一致的中文表述；合并重复背景。原稿指标与仓库核对范围分别记录，不将任务定义核对当作实验结果验证。
- 原稿的“正式党员”规范为“中共正式党员”；在读硕士由当前教育时间范围及原稿语境整理。

## 保留的量化口径

| 信息 | 原稿口径 | 新版位置 |
| --- | --- | --- |
| 本科成绩 | GPA 4.59/5，CS 专业前 1% | `content/shared.tex` |
| GUI 数据复核 | 9,641 个 Trace 事件 | `content/experience.tex` |
| 科学任务 | 2,000+ Harbor 任务包 | AutoResearch 项目 |
| 模型扩展 | 0.6B 至 8B | Holon |
| 蛋白质位点坐标判别准确率 | 15.3% → 21.2%，+5.9 pp，0.6B 六组 SFT 对照 | Holon |
| IFEval | 混合数据相对纯专业数据 +29.02 个百分点 | Holon |
| OOD-1000 | Base 14.1%、SFT 40.2%、最终 61.0% | ProtAgent |
| 外部对照 | DeepSeek-V3.2-Thinking 671B 41.6%；GPT-5.5 60.8% | ProtAgent |

ProtAgent 仅保留最新原稿中的 OOD-1000 口径。没有把百分点提升转换为相对百分比提升。

## 已确认的论文状态

你已明确确认第二、第三、第五篇论文均在审，正文采用以下标注：

- **Blockwise Locality**：`ACL 2027 · 在审 · 一作`。
- **ProtAgent**：`ARR 在审 · 一作`；项目说明也保持 `ARR 在审`，不再作为状态冲突列入待核对事项。
- **CUA-Recovery**：`ICLR 2027 · 在审`，不再列入状态待核对事项。

后续若录用，请更新 `content/publications.tex` 与 `content-en/publications.tex`；ProtAgent 同时更新 `content/projects/protagent.tex` 与 `content-en/projects.tex`。默认版、宋体版、楷体版与训练版共用同一份中文论文正文。

## 需要你最终核对的事项

1. **NeurIPS / DASFAA 录用**：按原稿的 Accept 写“已录用”，本次没有外部检索论文录用、作者顺位或时间。DASFAA 原稿没有年份，未补年份。
2. **模型名称与实验指标**：Qwen3.8-27B、GPT-5.5 已在本次校对中核对官方页面；DeepSeek-V3.2 的 Thinking 模式核对官方更新记录，`DeepSeek-V3.2-Thinking 671B` 是上传论文采用的评测标签。名称成立不等于独立复现实验结果，实际调用版本仍以实验记录为准。
3. **Benchmark 提升**：原稿没有给 Terminal-Bench 的具体提升幅度，新版保留定性表述，没有增加数值。可补充基线、最终分数与数据贡献范围。
4. **教育时间**：复旦大学结束时间 2028.06 来自原稿；目前写“在读”，若确认为预计毕业时间，可进一步加“预计”。
5. **ACM 与竞赛**：国家级大创、数学建模奖项及 ACM 身份按原稿保留，未补具体年份、比赛全称或名次。

以上是用于你编辑时的核对记录，不会出现在成品简历正文中。

## 全版本术语与逻辑校对（2026-11-14）

检查范围为默认版、宋体版、楷体版、Agentic RL 训练版、英文版与空白模板。检查 LaTeX 正文与实际 PDF，并将方法和数字对照最新原简历、上传的九页 ProtAgent 论文及用户已确认的投稿状态。以下区分实质修正与写法规范化，未把所有大小写差异都判为事实错误。

| 问题或规范项 | 本次处理 | 影响版本 |
| --- | --- | --- |
| Holon 的 `MoT` 被展开成 `Mixture-of-Tracks`，原稿没有这个全称 | 恢复原稿 `MoT`；公开多模态文献的常见展开为 Mixture-of-Transformers，但不凭简称替内部项目补全架构 | 所有个人简历 |
| 页眉使用 `DLLM`，且中英文写法不统一 | 中文明确写“扩散语言模型”，英文写 Diffusion Language Models；统一 Agentic Data 大小写和分隔空格 | 默认版、两个字体版、英文版 |
| `Matlab`、`WandB`、`SLURM` 写法不统一 | 规范为 MATLAB、W&B、Slurm；SLURM 是旧式写法，属于规范化 | 所有个人简历 |
| `LLM-as-Judge` 省略连接词 | 统一为 LLM-as-a-Judge | 默认版、两个字体版、英文版 |
| 数学建模国赛的英文名写作 China Undergraduate Mathematical Contest in Modeling | 改为官方 Contemporary Undergraduate Mathematical Contest in Modeling（CUMCM），奖项级别不变 | 英文版 |
| 将天翼交通科技译为 China Telecom Transportation Technology | 改为直接对应中文机构的 Tianyi Transportation Technology；不新增集团隶属关系或法定英文全称 | 英文版 |
| Holon 的 IFEval 增幅缺少对照组，六组“参与对照”译为独立执行 ablations | 明确相对 domain-only training 提升 29.02 个百分点，改为 contributed to six SFT comparison experiments | 英文版 |
| ProtAgent 写成 updated corresponding response tokens，未说明更新的是策略 | 改为将 reward-to-go 用于对应响应 token 上的 policy-gradient updates；补齐 RL 同时优化工具调用与回答的语义 | 英文版 |
| 字节英文段落遗漏 Oracle 正负例校验与 SFT/RL 差异化准入，回流转化语气强于中文 | 补齐验证与准入，改为 supporting the conversion，保持贡献边界 | 英文版 |
| 英文技能额外写了原稿没有明确列出的 mixed-precision training 等 | 删除额外具体断言，与中文已提供事实对齐 | 英文版 |
| 英文 matching GPT-5.5 容易被读成分数完全相同 | 改为 performing comparably to，保留 61.0% 和 60.8% | 英文版 |
| 英文固定引用“第 2 页” | 当前三个项目实际均位于第 2 页，并非当前逻辑错误；改为 below，避免后续自动分页造成失效 | 英文版 |

数字与基本逻辑方面：`61.0 − 40.2 = 20.8`、`21.2 − 15.3 = 5.9` 和 `61.0 − 41.6 = 19.4` 均为百分点；没有改成相对百分比。上传论文第 6 页表 2、3 中五类分项的均值，也分别对应 Base 14.1%、SFT 40.2%、最终 61.0%、DeepSeek 41.6% 与 GPT-5.5 60.8%。五类任务均衡的 OOD-1000、9,641 个 Trace **事件**、2,000+ **任务包**、0.6B–8B **模型规模**保持各自单位。IFEval +29.02 的原始对照为通用与专业混合数据相对纯专业数据，没有混同为位点坐标判别或 OOD 指标。Holon +5.9 pp 按用户要求保留原稿结果；算术检查与仓库中的实验记录验证属于不同范围。

教育和任职日期内部未发现确定矛盾：本科、硕士与实习的时间范围保留原稿；两段实习在 2026.09 的月份边界重叠不足以证明日期冲突。硕士仍明确“在读”。第二、三、五篇论文保持在审；NeurIPS 与 DASFAA 录用及作者顺位遵循原稿和用户确认，本次没有外部认证个人录用或获奖事实。

### 名称核对来源

- [Qwen 官方模型卡](https://huggingface.co/Qwen/Qwen3.8-27B)：Qwen3.8-27B。
- [OpenAI 官方模型文档](https://developers.openai.com/api/docs/models/gpt-5.5)：GPT-5.5。
- [DeepSeek 官方更新记录](https://api-docs.deepseek.com/updates)：2025-12-01 条目明确 DeepSeek-V3.2 的 Thinking / non-thinking 模式。参数规模与本次对照数字同时核对上传论文第 2、6 页，没有依据网页权重统计替换原实验标签。
- [CUMCM 官方英文主页](https://en.mcm.edu.cn/)：数学建模国赛英文名称。
- [MathWorks 官方页面](https://www.mathworks.com/products/matlab.html)、[W&B 官方文档](https://docs.wandb.ai/)、[Slurm 官方文档](https://slurm.schedmd.com/overview.html)：工具名称写法。
- [天翼交通官方主页](https://www.tyjt-ai.com/)：中文品牌与业务主体；Tianyi 采用中文名称直接转写，不声称核实法定英文全称。
- [Mixture-of-Transformers 原始论文](https://arxiv.org/abs/2411.04996)：公开文献中的 MoT 展开，不能单独证明内部 Holon 的具体架构。

内部 Holon / ProtText-Eval 项目名、个人成绩与未公开训练记录仍以用户材料为来源。Holon 的 P3 定义另已按你指定的私有仓库核对，见文末；当前正文也不再包含未经确认的 MoT 全称。

## AutoResearch 训练版措辞调整

按用户明确的项目重心，将训练版标题改为“AutoResearch｜科学 Harbor 任务合成与后训练验证”。正文用两点交代任务生成、质量校准、2,000+ 任务包交付，以及 Qwen3.8-27B SFT 验证、交付后训练团队与评测结果。任务规模归入合成部分，不再将项目主线概括为“反馈验证”；既有模型名称、任务数量和贡献边界保持不变。

## Holon P3 仓库核对与原稿结果保留

按你提供的 `stein-wang0226/Holon` 仓库核对，P3 是蛋白质**位点坐标判别**：给定蛋白质序列、正确的功能描述（P1）与局部特征描述（P2），在真实坐标和同一序列上构造的合法错误坐标之间进行条件排名。仓库技术报告采用八候选设置；模型按候选续写的条件 NLL 排名，Accuracy@1 表示正确候选是否排在第一位。它不是普通描述质量评分，也不是自由生成或选项指令遵循测试。

先前根据项目背景写成“蛋白质描述排名准确率”的表述不够准确，已统一替换为“蛋白质位点坐标判别准确率”；英文对应 protein site-coordinate discrimination accuracy。八候选条件排名的详细说明保留于本文，简历正文采用简洁任务名称。四个中文版本共享 `content/projects/holon.tex`，英文版同步更新；成品简历不再直接出现未解释的 P3 标签。

检查仓库评测说明、技术报告和相关训练记录时，未定位到原稿 **15.3% → 21.2%（+5.9 pp）** 的对应实验。按你后续明确要求，这组数值在所有个人简历版本中保留，来源仍为原简历；本轮未将它认定为仓库报告已经验证的结果。当前报告的结果与原稿数值不同，没有混用或替换原稿数值。未找到对应记录不等于证明该实验不存在。

0.6B、六组 SFT 对照和 IFEval +29.02 个百分点同样来自用户原稿，保持“参与”与“相对纯专业数据训练”的贡献和对照口径；本轮仓库核对没有独立验证这组历史实验。

核对版本：`2495aee6ffc2747361680a451158c5633fd639aa`。

- [仓库评测定义：P1/P2/P3 条件与坐标构造](https://github.com/stein-wang0226/Holon/blob/2495aee6ffc2747361680a451158c5633fd639aa/docs/benchmark/C30_P123_DESCRIPTION.md#L64-L72)。
- [仓库指标口径：Accuracy@1、MRR 与 NLL](https://github.com/stein-wang0226/Holon/blob/2495aee6ffc2747361680a451158c5633fd639aa/docs/benchmark/C30_P123_DESCRIPTION.md#L156-L159)。
- 仓库中的 `Holon_Technical_Report.pdf`，第 21–22、25 页：八候选评测设置、条件评分与 SFT 对照。私有仓库与完整报告仅用于本次核对，不收录进简历项目包。

## 训练版项目板块标题

第二页“模型训练与训练任务”改为“模型训练与科学任务合成”，对应 Holon 的模型训练与 AutoResearch 的科学 Harbor 任务合成及后训练验证，减少“训练”的重复并明确工作内容。第一页面向 ProtAgent 的“Agentic RL 与后训练”保持当前定位。
