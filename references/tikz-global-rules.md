# TikZ 全局约束

> **何时加载**：确定使用 TikZ 格式后，生成代码前必须加载本文件。
> **定位**：本 Skill 面向数学建模竞赛类配图——单图、结构简单、信息密度适中。期刊级复杂技巧（多 zone 分层、树状扇出、嵌入数据可视化等）不适用。

## 语言与字体

- 简体中文标签，简洁准确；不用引号，不在标签中夹英文（除非用户要求）
- **禁止 `rotate=90` 中文**——xelatex 渲染为不可读色块，所有标注水平放置
- **CJK 字体可移植性**（关键）：
  - 编译前必须 `fc-list | grep "字体名"` 确认字体存在
  - 多平台字体对照表：

    | 平台 | 首选字体 | LaTeX 配置 |
    |------|---------|-----------|
    | macOS | PingFang SC | `\setCJKmainfont{PingFang SC}` |
    | Linux | Noto Sans CJK SC | `\setCJKmainfont{Noto Sans CJK SC}` |
    | Windows | Microsoft YaHei | `\setCJKmainfont{Microsoft YaHei}` |

  - ⚠️ xelatex 对缺失字体**静默失败**：仍生成 PDF 但中文全丢。编译后必须 `grep "Missing character" *.log` 检查
  - 中文支持优先 `ctex`（`\usepackage[fontset=none]{ctex}` + 上表字体）

## 布局

- **字号与画布比例**：图纵向总长 > 12cm 时全局用 `\small`、标注用 `\footnotesize`；紧凑图可用 `\footnotesize` + `\scriptsize`。渲染 PNG 后检查最小文字是否可读
- **空白区域填充**：生成后检查有无大面积空白（宽度 > 3cm 且高度 > 2cm 的无内容区域），有则用注释框或图例填充，优先放两元素之间而非图最外侧
- **对齐**：显式声明 `node distance`；节点用 `positioning` 相对定位（`above=of ...`、`right=of ...`）或 matrix 库；**几何图例外：允许绝对坐标**。禁止盲目硬凑绝对坐标堆砌复杂布局
- **间距基线**（来自 lessons.md）：同层相邻框 x 间距 ≥ 1.5cm；上下相邻框 y 间距 ≥ 1.2cm（用 `below=1.2cm of`）
- 模块间留合理间距，箭头避免交叉

## 配色

- 预定义 2 套学术配色（见 `tikz-colors.md` 与 `tikz-template.tex`）：
  - 学术浅色系（蓝/绿/橙/紫/红/灰，`fill=xxx!10~20, draw=xxx!80`）
  - 黑白极简系（`fill=white, draw=black`）
- 配色克制，**严禁高饱和彩虹色或荧光色**
- **同一实体全图同色**；整图 ≤ 6 色、1 个强调色
- **灰度打印安全**：不能只靠色相区分，明度上也要有差。自检：图转灰度后各区块仍可分辨
- 红/绿留给"有向"语义（红=负向/警告，绿=正向/创新），不做普通分类色

## 线条与箭头

- 必须加载 `arrows.meta` 库，统一现代箭头（`-{Stealth}` 或 `-{Latex}`），禁止裸 `->` 混用
- 箭头样式用模板预定义 canonical styles（`arrow` / `arrow thick` / `arrow thin` / `arrow short`），禁止手写 `-{Stealth[scale=X]}`
- 交叉线条必须处理（`rounded corners` 或绕行），禁止线条直接硬穿

## 连线规范

### "能直就直"原则

源和目标在同一 x 或同一 y → 直接直线连接，不要 L 型弯折：
- 同 x → `(A.south) -- (B.north)` 纯垂直
- 同 y → `(A.east) -- (B.west)` 纯水平
- 只有 x 和 y 都不同才用 L 型（`-|` / `|-` 自动拐点）

### L 型弯折质量

- 弯折处用 `rounded corners=5pt`（唯一值），弯折后到目标的直线段 ≥ 1.5cm
- 路径中每个中间点必须与前一个点共享 x 或 y（禁止 `(3.5, 9)` 这类两坐标都不同的中间点）
- 最多 2 个弯折（L 型 1 个、U 型 2 个），禁止斜线段
- 长距离回路（U 型 > 10cm）才拆 3 段独立 `\draw`，中间段无箭头；普通连线用单条 `\draw` + `rounded corners`

### 箭头方向感（最常被忽略）

**每条箭头的视觉流向必须与逻辑流向一致**：
- 目标在源**正上方** → 从 `.north` 出发；**正下方** → `.south`；**右边** → `.east`；**左边** → `.west`
- 到达锚点同理：从源所在方向进入目标
- **自检**：逐条 `\draw` 检查出发锚点是否朝着目标；第一段线段的方向就是读者对这条箭头的第一印象
- **禁止中间点超越目标**：`(A) -- (mid) -- (B)` 中 mid 的 y 超过 B 的 y 会让最后一段方向反转、箭头朝下——同轴路径删掉多余中间点直连

### 连线不穿越节点框（反复踩坑）

画跨层连线时必须检查路径是否经过其他节点矩形区域。有冲突则把出发点的 x 移到两个节点之间的空隙中。

### 连线标签

- tag 标签放在连线空白区域段上，不放在经过节点附近的段上
- 首选 `above=2pt` 放连线旁边（无背景）；必须骑线时用 `fill=white, fill opacity=0.85` 半透明白底
- **禁止**标签白底把箭头线截断成两段

## 代码规范

- `standalone` 文档类，`border=25pt`
- 所有节点用 `style` 定义 + `positioning` 相对定位（几何图例外）
- 编译：`xelatex -interaction=nonstopmode`
- 编译后必查 `grep "Missing character" *.log`（字体缺失静默失败）
- 框内文字放框内（`\\` 换行 + 第二行小字号），**不要外挂到框正下方**——下方标注会被连线穿过
- 多节点并列用横排（不要纵向堆叠），列间距 2.5–3cm

## 阶段流水线图（系统架构/数据流）

**核心原则：阶段是整体，不是模块堆**。当图结构是"若干个阶段，每阶段包含一组模块"时：

- **不要把每个模块各自向下连到下一阶段的对应模块**——那会造成 N×N 条竖线，视觉杂乱
- 正确做法：把每个阶段当作一个**整体背景框**，阶段之间用**1 个粗渐变拖尾箭头**（`\shadedraw` 多边形）整体流动
- 阶段标题放在**背景框内部顶部的深色标题条**上（白字），不要悬浮在框外
- 阶段内模块用细箭头横向连接（能直就直）
- **渐变箭头在空隙中上下居中**（用 `$(zN.south)!0.5!(zM.north)$` 计算空隙中点），不要硬编码绝对 y——会贴边、与上下阶段距离不均
- **阶段内反馈回环（如迭代优化）收进背景框内闭环**（给背景框加底部隐形锚点撑高框底），标注也放框内，不要外露到框外
- **非对称框：只为含内部内容的框做大**。普通阶段的背景框只用顶部锚点 `t` 撑高（容纳标题条）即可，框紧凑；含反馈线的阶段额外加底部锚点 `b` 撑高框底。**不要给所有阶段都加底部锚点「强求四框等高」**——那会让不需要底部空间的阶段框内出现大块空白。正确做法：`z1/z2/z4` 只 `fit=(模块)(t)`，`z3` `fit=(模块)(t3)(b3)`（框更高）。空隙自然不等（`gap1≈gap2 > gap3`），但这是可接受的取舍——紧凑优先于严格等高。

**间距基准**：阶段中心垂直间距 **5cm**（相邻框空隙约 2.5cm），避免过大留白导致图过扁。模块行高约 0.9cm，背景框 fit 后约 1.2cm，故 5cm 间距留出约 2.6cm 空隙放渐变箭头。

**渐变拖尾箭头 —— 必须在空隙中上下居中，且能放进最窄空隙**（不要硬编码绝对 y，箭头会贴边、与上下距离不均）：
```latex
% 计算每个阶段间空隙的中点（背景框 zN 的 south 到 zM 的 north 的中点）
\coordinate (gap1) at ($(z1.south)!0.5!(z2.north)$);
% 箭头以 gap1 为原点，每个角点用 [xshift,yshift] 定位（不用 ++，会累积偏移造成自相交）
% 尺寸：箭身半宽 0.3、箭头半宽 0.8、整体高 1.2cm（±0.6）——能放进最窄的空隙
\shadedraw[draw=acaBlueLine!90!black, line width=1.2pt,
           top color=acaBlueLine!15, bottom color=acaBlueLine!85]
  ([xshift=-0.3cm,yshift=0.6cm]gap1) -- ([xshift=0.3cm,yshift=0.6cm]gap1) --
  ([xshift=0.3cm,yshift=-0.1cm]gap1) -- ([xshift=0.8cm,yshift=-0.1cm]gap1) --
  ([xshift=0cm,yshift=-0.6cm]gap1) -- ([xshift=-0.8cm,yshift=-0.1cm]gap1) --
  ([xshift=-0.3cm,yshift=-0.1cm]gap1) -- cycle;
```
> ⚠️ 箭头整体高度必须按**最窄空隙**定（`箭高 ≤ 最窄空隙`），否则窄空隙里会贴边重叠。空隙不均衡时（含反馈的大框使 gap3 变窄），箭头取小尺寸统一，保证都在各自空隙居中。

**背景框 + 内部标题条模板**：
```latex
% 模块组上方 1.3cm 放隐形锚点 t1，撑高背景框顶部
\coordinate (t1) at (3.8,1.3);
\begin{pgfonlayer}{background}
  \node[stage bg, fill=zoneBlueBg, draw=acaBlueLine!70, fit=(sensor)(crawl)(survey)(t1)] (z1) {};
  % 标题条引用 z1.north，精确放在框内顶部
  \node[stage title, fill=acaBlueLine, anchor=north, minimum width=10.5cm]
      at ([yshift=-0.12cm]z1.north) {阶段一：数据采集};
\end{pgfonlayer}
```

**反馈/跨阶段连线 —— 必须收进背景框内 + 完全正交**（不要外露到框外，不要一次斜线折叠）：
```latex
% ✅ 正确：完全在阶段三框内闭环，且全程正交（垂直下 → 水平左 → 垂直上）
% 需给阶段三背景框加一个底部隐形锚点 b3，撑高框底容纳反馈线
\coordinate (b3) at (3.8,-11.1);   % 底部锚点，撑高框底
\node[stage bg, ..., fit=(model)(solve)(tune)(t3)(b3)] (z3) {};  % 背景框含 b3
\draw[arrow thin, dashed, rounded corners=5pt]
    (tune.south) -- (tune.south |- 0, -11.0) -- (0, -11.0) -- (model.south);
\node[annot] at (1.9, -11.0) {迭代优化};   % 标注也放框内，不外露

% ❌ 错误：反馈线绕到背景框左侧外部（rail x=-4.8），既外露又可能与箭头冲突
\draw[arrow thin, dashed] (tune.south) -- (tune.south |- -4.8,-11.4) -- (-4.8,-10) -- (model.west);
```

## 检查清单（代码级，渲染前）

- [ ] 所有 `\draw[arrow]` 用模板预定义样式，无手写 `-{Stealth[...]}`
- [ ] 每条箭头出发/到达锚点方向与逻辑流向一致
- [ ] 无斜线段，弯折 ≤ 2 次，中间点与前点共享 x 或 y
- [ ] 无穿越节点框的连线
- [ ] 标签无重叠、无骑线截断
- [ ] 中文字体已确认存在（`fc-list`），模板字体名已替换为本机字体
- [ ] 阶段流水线图：每阶段是整体背景框 + 内部标题条，阶段间用 1 个渐变箭头整体流动（而非 N×N 竖线）
