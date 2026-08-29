# tikz-drawing-skill

面向**数学建模竞赛的非组图场景**的 TikZ 绘图 Skill：绘制单张学术级插图（算法流程图、思维导图、几何示意图、电路原理图、神经网络图、系统架构图等），可直接插入竞赛论文。**不含组图场景**——多子图组合、期刊级复杂图请另行处理。

## 特性

- 🎯 **竞赛定位（非组图）**：面向算法流程图、思维导图、几何示意图、电路原理图、神经网络图、系统架构图等竞赛常见**单张配图**，单图、结构简单、信息密度适中；不含组图/期刊级复杂图场景
- 📐 **论文级排版**：内置学术配色（2 套）、字号规范、CJK 字体可移植配置、`standalone` 文档骨架
- 🧭 **可复现流程**：需求确认 → 模板骨架 → 编写代码 → 编译渲染 → 视觉验收，五步工作流
- 🧪 **自动化检查**：静态安全检查脚本 + 一键编译渲染脚本 + 9 项视觉审查清单
- 🗂 **示例库**：11 个可直接编译的参考示例

## 目录结构

```
tikz-drawing-skill/
├── SKILL.md                    # Skill 主文件
├── references/                 # 按需加载的参考文档
│   ├── basic-syntax.md         # TikZ 基础语法教程
│   ├── tikz-global-rules.md    # 全局约束
│   ├── lessons.md              # 基线参数与踩坑教训
│   ├── tikz-colors.md          # 配色方案
│   └── visual-review-checklist.md  # 9 项视觉审查清单
├── scripts/
│   ├── compile_render.py       # 一键编译 + 渲染 PNG
│   └── check_tikz_safety.py    # 静态安全检查
└── template/                   # 可编译示例
    ├── tikz-template.tex       # 标准模板骨架
    ├── 思维导图和树状图/       # 2 个示例
    ├── 算法流程图/             # 2 个示例
    ├── 几何示意图/             # 2 个示例
    ├── 电路原理图/             # 3 个示例
    ├── 神经网络图/             # 1 个示例
    └── 系统架构图/             # 1 个示例
```

## 安装与使用

克隆本仓库到本地：
```bash
git clone https://github.com/flyingyuya/tikz-drawing-skill.git ~/AI-skills
cd ~/AI-skills
```

### 安装到 Pi

将本目录链接到 Pi 的 skill 目录（任一即可）：

```bash
# 全局安装
ln -s "$(pwd)/tikz-drawing-skill" ~/.pi/agent/skills/tikz-drawing-skill

# 或项目级安装
mkdir -p .pi/skills
ln -s "$(pwd)/tikz-drawing-skill" .pi/skills/tikz-drawing-skill
```

之后在对话中描述需求（如"画一个算法流程图"），AI 会自动加载本 Skill；也可用 `/skill:tikz-drawing` 强制加载。

### 安装到 Claude Code

```bash
# 全局安装
mkdir -p ~/.claude/skills
ln -s "$(pwd)/tikz-drawing-skill" ~/.claude/skills/tikz-drawing-skill

# 或项目级安装
mkdir -p .claude/skills
ln -s "$(pwd)/tikz-drawing-skill" .claude/skills/tikz-drawing-skill
```

### 安装到 OpenAI Codex

命令安装：
```bash
$skill-installer install https://github.com/flyingyuya/tikz-drawing-skill
```

手动安装：
```bash
# 全局安装
mkdir -p ~/.codex/skills
ln -s "$(pwd)/tikz-drawing-skill" ~/.codex/skills/tikz-drawing-skill

# 或项目级安装
mkdir -p .codex/skills
ln -s "$(pwd)/tikz-drawing-skill" .codex/skills/tikz-drawing-skill
```

> 💡 **提示**：如不想用符号链接，直接 `cp -r` 复制目录也可；更新 Skill 内容后需重新复制。符号链接则自动同步最新内容。

### 环境要求

| 依赖 | 用途 | 检查命令 |
|------|------|---------|
| TeX Live（含 xelatex） | 编译 TikZ | `which xelatex` |
| CJK 字体 | 中文渲染 | `fc-list \| grep "Noto Sans CJK SC"`（Linux） |
| poppler-utils（pdftoppm） | PDF → PNG | `which pdftoppm` |
| Python 3 + PIL（可选） | 编译渲染脚本 | `python3 -c "import PIL"` |
| PyMuPDF（可选） | 视觉 QA 增强 | `pip install pymupdf` |

> ⚠️ **CJK 字体可移植性**：编译前用 `fc-list` 确认本机字体，修改 `tikz-template.tex` 中 `\setCJKmainfont{...}` 为对应字体（macOS → PingFang SC；Linux → Noto Sans CJK SC；Windows → Microsoft YaHei）。

## 示例预览

| 分类 | 示例 | 说明 |
|------|------|------|
| 系统架构图 | `data-pipeline-architecture.tex` | **自研**，数据管道四阶段流水线，演示背景框+标题条+渐变箭头+框内反馈 |
| 算法流程图 | `Easy-maintenance-flowchart.tex` | chains 库流程 + 循环回边 |
| 算法流程图 | `Simple-flowchart.tex` | 经典模型选择流程图（`\tikzstyle` 旧写法参考） |
| 神经网络图 | `neural-networks.tex` | `\foreach` 多层网络 + 层间连线 |
| 电路原理图 | `buck-and-buck-boost-converters.tex` | circuitikz 电源转换电路 |
| 几何示意图 | `CMS-coordinate-system.tex` | tikz-3dplot 三维坐标系 |
| 思维导图 | `Physics-fields-development.tex` | mindmap 库知识结构图 |

> 示例来自 [tikz.net](https://tikz.net) 开源网站（结构参考），自研示例遵循本 Skill 规范全部示例已在本机 TeX Live 2026 + Noto Sans CJK 下编译验证通过。

## 工作原理

1. **定位**：SKILL.md 定义竞赛级绘图标准，区分"简单竞赛图"与"期刊复杂图"（后者不适用）
2. **加载**：AI 按需加载 `references/` 下的精简规则（已从期刊版裁剪，tokens 消耗大幅下降）
3. **生成**：复制模板 → 参考分类示例 → 遵守全局规则编写
4. **验证**：编译 → 渲染 PNG → 对照 9 项视觉审查清单验收 → 交付

## License

MIT
