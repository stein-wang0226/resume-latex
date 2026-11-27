# Agent 数据与 Agentic RL／模型训练的简历定位分析

分析日期：2026-11-14。依据为中文简历正文和实际生成的两页 PDF。下文的篇幅、排序与岗位适配判断属于编辑建议；实验数字与个人贡献来自用户提供的简历，未对实验记录或论文作外部独立验证。经用户确认，已按本文结构新增训练版，默认版继续保留。

## 当前版本的阅读重点

当前版本更突出 Agent 数据、环境与评测闭环。首页研究方向列出 Agent 后训练和 Agentic Data，近期字节跳动经历详细展示 Mock 环境、Oracle 验证、训练数据质检和真实环境复建。第二页从 AutoResearch 任务合成开始，再介绍 Holon，最后才展示 ProtAgent 的策略训练。因此，首次阅读更容易形成“Agent 数据算法与训练环境建设”的印象。[首页结构](../resume.tex)、[个人定位](../content/profile.tex)、[实习正文](../content/experience.tex)

这个判断不表示缺少训练经历。ProtAgent 已写明真实工具交互的 On-Policy RL、步骤级 REINFORCE、reward-to-go 与响应 token 的策略梯度更新；Holon 已写明预训练、CPT、SFT、优化器和数据配比实验。问题主要在展示顺序与篇幅分配：直接训练证据位于后半部分。[项目正文](../content/projects.tex)

## 两种定位的区别

| 维度 | 当前数据导向版本 | 推荐的 RL／训练导向版本 |
| --- | --- | --- |
| 核心问题 | 训练任务与环境是否有效、可复现、可交付 | 模型如何通过真实交互与训练获得能力提升 |
| 首要证据 | 字节环境验证、9,641 个 Trace 事件复核、AutoResearch 任务生产 | ProtAgent 的策略更新与 OOD 结果、Holon 的训练实验 |
| 项目展开顺序 | AutoResearch → Holon → ProtAgent | ProtAgent → Holon → AutoResearch |
| 字节经历的角色 | 主要能力与近期工作 | 展示 RL 环境、反馈信号验证与失败归因能力 |
| 候选岗位方向 | Agent 数据算法、任务合成、环境与评测建设 | Agentic RL、LLM 后训练、模型训练研究 |

表中的岗位适配是基于当前文本的编辑判断，不是招聘市场调查。两种版本应共享事实与指标，分别改变摘要、排序和展开程度。

## 可以支撑训练定位的证据

| 工作 | 已有证据 | 推荐突出内容 | 表述边界 |
| --- | --- | --- | --- |
| ProtAgent | Qwen3-8B、真实工具交互、Tool-Trajectory SFT + On-Policy RL、Batched Step-Level REINFORCE | 交互轨迹 → 工具与答案奖励 → reward-to-go → 对应响应 token 的策略梯度 → OOD 评测 | 当前方法是 REINFORCE；不能因为技能栏列了 GRPO／PPO 就改写成已在该项目实现 |
| Holon | 参与预训练、CPT、科学 SFT；数据／Token 配比、Muon、Scaling Law 与 0.6B–8B 实验 | 训练阶段、实验变量、模型规模与能力保持／指令对齐结果 | 保留“参与”等贡献边界，不改成独立负责全部预训练或超大规模训练平台 |
| 字节跳动 | Setup—GUI Rollout—Verify—Reset、独立 Oracle、环境复建、SFT／RL 准入、Trace 归因 | RL 环境可复现性、验收信号可靠性、多步执行失败分析 | 当前正文没有明确写亲自训练 GUI 策略模型或实现在线 RL 算法 |
| AutoResearch | Solver／Verifier 隔离、Rollout 校准、Reward Hacking 检查、Harbor 任务交付、SFT 验证 | 科学 Harbor 任务合成、质量校准与后训练验证，明确 2,000+ 任务包和 SFT 验证链路 | 原文未给 Terminal-Bench 分数增幅；交付后训练团队不自动等于独立负责整个训练过程 |

依据：[项目正文](../content/projects.tex)、[实习正文](../content/experience.tex)、[技能正文](../content/skills.tex)。以上项目事实与个人贡献均为用户提供的单一来源信息，尚未外部独立验证。

ProtAgent 的结果应采用同一评测口径：五类任务均衡的 OOD-1000 上，Base 为 14.1%，SFT 为 40.2%，最终为 61.0%；相对 SFT 提升为 **20.8 个百分点**，由当前数值直接相减得到。该数字能够支撑后训练结果表述，不能改成真实用户任务成功率，也不能单凭它认定提升全部由步骤级奖励带来；后者还需要同训练设置下的消融实验。[原始指标位置](../content/projects.tex)

Holon 保留参与 0.6B 模型六组 SFT 对照、位点坐标判别准确率 15.3% → 21.2%（+5.9 pp），以及混合数据相对纯专业数据的 IFEval +29.02 个百分点。按用户指定仓库核对后，原稿 P3 的任务明确为蛋白质位点坐标判别，采用八候选条件排名；这组历史数值按用户要求保留原稿口径，本轮未定位到对应仓库实验记录，未混用当前报告的其他分数。位点坐标判别与 IFEval 属于不同任务；0.6B–8B 是模型规模范围，不能改写为训练数据量或 GPU 规模。[当前项目正文](../content/projects/holon.tex)、[仓库核对与来源](CONTENT_NOTES.md#holon-p3-仓库核对与原稿结果保留)

## 推荐的两页结构

首页顶部的定位建议为：**Agentic RL · LLM 后训练 · 多模态模型训练**。让读者在首页看到一个完整、可核对的策略训练项目，同时交代学校与任职背景。

| 页面 | 建议顺序 | 展开程度 |
| --- | --- | --- |
| 第一页 | 个人信息与定位 → 精简教育 → 实习概览 → ProtAgent | 教育保留学历、GPA／排名和重要奖项，压缩课程罗列；实习维持倒序，字节保留环境／Oracle／失败归因贡献；ProtAgent 完整展开方法、更新流程和结果 |
| 第二页 | Holon → AutoResearch → 论文 → 技能 | Holon 展开训练实验与指标；AutoResearch 减少生产过程细节，保留任务／Verifier／SFT 验证；五篇论文保持真实投稿状态；技能先列有项目证据的训练能力 |

天翼实习可以在首页任职概览中压成一条，避免单独占用一个次级大板块。科研论文若篇幅较紧，可以采用更紧凑的标题与状态布局，但论文二、三、五均在审的用户确认必须保留。[论文状态](../content/publications.tex)、[其他实习](../content/experience-continued.tex)

项目内部统一使用“训练任务与基座 → 训练／交互方法 → 个人实现 → 实验对照与结果”的写法。ProtAgent 应明确是真实工具交互的 Agent 后训练，保留蛋白质任务背景作为应用场景；Holon 应突出模型训练阶段与实验设计，保留 Protein–Text 的具体模态。应用背景有助于说明训练难点，不宜完全删除。

## 模型训练证据还缺哪些

现有资料足以支持一个 Agentic RL／后训练导向版本。若目标更偏训练系统或 RL 基础设施岗位，还需补充个人实际负责的训练实现：设备规模与并行配置、rollout 和工具执行吞吐、batch 与 context 设置、训练稳定性问题、显存／速度改进、checkpoint 和恢复流程等。当前只在技能栏出现的框架名称，不能替代项目中的具体实现证据。

ProtAgent 若有“终局奖励 vs 步骤级奖励”的同设置消融、工具成功率／调用次数、多个随机种子方差或学习曲线，可以进一步证明算法贡献。当前资料没有这些完整数据，新版本应只使用已经提供的指标。

扩散模型两篇论文能补充模型方法研究，但当前只有论文标题和状态，尚未提供个人方法贡献与训练实验详情。可以优先展示相关论文，暂不从标题推断已实现某种训练算法。[论文正文](../content/publications.tex)

## 编辑架构建议

岗位定位与字体风格应分别配置。现有 `resume-songti.tex` 和 `resume-kaiti.tex` 只切换字体，共享同一中文正文；“训练版”应新增独立的内容入口，继续复用 `ai4s-resume.cls`、`config.tex`、个人信息、教育事实与论文状态，避免把字体版本误当成岗位版本。

已使用 [resume-rl.tex](../resume-rl.tex) 作为岗位入口，定位、精简教育、实习概览、AutoResearch 和技能位于 `content-rl/`。个人信息共享 `content/profile.tex`，学历、公司日期和重复指标共享 [content/shared.tex](../content/shared.tex)，完整项目正文拆分至 `content/projects/`；论文共用 `content/publications.tex`。训练版排列 ProtAgent、Holon、AutoResearch，默认版保持原顺序与内容。

训练版沿用校徽在最上方左侧的布局，并在教育与实习之间保留一条浅灰细线。精简后正文采用 10.2 pt、15.6 pt 行距；首页完整展示 ProtAgent，第二页以“模型训练与科学任务合成”为标题展示 Holon 和 AutoResearch，再列五篇论文与技能。新 PDF 为 [resume-rl.pdf](../outputs/pdf/resume-rl.pdf)，可查看 [两页预览](../outputs/resume-rl-preview.png)。构建命令为 `./build.sh resume-rl` 或 `make rl`。

AutoResearch 的训练版标题为“科学 Harbor 任务合成与后训练验证”，正文按“任务合成与校准 → 后训练验证”展开。2,000+ 任务包归入合成交付，Qwen3.8-27B SFT 与 Terminal-Bench 评测归入后训练验证，保留项目的实际工作重心。

## PDF 使用目录

六份 PDF 已统一收纳至 `outputs/pdf/`。构建脚本与编辑器自动编译均使用该目录，预览图片和项目 ZIP 位于 `outputs/`。

| 文件 | 用途 |
| --- | --- |
| [resume.pdf](../outputs/pdf/resume.pdf) | 当前默认中文简历 |
| [resume-rl.pdf](../outputs/pdf/resume-rl.pdf) | Agentic RL / 模型训练岗位版 |
| [resume-songti.pdf](../outputs/pdf/resume-songti.pdf) | 同一正文的宋体版本 |
| [resume-kaiti.pdf](../outputs/pdf/resume-kaiti.pdf) | 同一正文的楷体版本 |
| [resume-en.pdf](../outputs/pdf/resume-en.pdf) | 已有英文版本 |
| [template.pdf](../outputs/pdf/template.pdf) | 空白模板 |

## 来源与范围

- [resume.tex](../resume.tex)：实际板块顺序与分页。
- [content/profile.tex](../content/profile.tex)：当前首页定位。
- [content/experience.tex](../content/experience.tex)：字节与阿里实习贡献。
- [content/projects.tex](../content/projects.tex) 与 `content/projects/`：三个项目的方法、指标与贡献表述。
- [resume-rl.tex](../resume-rl.tex) 与 `content-rl/`：已实现的训练版结构与精简表述。
- [content/publications.tex](../content/publications.tex)：论文与用户确认的在审状态。
- [content/skills.tex](../content/skills.tex)：技能声明。
- [当前 PDF](../outputs/pdf/resume.pdf)：正文展示与阅读顺序。

这些来源属于同一份简历的不同表达，不构成实验事实的多源独立验证。建议的证据排序、两页架构与岗位适配为编辑分析。
