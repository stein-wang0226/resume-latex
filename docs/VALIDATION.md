# 交付检查

最近检查日期：2026-11-14，macOS arm64。以下包含前期排版检查、目录迁移验证、新增训练版检查与全版本文字校对。

当前正文依据最新《王煜祥简历.pdf》与上一份原稿的差异同步，并完成本轮字体层级与间距优化。

## 已完成

- 使用 Tectonic 0.17.0 实际编译 `resume.tex` 和 `template.tex`，不是用图片模拟 PDF。
- 成品为 A4 两页，空白模板为 A4 一页。
- 最终构建日志未出现 `Missing character`、`Overfull \hbox` 或 `Overfull \vbox`。
- PDF 正文可选择、搜索和提取。
- Noto Sans SC Regular / Medium 均通过字体解析检查，每个包含 30,890 个 Unicode 映射；Noto Serif SC SemiBold 包含 30,928 个映射。IBM Plex 字体也均通过解析检查。
- 成品中的七个实际使用字体均已嵌入：Noto Serif SC SemiBold、Noto Sans SC Regular / Medium、IBM Plex Sans Regular / Medium、IBM Plex Serif Regular，以及箭头所用的 CMSY10。
- 所有文本边界均在页面内部；两页已逐页查看预览，没有遮挡、截断、空白第三页或拉伸照片。
- 复旦大学条目的标题与日期位于同一基线。
- 排版优化后仍为两页。第一页正文结束于约 747 pt，第二页约 788 pt，页脚位于独立区域；字节跳动三条工作链路完整位于第一页，三个 AI4S 项目和天翼交通科技实习位于第二页。
- 宋体版、楷体版与当前默认版逐页对比，移除空白并统一字体提取中的等价间隔点（`·` / `・` / `∙`）后，完整文字一致，所有条目的页面归属保持不变。
- 姓名增至 28 pt，中文分节标题使用 Noto Serif SC SemiBold；英文强调由 SemiBold 改为 Medium，正文行距从 14.4 pt 微调至 14.5 pt，论文行距和条目间距适度增加。
- 核对了 64 个关键文字标记，覆盖原稿量化结果、Oracle 校验、环境复建、9,641 个 Trace 事件、reward-to-go 和响应 token 策略梯度，以及本轮新增的科学 Harbor 项目标题、Qwen 后训练副标题和“2,000+ 个 Harbor 任务包”。
- 论文第二、第三、第五项按用户确认标为“ACL 2027 · 在审 · 一作”“ARR 在审 · 一作”和“ICLR 2027 · 在审”，三份字体版本同步采用该状态。
- 页脚仅保留页码且不显示横线，续页页眉仅保留姓名；分节标题只保留编号与中文标题，不再显示右侧英文标签和重复短横线。与简化前 PDF 逐页核对，删除这些指定重复元素后，完整正文一致；页脚文本分别为 `1 / 2` 和 `2 / 2`。
- 首页左上角加入复旦校徽，图片文件为 `assets/fudan-logo.png`；空白模板默认不显示 logo。
- 检查了 12 项旧内容排除，确认成品不再包含原稿已删除的 20/24 个软件统计、42.7% / 61.4% 对照、旧版多模态技能清单，以及本轮移除的 `Harbor v2` 和项目副标题中的 `TB-sci`。
- 构建脚本、两个编辑器 JSON 配置通过语法检查。
- ZIP 完整性通过检查；将完整项目解压到另一目录后，在本机以 `--only-cached` 实际离线编译成功，仍为两页且无缺字或溢出。此检查使用本机已经缓存的宏包，不代表新电脑首次使用无需联网。

## 宋体与楷体对照

- `outputs/pdf/resume-songti.pdf` 使用 Noto Serif SC Regular / Medium；`outputs/pdf/resume-kaiti.pdf` 使用 LXGW WenKai Regular / Medium（霞鹜文楷）。中文姓名、标题与正文均已逐段确认使用对应字体，没有混入默认的黑体正文。
- 两版正文均为 9.8 pt、行距 14.5 pt；相同内容、照片、配色、页边距和板块顺序。真实字重均为 Regular 400 / Medium 500。
- 四个新增字体文件的 Git blob 与上游原文件一致，字形覆盖检查通过；字体来源及许可证记录在 `THIRD_PARTY_NOTICES.md`。
- 两版均为 A4 两页，各有六个实际使用字体且全部嵌入。编译日志无缺字或溢出，预览无截断；宋体两页正文下边界约为 747.3 / 787.7 pt，楷体为 747.0 / 787.6 pt。
- 并排对照图保持每页原始长宽比，未拉伸页面或照片。所有 PDF 均位于 `outputs/pdf/`。

## 检查范围

验证的是编译、内容迁移及版式，不是外部论文录用、实验真实性或模型版本的独立认证。原稿信息和投稿状态待核对事项见 [CONTENT_NOTES.md](CONTENT_NOTES.md)。

实际运行环境为 Tectonic；没有登录 Overleaf 或安装完整 MacTeX 验证。项目使用标准 XeLaTeX 宏包与随项目携带的中文字体，并提供 XeLaTeX 编译入口。

## PDF 目录迁移

- 五份 PDF 统一移至 `outputs/pdf/`，迁移时逐份校验 SHA-256，文件内容未因移动改变；`outputs/` 根目录不再保留 PDF。
- `build.py` 与 `.vscode/settings.json` 已统一使用 `outputs/pdf/`，README 和文档中的本地 PDF 链接同步更新。
- 用修改后的构建脚本重新编译默认版，仍为两页，日志无缺字或文字溢出；其逐页文本与迁移前一致。其他四份 PDF 保持原文件。
- 默认版、宋体版、楷体版均为两页，英文版保持三页，空白模板一页。检查实际使用字体嵌入和本地 Markdown 链接。
- 项目 ZIP 同步采用 `outputs/pdf/`，包含当前构建配置、定位分析与五份 PDF。

## 预览

- [我的简历 PDF](../outputs/pdf/resume.pdf)
- [两页并排预览](../outputs/resume-preview.png)
- [本轮排版优化前后对照](../outputs/typography-comparison.png)
- [页脚与分节标签简化前后对照](../outputs/layout-simplification-comparison.png)
- [宋体版 PDF](../outputs/pdf/resume-songti.pdf)
- [楷体版 PDF](../outputs/pdf/resume-kaiti.pdf)
- [宋体与楷体对照](../outputs/songti-kaiti-comparison.png)
- [第一页](../outputs/resume-page-1.png)
- [第二页](../outputs/resume-page-2.png)
- [空白模板 PDF](../outputs/pdf/template.pdf)
- [原始模板对照](../outputs/upstream-comparison.png)

## Agentic RL / 模型训练版

- 实际编译 [resume-rl.tex](../resume-rl.tex)，生成 `outputs/pdf/resume-rl.pdf`，为 A4 两页。第一页完整展示 ProtAgent；第二页按 Holon、AutoResearch、论文、技能排列。
- 正文 10.2 pt、行距 15.6 pt，分节间距 13 pt。AutoResearch 措辞调整后，两页正文下边界分别约为 687.8 / 750.4 pt，与独立页脚保持间隔。
- 最终构建日志未出现缺字、`Overfull \hbox` 或 `Overfull \vbox`；所有文字边界位于页面内部，七个实际使用字体均已嵌入。最终两页预览逐页检查通过，图片保持原始比例。
- 核对 38 项页面归属与训练证据，包括真实工具交互、On-Policy RL、Batched Step-Level REINFORCE、reward-to-go、响应 token 策略梯度、五类任务均衡的 OOD-1000，以及 Holon 的多阶段训练、Muon、Token 配比和模型规模。
- ProtAgent 的 `61.0 − 40.2 = 20.8` 与 Holon 的 `21.2 − 15.3 = 5.9` 使用十进制计算核对；保留两组结果各自的任务和对照口径。Holon 历史数值来自用户原稿，仓库核对范围见 [CONTENT_NOTES.md](CONTENT_NOTES.md#holon-p3-仓库核对与原稿结果保留)。
- 五篇论文标题、顺序与状态来自同一共享文件，第二、三、五篇均明确标为在审；Holon 仍使用“参与”，字节经历保持环境、反馈验证与失败归因的贡献边界。
- 拆分共享内容后重新编译默认版、宋体版、楷体版，与拆分前逐页核对完整文字一致，均为两页；英文版三页与空白模板一页的文字和页数也保持一致。
- 在另一目录中使用复制的项目源文件和本机缓存宏包，以 Tectonic `--only-cached` 实际编译训练版，两页文字与本目录产物一致，日志无缺字或溢出。该检查不代表新电脑无需首次缓存宏包。
- 构建脚本接受 `resume-rl`，Makefile 提供 `make rl`，编辑器新增训练版构建任务；配置语法与 Markdown 本地链接检查通过。
- 所有六份 PDF 位于 `outputs/pdf/`，根输出目录无 PDF。预览位于 `outputs/`，完整可编辑项目包同步收录训练版入口、共享与专用正文、字体、PDF 和文档。

[训练版 PDF](../outputs/pdf/resume-rl.pdf) · [两页预览](../outputs/resume-rl-preview.png) · [第一页](../outputs/resume-rl-page-1.png) · [第二页](../outputs/resume-rl-page-2.png)

## 全版本文字校对

- 默认版、宋体版、楷体版、训练版、英文版与空白模板均实际重新编译；本次六份构建日志均无缺字或文字溢出。
- 中文四份简历均为两页，英文版保持三页，空白模板一页；所有页码、字体嵌入及文字边界检查通过，十二页的当前预览已查看。
- 三个字体版本逐页完整文字一致。各版百分比数值和日期与校对前一致，Holon 的 15.3% / 21.2% 及 +5.9 pp 按用户要求保留。另逐项确认 GPA、9,641 个 Trace 事件、2,000+ Harbor 任务包、模型名称与规模、5.9 / 20.8 / 29.02 个百分点等口径。
- 五篇论文的标题、排序和状态逐版本核对源码，第二、三、五篇仍在审，没有在校对中改成已录用。
- 已从全部简历正文及 PDF 中排除未经确认的 `Mixture-of-Tracks`、含义不直观的 `DLLM` 以及本轮修正的工具名称写法；英文竞赛名、机构转写、Oracle 校验、SFT/RL 准入、IFEval 对照和策略梯度语义均在最终 PDF 中确认。
- 上传 ProtAgent 论文的训练方法、奖励归因与主要 OOD 数字核对通过；表 2、3 的五类分项均值及 5.9 / 20.8 / 19.4 个百分点差值使用十进制计算检查，其中 5.9 属于 Holon 原稿结果。
- 当前默认版、训练版、英文版、空白模板的预览及宋体 / 楷体对照图均已重新生成；历史“修改前后对照”保留为历史材料。完整项目包更新为校对后的源码、文档、六份 PDF 和当前预览。

详细问题、修正依据与尚未独立认证的事实见 [CONTENT_NOTES.md](CONTENT_NOTES.md#全版本术语与逻辑校对2026-11-14)。本次未发现其他可确定的拼写、名称、算术或版本间状态矛盾；该结论针对已提供材料与检查范围，不构成未公开实验或个人资历的外部认证。

训练版 AutoResearch 调整为“科学 Harbor 任务合成与后训练验证”后已重新编译，仍为两页，日志无缺字或溢出。核对九个项目标记及 2,000+ 任务包、Qwen3.8-27B SFT 等既有事实；第一页与第二页其他板块的完整文字均与修改前一致。第二页预览检查通过，训练版预览及完整项目包同步更新。

## Holon 任务名称与训练版标题

- 按用户提供的 Holon 仓库评测定义，将中文任务名称统一为“蛋白质位点坐标判别准确率”，英文对应 protein site-coordinate discrimination accuracy，成品简历中不再出现未解释的 P3。
- 按用户后续要求保留原简历的 15.3% → 21.2%（+5.9 pp），以及六组 SFT 对照与 IFEval +29.02 个百分点。仓库提供任务定义，本轮没有定位到这组历史数值的对应实验记录；来源范围记录于 [CONTENT_NOTES.md](CONTENT_NOTES.md#holon-p3-仓库核对与原稿结果保留)。
- 训练版第二页标题改为“模型训练与科学任务合成”，对应 Holon 与 AutoResearch；第一页面向 ProtAgent 的标题保持“Agentic RL 与后训练”。
- 五份个人简历均重新编译通过，日志无缺字或文字溢出；四份中文为两页，英文三页，空白模板保持一页。所有百分比和日期与原稿校对前一致；三个中文字体版本逐页完整文字一致。
- 实际 PDF 的任务名称、15.3% / 21.2%、+5.9 pp 与新版板块标题核对通过；字体全部嵌入，文字边界位于页面内。默认版、训练版和英文版的第二页预览已检查，当前预览与项目包同步更新。
