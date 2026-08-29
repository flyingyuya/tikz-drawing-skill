---
name: tikz-drawing
description: 使用 LaTeX TikZ 绘制数学建模竞赛的非组图场景配图（算法流程图、思维导图、几何示意图、电路原理图、神经网络图、系统架构图等单张插图）。提供竞赛级排版规范、可复用模板与编译验证流程，产出可直接嵌入竞赛论文的学术插图。不含组图/期刊级复杂图场景。
---

# TikZ 绘图技能（数学建模竞赛版）

## 定位与适用范围

本 Skill 面向**数学建模竞赛的非组图场景**——单张配图、结构简单、信息密度适中，追求清晰、规范、快速出图。适合：算法流程图、思维导图/树状图、几何示意图、电路原理图、神经网络图、简单系统架构图。

**不适用**：① 组图场景（多子图组合排版、跨子图对齐）——本 Skill 每次产出一张独立单图，组图请用其他工具拼合；② 期刊级复杂图（多层 zone 分层、嵌入数据可视化、复杂树状扇出）——如需绘制请另行处理，本 Skill 不加载相关复杂规则。

## 概览

TikZ 是 LaTeX 宏包，可创建高质量图表。加载方式：

```latex
\usepackage{tikz}
\usetikzlibrary{arrows.meta,shapes,positioning,fit,backgrounds,calc} % 按需调用
```

嵌入中文需要 `ctex`：

```latex
\usepackage[fontset=none]{ctex}
\setCJKmainfont{Noto Sans CJK SC}   % ← 按本机字体替换（见 references/tikz-global-rules.md）
```

绘图使用 `tikzpicture` 环境：

```latex
\begin{tikzpicture}
% <代码写在这里>
\end{tikzpicture}
```

完整可编译骨架见 `template/tikz-template.tex`（复制即用）。

## 绘制规则

> 生成代码前必须加载 `references/tikz-global-rules.md`；需要数值基线时加载 `references/lessons.md`；配色见 `references/tikz-colors.md`。

### 字体与字号

- 相对字号（`\small`、`\footnotesize`），禁止硬编码绝对字号
- 图 > 12cm 高用 `\small` + `\footnotesize`；紧凑图可用 `\footnotesize` + `\scriptsize`
- 字体与本机 CJK 字体协调（编译前 `fc-list` 确认，编译后 `grep "Missing character"`）

### 配色（克制）

- 学术浅色系（默认）或黑白极简系，见 `references/tikz-colors.md`
- 严禁高饱和彩虹色/荧光色；整图 ≤ 6 色 + 1 强调色；灰度打印仍可分辨

### 对齐与间距

- 显式声明 `node distance`；用 `positioning` 相对定位或 matrix 库
- 禁止盲目硬凑绝对坐标（几何图例外）
- 同层相邻框 ≥ 1.5cm，上下 ≥ 1.2cm，多列并列 2.5–3cm

### 线条与箭头

- 加载 `arrows.meta`，统一 `-{Stealth}`；用模板 canonical 样式（`arrow`/`arrow thick`/`arrow thin`/`arrow short`）
- 交叉线必须处理，禁止硬穿；连线弯折 `rounded corners=5pt`，弯折后直线段 ≥ 1.5cm
- **箭头视觉流向 = 逻辑流向**：目标在哪侧就从哪侧锚点出发/进入

### 连线不穿节点

跨层连线必须检查路径是否经过其他节点矩形区域，有冲突则移到空隙中绕行。

## 参考示例

> 示例来自 tikz.net 开源网站，用于**参考结构与写法**，正式绘制以 `template/tikz-template.tex` 为骨架、遵守 `references/tikz-global-rules.md`。tikz.net 示例可能使用旧写法（如 `matrix` 布局、渐变填充、裸 `->`），可借鉴结构但照抄前需确认与模板规范一致。
>
> **已全部编译验证通过**（2026-08-28）。已知无害噪音：`ARM-CPU-Datapath.tex`/`CMS-coordinate-system.tex`/`Easy-maintenance-flowchart.tex` 的 `grep "Missing character"` 会出现少量 nullfont 警告（分号/层名 echo），PDF 内容完整，可忽略。

### 思维导图 / 树状图

- 适用：概念分解、知识结构、因素分析
- 要点：根节点居中/顶部，子节点放射或分层；`edge from parent` + 节点样式
- 示例：`template/思维导图和树状图/Data-center-networks-composition.tex`、`template/思维导图和树状图/Physics-fields-development.tex`

### 算法流程图

- 适用：算法步骤、求解流程、模型流程
- 要点：`matrix of nodes` 或定位布局；判断框用 diamond；`-latex` 箭头 + 循环回边
- 示例：`template/算法流程图/Simple-flowchart.tex`、`template/算法流程图/Easy-maintenance-flowchart.tex`

### 几何示意图

- 适用：几何建模、坐标变换、物理示意
- 要点：**允许绝对坐标**；网格 + 坐标轴 + 矢量标注；`\filldraw` 标记关键点
- 示例：`template/几何示意图/CMS-coordinate-system.tex`、`template/几何示意图/stereographic-projection-in-spherical-coordinates.tex`

### 电路原理图

- 适用：电路分析、信号处理
- 要点：用 `circuitikz` 包（非纯 tikz）；`ctikzset` 统一器件尺寸；需加载 `circuitikz.sty`
- 示例：`template/电路原理图/buck-and-buck-boost-converters.tex`、`template/电路原理图/ARM-CPU-Datapath.tex`、`template/电路原理图/monostable-&-multistable-multivibrator.tex`

### 神经网络图

- 适用：神经网络结构、深度学习模型示意
- 要点：`\foreach` 循环生成多层节点；层间连线循环；`arrows.meta` 控制箭头大小
- 示例：`template/神经网络图/neural-networks.tex`

### 系统架构图

- 适用：系统分层、数据流、模块关系、阶段流水线
- 要点：每个阶段=1个背景框（`fit` 包裹模块 + 隐形锚点撑高顶部）；阶段标题放背景框**内部顶部**的深色标题条（白字）；阶段之间用**1个粗渐变拖尾箭头**（`\shadedraw` 多边形）整体流动，而非模块对模块的细线；阶段内模块用细箭头横向连接
- 示例：`template/系统架构图/data-pipeline-architecture.tex`（本 Skill 自带，严格符合模板规范）

## 工作流程

> 每步明确加载哪些文件，避免无谓 token 消耗。

### ① 需求确认

明确：图类型（六类之一）、内容结构（模块/元素清单）、尺寸（单栏/双栏、高度）、语言（中文/英文）、配色（默认学术浅色）。

### ② 搭建骨架

复制 `template/tikz-template.tex` 为工作文件。**按需**加载 1 个参考示例（仅当结构相似时，读 `template/<分类>/<对应示例>`）与 `references/lessons.md`（需要数值基线时）。

### ③ 编写代码

遵守 `references/tikz-global-rules.md` 全部约束（已在前文「绘制规则」摘要）。**先布局后连线**：用 style 定义节点 → positioning 相对定位摆放 → 最后画连线。

### ④ 编译与渲染

```bash
cd <工作目录>
xelatex -interaction=nonstopmode <file>.tex
grep "Missing character" <file>.log        # 必须无输出
pdftoppm -png -r 200 <file>.pdf <file>     # 渲染 PNG 预览
```

（也可用 `scripts/compile_render.py` 一键完成，见下方脚本说明。）

### ⑤ 视觉验收与交付

渲染 PNG 后加载 `references/visual-review-checklist.md`，逐项检查 9 项。任一 N → 小步修复 → 重编译渲染 → 再查。全部 Y → 交付。

## 脚本

- `scripts/compile_render.py` — 编译 + 渲染 PNG 一键脚本（`python3 scripts/compile_render.py <file.tex> --dpi 200`）。可选 `--visual-check` 跑渲染后视觉 QA，但需要 PyMuPDF（`pip install pymupdf`），未安装时会提示错误；**无 PyMuPDF 时仍可正常编译与渲染 PNG**
- `scripts/check_tikz_safety.py` — 静态安全检查（缺失 tikzpicture、长文本未换行、rotate=90 无 anchor 等）

## 最终交付

交付物清单：
1. `.tex` 源码（standalone 类，可直接编译）
2. 渲染 PNG（`pdftoppm -png -r 200`）供论文/文档直接插入
3. （可选）嵌入 LaTeX 正文的最小片段：

> 产物存放路径应符合项目规范，以避免污染当前工作区：交付的`.tex`源码及 PNG 图片应存放于新建子目录中或已有目录（如`figures`）

```latex
% 论文正文中：编译 PDF 后 \includegraphics
\usepackage{graphicx}
\begin{figure}[htbp]
  \centering
  \includegraphics[width=0.8\linewidth]{figure.png}
  \caption{图标题}
  \label{fig:xxx}
\end{figure}
```

**交付前自检清单**（与 `references/visual-review-checklist.md` 一致）：

- [ ] `xelatex` 编译通过，`grep "Missing character"` 无输出
- [ ] 公式/特殊字符渲染正常
- [ ] 无标签重叠、无大块空白、节点无重叠
- [ ] 模块与连线齐全，箭头方向正确
- [ ] 无斜线、弯折 ≤ 2 次、无穿越节点的连线
- [ ] 整图平衡，最小文字可读，灰度下仍可分辨
- [ ] 字体已按本机平台替换（`fc-list` 确认）
