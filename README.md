# 王煜祥 · AI4S LaTeX 简历

可直接编辑和编译的本地 LaTeX 项目，提供两种中文岗位定位，均为两页。默认版突出 Agent 数据、环境与评测闭环；训练版突出 Agentic RL、LLM 后训练与多模态模型训练，第一页完整展示 ProtAgent，第二页展开 Holon。两版共享个人信息、学历与任职事实、论文状态和完整项目核心内容。

排版采用墨蓝色与深灰色，姓名、分节标题和论文标题使用衬线字体，正文使用协调的中英无衬线字体。中英文重点统一采用 Medium 字重，首页左上角显示复旦校徽，分节保留中文标题与编号，移除重复分节横线，论文标题和状态分行，日期与技能内容对齐。页脚只显示页码且不再加横线，续页页眉只显示姓名。个人照片取自原 PDF，可随时关闭。正文、样式和构建脚本相互独立。

- 成品：[我的简历 PDF](outputs/pdf/resume.pdf)
- 训练版：[Agentic RL 与模型训练 PDF](outputs/pdf/resume-rl.pdf) / [两页预览](outputs/resume-rl-preview.png) / [可编辑入口](resume-rl.tex)
- 英文版：[English resume PDF](outputs/pdf/resume-en.pdf) / [English preview](outputs/resume-en-preview.png)
- 通用起点：[空白模板 PDF](outputs/pdf/template.pdf) / [空白模板源码](template.tex)
- [下载完整项目 ZIP（源码、字体、PDF）](https://github.com/stein-wang0226/resume-latex/archive/refs/heads/main.zip)
- [本地最新完整项目 ZIP（含训练版）](outputs/ai4s-resume-project.zip)
- [两页成品预览](outputs/resume-preview.png) / [两个原模板视觉对照](outputs/upstream-comparison.png)
- [本轮字体与排版优化前后对照](outputs/typography-comparison.png)
- [宋体版 PDF](outputs/pdf/resume-songti.pdf) / [楷体版 PDF](outputs/pdf/resume-kaiti.pdf) / [宋体与楷体并排对照](outputs/songti-kaiti-comparison.png)
- [页脚与分节标签简化前后对照](outputs/layout-simplification-comparison.png)
- [模板比较与设计依据](docs/TEMPLATE_COMPARISON.md)
- [原稿整理与待核对事项](docs/CONTENT_NOTES.md)
- [Agent 数据与 Agentic RL／模型训练的定位分析](docs/POSITIONING_ANALYSIS.md)
- [来源与授权说明](THIRD_PARTY_NOTICES.md)

## 本地编译

本机已准备好轻量编译器 Tectonic，位置为 `~/.local/bin/tectonic`。不需要安装数 GB 的完整 MacTeX。首次编译会联网缓存 LaTeX 宏包，缓存后的相同项目可离线编译。

在本项目目录运行：

```bash
./build.sh
./build.sh resume-rl
./build.sh template
# 或一次编译两份
make all
```

所有 PDF 统一输出在 `outputs/pdf/`，本机完整路径为 `/Users/bytedance/Desktop/resume-template/outputs/pdf/`。默认版为 `resume.pdf`，训练版为 `resume-rl.pdf`，宋体版为 `resume-songti.pdf`，楷体版为 `resume-kaiti.pdf`，英文版为 `resume-en.pdf`，空白模板为 `template.pdf`。预览图与项目 ZIP 保留在 `outputs/`。构建日志保留在系统临时目录，命令末尾会显示其路径；SyncTeX 定位文件随 PDF 放在 `outputs/pdf/`，不参与 Git 版本管理。脚本会检查缺字和文字溢出，失败时保留上一次成功的 PDF。`build.py` 只依赖 Python 3 标准库。

### Agentic RL / 模型训练版

入口为 `resume-rl.tex`，定位和精简正文位于 `content-rl/`。第一页按教育、实习概览、ProtAgent 排列，完整展示真实工具交互的 On-Policy RL、Batched Step-Level REINFORCE、reward-to-go 与响应 token 的策略梯度更新；五类任务均衡的 OOD-1000 上，成功率从 SFT 40.2% 到 61.0%，相差 20.8 个百分点。第二页展开 Holon 的预训练 / CPT / SFT、Muon、Token 配比和 0.6B–8B 实验，再展示 AutoResearch、五篇论文与训练技能。

训练版正文为 10.2 pt、行距 15.6 pt，分节间距 13 pt；其余字体、照片、校徽位置与页眉页脚沿用默认样式。学历、奖项和公司日期来自 `content/shared.tex`；ProtAgent 与 Holon 共用 `content/projects/` 的完整正文，论文共用 `content/publications.tex`。ByteDance 的 9,641 个 Trace 事件、AutoResearch 的 2,000+ 任务及 SFT 基座也由共享宏维护。

```bash
./build.sh resume-rl
# 或
make rl
```

两个岗位版本分别选择展示重点。训练版仍保留 Holon 的“参与”表述，字节经历表述为环境与反馈建设；项目中没有把 REINFORCE 改写成 PPO / GRPO，也没有新增训练设备或吞吐指标。第二、三、五篇论文明确保留“在审”。各版本的术语、翻译与数字逻辑校对记录见 [CONTENT_NOTES.md](docs/CONTENT_NOTES.md#全版本术语与逻辑校对2026-11-14)。

### 宋体 / 楷体对照版

两版共享 `content/` 的最新中文正文和个人信息。中文姓名、标题与正文整体切换，英文仍使用 IBM Plex；字号、行距、配色、照片与板块顺序一致，均为两页。

| 版本 | 中文字体 | 主文件 | PDF |
| --- | --- | --- | --- |
| 默认版 | 宋体姓名与分节标题，黑体正文 | `resume.tex` | `outputs/pdf/resume.pdf` |
| 宋体版 | Noto Serif SC Regular / Medium | `resume-songti.tex` | `outputs/pdf/resume-songti.pdf` |
| 楷体版 | LXGW WenKai Regular / Medium（霞鹜文楷） | `resume-kaiti.tex` | `outputs/pdf/resume-kaiti.pdf` |
| 空白模板 | 默认字体搭配 | `template.tex` | `outputs/pdf/template.pdf` |

```bash
./build.sh resume-songti
./build.sh resume-kaiti
# 或一次编译两个字体版本
make fonts
```

对照版均使用真实 Regular（400）与 Medium（500）字重，没有人工加粗。字体文件和开放许可证随项目携带。字体设置分别位于 `font-variants/songti.tex` 与 `font-variants/kaiti.tex`。

### 英文版

英文版入口为 `resume-en.tex`，正文位于 `content-en/`。内容与中文版逐项对齐，采用自然的英文研究型简历表达，不做逐字硬翻；当前为 3 页，避免为了两页强行压缩导致字号过小或技能板块拆分。

```bash
./build.sh resume-en
# 或
make english
```

支持 Tectonic 或 XeLaTeX，优先使用 Tectonic。若已有 MacTeX / TeX Live，也可以：

```bash
mkdir -p outputs/pdf
xelatex -interaction=nonstopmode -halt-on-error -output-directory=outputs/pdf resume.tex
xelatex -interaction=nonstopmode -halt-on-error -output-directory=outputs/pdf resume.tex
```

第二次编译用于更新总页数。请勿使用 pdfLaTeX。

## 后续怎么改

| 要改什么 | 文件 |
| --- | --- |
| 姓名、电话、邮箱、城市、研究方向 | `content/profile.tex` |
| 学历、奖项、公司日期、重复指标 | `content/shared.tex` |
| 默认版教育布局与课程 | `content/education.tex` |
| 论文标题、作者顺位、录用 / 投稿状态 | `content/publications.tex` |
| 字节跳动、阿里巴巴实习概览 | `content/experience.tex` |
| 天翼交通科技实习 | `content/experience-continued.tex` |
| 完整 AutoResearch、Holon、ProtAgent 正文 | `content/projects/*.tex` |
| 默认版项目排序 | `content/projects.tex` |
| 技能 | `content/skills.tex` |
| 训练版定位、精简教育 / 实习 / AutoResearch / 技能 | `content-rl/*.tex` |
| 训练版排序、分页与正文间距 | `resume-rl.tex` |
| 英文版正文 | `content-en/*.tex` |
| 配色、照片开关、是否手动分页 | `config.tex` |
| 首页 logo 路径与开关 | `content/profile.tex` |
| 字号、行距、分节、日期布局等样式 | `ai4s-resume.cls` |
| 板块顺序 | `resume.tex` |
| 宋体 / 楷体对照版的中文字体 | `font-variants/songti.tex` / `font-variants/kaiti.tex` |

改完正文后运行 `./build.sh`，查看新的 `outputs/pdf/resume.pdf`；训练版运行 `./build.sh resume-rl`，查看 `outputs/pdf/resume-rl.pdf`。共享内容修改后应分别重编译要使用的版本。

目前正文为 9.8 pt、行距 14.5 pt，日期为 8.4 pt，首页姓名为 28 pt，分节标题为 12.4 pt。中英文字体随项目携带，不需要另外安装。

| 用途 | 字体与字重 |
| --- | --- |
| 姓名 | Noto Serif SC SemiBold（思源宋体风格） |
| 中文分节标题 | Noto Serif SC SemiBold，较小字距，与姓名风格呼应 |
| 中文正文 | Noto Sans SC Regular（思源黑体风格） |
| 中文标题、指标、段落重点 | Noto Sans SC Medium，避免小字号的粗体过重 |
| 英文正文 | IBM Plex Sans Regular |
| 英文标题、日期、重点 | IBM Plex Sans Medium，与中文重点的字重保持一致 |
| 英文论文标题 | IBM Plex Serif Regular |

正文、标题和论文采用不同但协调的字体层级；重点使用真实字重，不依赖人工加粗。论文标题行距为 13.8 pt，各论文条目末留 6.5 pt 间距。论文状态独立成行，技能采用固定标签宽度，段落左对齐，避免中英文混排时空格被过度拉伸。

当前简化版不再重复显示页脚中的姓名与研究方向，也不显示分节线右侧的英文标签；分节标题后的横线与页脚横线已移除，页眉保留主分割线，论文与实习之间单独保留一条浅灰细线。`\cvsection` 的第二个英文参数和旧版 `\ResumeFooter` 字段仍保留为兼容接口，当前样式不展示这些文字。首页 logo 由 `\ResumeLogoEnabledtrue` 和 `\ResumeLogo` 控制，正式简历显示 `assets/fudan-logo.png`，空白模板默认不显示。

### 常用设置

在 `config.tex` 中统一调整字号与节奏：

```tex
\renewcommand{\ResumeBodySize}{9.8}
\renewcommand{\ResumeLeading}{14.5}
\renewcommand{\ResumeSectionGap}{11pt}
\renewcommand{\ResumeEntryGap}{6pt}
\renewcommand{\ResumeProjectGap}{10pt}
```

字体搭配的声明在 `ai4s-resume.cls` 顶部。新增字体时，请把开放授权的字体文件放入 `assets/fonts/` 并保存许可证。

关闭照片，在 `config.tex` 中改为：

```tex
\ResumePhotoEnabledfalse
```

黑白打印，在 `config.tex` 中改为：

```tex
\definecolor{Accent}{HTML}{222222}
```

更换照片，替换 `assets/photo.png` 或修改 `content/profile.tex` 中的路径。照片按原始比例显示。

默认版在科研项目之前显式分页，训练版在 ProtAgent 之后分页。大幅增删内容后，检查页数，可修改 `config.tex`：

```tex
\ResumeManualBreakfalse
```

日期、项目标题和论文条目使用 `needspace` 避免孤立标题；长段落仍允许自然分页。后续新增大量内容时，两页不是自动保证，需要重排或精简。

### 内容宏

```tex
\cvsection{实习经历}{EXPERIENCE}
\datedline{公司名称｜团队名称}{\dateRange{2026.09}{至今}}
\entrydetail{岗位名称 · 研究方向}
\begin{itemize}
  \item 说明工作方法与个人贡献，强调 \metric{可核对的结果}。
\end{itemize}

\projecttitle{项目名称｜研究问题}{机构 · 方法 / 技术路线}
\paper{完整论文标题。}{会议年份 · 状态 · 作者顺位}
\skill{训练与推理}{PyTorch、Transformers、DeepSpeed。}
```

LaTeX 中百分号写作 `\%`，下划线写作 `\_`，与号写作 `\&`。段落用空行或 `\par`，不必逐行手工加 `\\`。不要用负间距强行把长文塞回两页；先精简重复说明，必要时重新安排分页。

## 在编辑器中边写边看

项目带有 `.vscode/tasks.json`，在 TRAE / VS Code 中运行“编译我的简历”任务，或使用构建快捷键。

如果安装了 LaTeX Workshop 扩展，项目已经配置 Tectonic 和 XeLaTeX 两种 recipe，支持保存时编译、编辑器内 PDF 预览及 SyncTeX 源码定位。这些是可选编辑器功能，命令行编译不依赖扩展。

## Overleaf / 换一台电脑

将项目 ZIP 上传到 Overleaf，主文件选择 `resume.tex`，编译器选择 **XeLaTeX**。训练版选择 `resume-rl.tex`；英文版选择 `resume-en.tex`；宋体版、楷体版分别选择 `resume-songti.tex`、`resume-kaiti.tex`；空白模板选择 `template.tex`。字体在 `assets/fonts/` 中，不需要单独安装。

新电脑可安装 Tectonic（有 Homebrew 时使用 `brew install tectonic`），或安装 MacTeX / TeX Live 中的 XeLaTeX。字体已包含，但首次使用 Tectonic 仍需联网获取宏包。

## 本地版本管理

项目同步至 [stein-wang0226/resume-latex](https://github.com/stein-wang0226/resume-latex)，主分支为 `main`。后续编辑后可自行提交：

```bash
git add README.md LICENSE THIRD_PARTY_NOTICES.md ai4s-resume.cls config.tex \
  resume.tex resume-en.tex resume-songti.tex resume-kaiti.tex template.tex build.sh build.py Makefile .gitignore \
  .vscode content content-en font-variants assets licenses docs outputs/.gitkeep \
  outputs/pdf/resume.pdf outputs/pdf/template.pdf outputs/resume-preview.png \
  outputs/resume-page-1.png outputs/resume-page-2.png \
  outputs/pdf/resume-en.pdf outputs/resume-en-preview.png \
  outputs/template-preview.png outputs/upstream-comparison.png \
  outputs/typography-comparison.png outputs/pdf/resume-songti.pdf \
  outputs/pdf/resume-kaiti.pdf outputs/songti-kaiti-comparison.png \
  outputs/layout-simplification-comparison.png
git commit -m "Update resume"
git push
```

`outputs/pdf/` 中的 PDF 和 `outputs/` 中的预览随源码保存，便于在 GitHub 直接查看；辅助文件与本地项目打包文件仍忽略。个人信息、经历和照片都在源码中；本地项目与用于分享的通用模板可分别维护。

## 项目结构

```text
resume-template/
├── resume.tex                  我的简历主文件
├── resume-rl.tex               Agentic RL / 模型训练岗位入口
├── resume-en.tex                英文版入口，共享样式
├── resume-songti.tex            宋体版入口，共享正文
├── resume-kaiti.tex             楷体版入口，共享正文
├── template.tex                无个人信息的空白模板
├── ai4s-resume.cls              可复用样式与宏
├── config.tex                  外观与分页开关
├── content/                    共享个人信息、论文、事实与默认版正文
│   └── projects/               三个项目完整正文
├── content-rl/                 训练版定位与精简正文
├── content-en/                 英文版分板块正文
├── font-variants/              宋体 / 楷体的中文字体设置
├── assets/
│   ├── photo.png               从原 PDF 提取的照片
│   └── fonts/                  Noto Sans / Serif SC、霞鹜文楷与 IBM Plex 字体
├── build.sh / build.py          构建入口
├── Makefile                    make all
├── .vscode/                    编辑器任务与 LaTeX 配置
├── docs/                       模板比较、内容核对、验收记录
├── licenses/                   上游与字体许可
└── outputs/
    ├── pdf/                    所有简历 PDF 与空白模板
    ├── *.png                   预览与对照图
    └── ai4s-resume-project.zip  完整可编辑项目包（本地）
```
