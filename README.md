# tikz-drawing-skill

面向**数学建模竞赛配图**的 TikZ 绘图 Skill（Agent Skills 规范），让 AI 助手能够绘制可直接插入论文的学术级插图。

## 特性

- 🎯 **竞赛定位**：面向算法流程图、思维导图、几何示意图、电路原理图、神经网络图、系统架构图等竞赛常见配图，单图、结构简单、信息密度适中
- 📐 **论文级排版**：内置学术配色（2 套）、字号规范、CJK 字体可移植配置、`standalone` 文档骨架
- 🧭 **可复现流程**：需求确认 → 模板骨架 → 编写代码 → 编译渲染 → 视觉验收，五步工作流
- 🧪 **自动化检查**：静态安全检查脚本 + 一键编译渲染脚本 + 9 项视觉审查清单
- 🗂 **示例库**：11 个可直接编译的参考示例（含本 Skill 自带的阶段流水线架构图）

## 目录结构

```
tikz-drawing-skill/
├── SKILL.md                    # Skill 主文件（frontmatter + 定位 + 规则 + 流程）
├── references/                 # 按需加载的参考文档
│   ├── basic-syntax.md         # TikZ 基础语法教程
│   ├── tikz-global-rules.md    # 全局约束（竞赛版，精简自期刊版）
│   ├── lessons.md              # 基线参数与踩坑教训（间距/字号/箭头）
│   ├── tikz-colors.md          # 配色方案（学术浅色系 + 黑白极简系）
│   ├── visual-review-checklist.md  # 9 项视觉审查清单
│   └── archive/                # 期刊级原稿归档（gitignore，不提交）
├── scripts/
│   ├── compile_render.py       # 一键编译 + 渲染 PNG
│   ├── check_tikz_safety.py    # 静态安全检查
│   └── archive/                # 幻灯片场景脚本（gitignore，不提交）
└── template/                   # 可编译示例（tikz.net 来源 + 自研）
    ├── tikz-template.tex       # 标准模板骨架（复制即用）
    ├── 思维导图和树状图/       # 2 个示例
    ├── 算法流程图/             # 2 个示例
    ├── 几何示意图/             # 2 个示例
    ├── 电路原理图/             # 3 个示例
    ├── 神经网络图/             # 1 个示例
    └── 系统架构图/             # 1 个自研示例（阶段流水线）
```

## 安装与使用

### 作为 Pi Skill 安装

将本目录链接到 Pi 的 skill 目录（任一即可）：

```bash
# 全局安装
ln -s "$(pwd)/tikz-drawing-skill" ~/.pi/agent/skills/tikz-drawing-skill

# 或项目级安装
mkdir -p .pi/skills
ln -s "$(pwd)/tikz-drawing-skill" .pi/skills/tikz-drawing-skill
```

之后在对话中描述需求（如"画一个算法流程图"），AI 会自动加载本 Skill；也可用 `/skill:tikz-drawing` 强制加载。

### 环境要求

| 依赖 | 用途 | 检查命令 |
|------|------|---------|
| TeX Live（含 xelatex） | 编译 TikZ | `which xelatex` |
| CJK 字体 | 中文渲染 | `fc-list \| grep "Noto Sans CJK SC"`（Linux） |
| poppler-utils（pdftoppm） | PDF → PNG | `which pdftoppm` |
| Python 3 + PIL（可选） | 编译渲染脚本 | `python3 -c "import PIL"` |
| PyMuPDF（可选） | 视觉 QA 增强 | `pip install pymupdf` |

> ⚠️ **CJK 字体可移植性**：编译前用 `fc-list` 确认本机字体，修改 `tikz-template.tex` 中 `\setCJKmainfont{...}` 为对应字体（macOS → PingFang SC；Linux → Noto Sans CJK SC；Windows → Microsoft YaHei）。

## 快速开始

```bash
# 1. 复制模板开始绘制
cp template/tikz-template.tex my_figure.tex

# 2. 编译 + 渲染 PNG（一键）
python3 scripts/compile_render.py my_figure.tex --dpi 200

# 3. 静态安全检查（编译前可选）
python3 scripts/check_tikz_safety.py my_figure.tex

# 4. 编译后必须检查中文字体缺失（xelatex 对缺字体静默失败）
grep "Missing character" my_figure.log
```

编译产物：`my_figure.pdf`（矢量）+ `my_figure.png`（200dpi 位图），可直接 `\includegraphics` 插入论文。

## 设计规范速览

- **配色克制**：学术浅色系或黑白极简，整图 ≤ 6 色 + 1 强调色，灰度打印仍可分辨
- **相对定位**：显式声明 `node distance`，用 `positioning` 库相对定位，禁止硬凑绝对坐标（几何图例外）
- **统一箭头**：加载 `arrows.meta`，用模板 canonical 样式（`arrow`/`arrow thick`/`arrow thin`/`arrow short`）
- **正交连线**：箭头视觉流向 = 逻辑流向；弯折 `rounded corners=5pt`；禁止斜线段
- **阶段流水线**：每阶段一个背景框 + 框内标题条，阶段间用粗渐变拖尾箭头整体流动，反馈回环收进框内

## 示例预览（精选）

| 分类 | 示例 | 说明 |
|------|------|------|
| 系统架构图 | `data-pipeline-architecture.tex` | **自研**，数据管道四阶段流水线，演示背景框+标题条+渐变箭头+框内反馈 |
| 算法流程图 | `Easy-maintenance-flowchart.tex` | chains 库流程 + 循环回边 |
| 算法流程图 | `Simple-flowchart.tex` | 经典模型选择流程图（`\tikzstyle` 旧写法参考） |
| 神经网络图 | `neural-networks.tex` | `\foreach` 多层网络 + 层间连线 |
| 电路原理图 | `buck-and-buck-boost-converters.tex` | circuitikz 电源转换电路 |
| 几何示意图 | `CMS-coordinate-system.tex` | tikz-3dplot 三维坐标系 |
| 思维导图 | `Physics-fields-development.tex` | mindmap 库知识结构图 |

> 示例来自 [tikz.net](https://tikz.net) 开源网站（结构参考），自研示例遵循本 Skill 规范。tikz.net 示例可能用旧写法（`matrix`、渐变填充、裸 `->`），照抄前需对齐模板规范。全部示例已在本机 TeX Live 2026 + Noto Sans CJK 下编译验证通过。

## 工作原理（AI 使用指南）

1. **定位**：SKILL.md 定义竞赛级绘图标准，区分"简单竞赛图"与"期刊复杂图"（后者不适用）
2. **加载**：AI 按需加载 `references/` 下的精简规则（已从期刊版裁剪，tokens 消耗降约 79%）
3. **生成**：复制模板 → 参考分类示例 → 遵守全局规则编写
4. **验证**：编译 → 渲染 PNG → 对照 9 项视觉审查清单验收 → 交付

## License

MIT
