# 论文架构图、方法图与数学推导图指南

## 1. 用图形承载结构，拒绝“纯文字框图”

- **微型图元优先**：架构总览图与方法图里，每个核心模块尽量放进能一眼看懂数据结构和计算的极简图元，而不是塞满文字的矩形框：
  - 图划分/树结构：6–8 个节点的平面小图 + 虚线割边 + 3 层微型树（用浅色区分边界节点与省略节点）；
  - 分块/矩阵运算：`4×4` 微型网格块 + 对角/方向箭头，或“行向量 $\otimes$ 小矩阵 $=$ 结果行”的代数小图；
  - 稀疏存储/压缩表示：实心高亮行 + 虚线空槽行叠加，一眼对比“保留部分”与“省略部分”；
  - 扫描/归约查询：两行对齐向量格子，高亮最小列并用短箭头指向输出符号。
- **算法示例可反推**：对细节算法图选一个能逐项手算核对的小例子（如 6–8 节点图），各分面沿用同一套顶点、边权与符号，让读者能顺着图把结果推回来。

## 2. 线条流向与留白克制

- **横平竖直、单一主流向**：跨阶段尽量保持单向流水线（如左→右），阶段内部保持严格水平或对称垂直箭头。避免在模块之间绕出多弯折线或重复表达同一依赖的回环箭头。
- **不穿边框、不贴边**：指向外部容器的垂直箭头精确停在容器外框边线上（TikZ 可用 `(a.south |- container.north)`），不穿过外框线再扎进内部子块。
- **精简浅灰小字**：画完后逐条审视所有浅灰副标题与小注——凡是标题、箭头或小图本身已经说清楚的说明文字全部删掉，只保留图元无法表达的核心关键词（如算法模式名、关键压缩比例、缓存策略名）。图元底部与下方文字之间保持清晰白边，防止圆点或下标碰字。

## 3. 去“AI 味”的顶会配色规范

- **避坑（典型 AI / PPT 看板感）**：不要用彩色虚线大底框把每个阶段涂满底色，不要把大标题和所有卡片边框都染成蓝/棕撞色（例如高饱和深蓝配土棕/大块米褐底）。
- **顶会标准基调（参考 CTL PVLDB'25、DHL SIGMOD'25、G2H PVLDB'24）**：
  - **纯白底 + 细黑卡片框 + 纯黑标题**：阶段外框仅用极细浅灰虚线（白底不填色），卡片边框统一近黑细线（`0.55pt`），所有标题纯黑。
  - **语义色只落在关键图元与流向箭头上**（2 个主语义色 + 最多 1 个极克制的瞬态高亮色）：

| 语义角色 | 填充色 (HEX) | 边框 / 箭头色 (HEX) | 典型用途 |
|---|---|---|---|
| 结构 / 文字 / 卡片框 | `#FFFFFF`（纯白） | `#111111`（近黑） | 卡片外框、标题、主符号 |
| 辅助容器 / 阶段虚线 | `#F0F0F0`（浅灰） | `#B8B8B8` / `#4D4D4D` | 离线预处理、静态状态底块、关键短注 |
| 语义色 A：天蓝（静态结构 / 边界 / 查询流） | `#DAE8FC` | `#2A6BB0` | 割点/边界集合、持久化标签行、查询流与命中列 |
| 语义色 B：草绿（动态更新 / 计算流） | `#DFF0D8` | `#3A7D32` | 增量更新输入、维护传播箭头、块消元矩阵 |
| 语义色 C：淡暖黄（瞬态结果，极少量） | `#FFF2CC` | `#B5811C` | 查询时临时恢复的数据行/中间结果（按需选用） |

- 若论文已有既定整套配色（例如淡米黄 `#F6E9D5` + 浅灰绿 `#DCE8D8` 配近黑 `#222222`），先保持全文统一；需要参考真实顶会版式时，可对照 [CTL (PVLDB'25)](https://www.vldb.org/pvldb/vol18/p3326-farhan.pdf)、[G2H (PVLDB'24)](https://www.vldb.org/pvldb/vol18/p770-li.pdf#page=7) 以及 [Nature 概念图指南](https://www.nature.com/documents/Nature_scientific_illustration_author_guide.pdf)。

## 4. 原生 LaTeX TikZ 模板与审阅流程

绘制与 ACM / PVLDB 正文字体无缝统一的架构或方法矢量图时，推荐用 `standalone` 文档单独维护，先导出高分辨率 PNG 给作者审核，定稿后再复制到论文 `figures/` 目录。

```latex
\documentclass[tikz,border=3pt]{standalone}
\usepackage[T1]{fontenc}
\usepackage{libertine}
\usepackage[libertine]{newtxmath}
\usepackage{amsmath,xcolor}
\usetikzlibrary{positioning,fit,backgrounds,arrows.meta,calc}

% PVLDB / SIGMOD 纯白底 + 细黑框 + 天蓝/草绿语义配色
\definecolor{ink}{HTML}{111111}
\definecolor{subtext}{HTML}{4D4D4D}
\definecolor{framegray}{HTML}{B8B8B8}
\definecolor{fillgray}{HTML}{F0F0F0}
\definecolor{skyfill}{HTML}{DAE8FC}
\definecolor{skyborder}{HTML}{2A6BB0}
\definecolor{sagefill}{HTML}{DFF0D8}
\definecolor{sageborder}{HTML}{3A7D32}
\definecolor{warmfill}{HTML}{FFF2CC}
\definecolor{warmborder}{HTML}{B5811C}
```

**单图预览与验收命令：**

```bash
pdflatex -interaction=nonstopmode -halt-on-error fig_overview.tex
pdftoppm -png -r 260 -singlefile fig_overview.pdf fig_overview
```

1. **视觉自检**：打开 `fig_overview.png` 逐框检查图元与文字是否重叠、箭头是否穿框或冗余、左右留白是否对称、最细小字缩放到双栏宽度后是否仍清晰。
2. **先审后并**：把单图 PNG 交给作者确认后再拷贝 PDF 进正文目录并编译整篇论文。

## 5. 教科书 / 数学推导风（黑红蓝语义配色与 Matplotlib 规范）

适合**图论/网络流演变、残量图与增广路、线性/整数/凸优化几何（可行域、割平面、对偶支撑线、间隙反例）以及组会/课程推导配图**。核心思路是 **80% 纯白留白 + 墨黑主干 + 蓝/红严格二元对比**，零彩色大底框、零重阴影，让读者一眼聚焦关键数学结构。

### 5.1 黑红蓝语义配色表

| 语义角色 | 主色 / 线条 (HEX) | 浅底填充 (HEX) | 典型用途 |
|---|---|---|---|
| 主结构 / 坐标轴 / 常规边 / 标题 | `#111827`（墨黑） | `#FFFFFF`（纯白） | 节点圆框、坐标轴、未改动有向边、主标题与公式主干 |
| 语义色 A：学术蓝（原始 / 正向 / 松弛） | `#1D4ED8` | `#EFF6FF` | 原问题曲线与可行域、顺向流/常规更新边、LP 松弛解、定义概念 |
| 语义色 B：深砖红（对偶 / 冲突 / 关键结论） | `#B91C1C` | `#FEF2F2` | 割边/最小割、增广路、反向反悔边、瓶颈/对偶间隙、最优解星标与关键不等号 |
| 辅助语义色：森林绿（第 3 角色，按需） | `#15803D` | `#ECFDF5` | 可达集 $S$、合法整数解/凸包、Slater 内点、空边映射（仅在蓝/红不够区分时引入） |
| 弱化上下文（背景边 / 辅助线） | `#6B7280` / `#9CA3AF` | `#F3F4F6` | 非增广路残量边、参考虚线、未激活约束或已淘汰状态 |

> 若对比谱系图确需第 4 过渡类别（如 MILP 离散分支节点），可克制引入琥珀 `#B45309`（浅底 `#FFFBEB`）；单张推导图彩色种类不超过 3 种。

### 5.2 算法与数学推导绘图的 4 条硬规则

1. **节点全程具名，坐标跨图固定**：同一算法跨多张图或多子图演示时，所有中间顶点统一标斜体符号（如 $s, a, b, c, d, t$）并沿用同一套坐标布局，严禁匿名空圆。
2. **状态演变必须“前后并排 + 同色映射”**：展示状态变化（如原流 $f$ → 残量图 $G_f$、增广路 $P$ → 新流 $f'$、LP 松弛 → 整数规划）时左右并排；挑 2–3 条代表边在左右两图用同色加粗一一对应，并在更新后的图上直接标出改动量（如 `+5`、`−5`、`10/10`），让读者无需回翻前图。
3. **颜色 + 线型 + 线宽三重编码**：正向边与主曲线用实线 `-`（常规 `1.4–1.6pt`，焦点 `2.4–3.0pt`）；反向反悔边、割线、目标等值线与支撑切线用虚线 `--`；非焦点背景边退为浅灰细线（`#9CA3AF`，`1.2pt`），保证黑白打印或投影下仍可分辨。
4. **坐标图极简去噪**：纯白底、隐藏上/右边框（`spines["top"/"right"].set_visible(False)`）、无框图例（`frameon=False`），把关键顶点坐标与结论直接标在曲线或拐点旁，避免把长说明堆进图例。

### 5.3 Python / Matplotlib 300 DPI 可复用骨架

```python
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
from matplotlib.patches import Circle, FancyArrowPatch

# 英文论文可用 ["Arial", "Helvetica", "DejaVu Sans"]；中文报告追加中文字体回退
plt.rcParams["font.sans-serif"] = ["Microsoft YaHei", "PingFang SC", "DejaVu Sans"]
plt.rcParams["axes.unicode_minus"] = False
plt.rcParams["mathtext.fontset"] = "cm"

INK, BLUE, RED = "#111827", "#1D4ED8", "#B91C1C"
GREEN, GRAY, LIGHT_GRAY = "#15803D", "#6B7280", "#9CA3AF"
BLUE_BG, RED_BG, GREEN_BG = "#EFF6FF", "#FEF2F2", "#ECFDF5"

def draw_arrow(ax, p1, p2, shrinkA=16, shrinkB=16, color=INK, lw=1.6, ls="-",
               rad=0.0, mutation_scale=14, zorder=3):
    ax.add_patch(FancyArrowPatch(
        p1, p2, connectionstyle=f"arc3,rad={rad}", arrowstyle="-|>",
        shrinkA=shrinkA, shrinkB=shrinkB, color=color, linewidth=lw,
        linestyle=ls, mutation_scale=mutation_scale, zorder=zorder,
    ))

def draw_node(ax, pos, label="", r=0.16, fc="#FFFFFF", ec=INK, lw=1.6,
              fontsize=13, text_color=INK, italic=True, zorder=5):
    ax.add_patch(Circle(pos, r, facecolor=fc, edgecolor=ec, linewidth=lw, zorder=zorder))
    if label:
        ax.text(pos[0], pos[1], label, ha="center", va="center",
                fontsize=fontsize, color=text_color,
                fontstyle="italic" if italic else "normal",
                fontfamily="DejaVu Serif" if italic else "sans-serif",
                fontweight="normal" if italic else "bold", zorder=zorder + 1)

def style_axes(ax):
    ax.set_facecolor("white")
    ax.spines["top"].set_visible(False)
    ax.spines["right"].set_visible(False)
    ax.spines["left"].set_color(INK)
    ax.spines["bottom"].set_color(INK)
```

导出单图审阅时统一白底高分辨率 PNG（`dpi=300, facecolor="white"`），并同步导出矢量 PDF/SVG 供论文排版：

```python
fig.tight_layout(pad=0.2)
fig.savefig("fig_derivation.png", dpi=300, facecolor="white")
fig.savefig("fig_derivation.pdf", facecolor="white")
```

### 5.4 Matplotlib 常见避坑清单

- **mathtext 语法与字体缺字**：Matplotlib 内置 mathtext 写 `\leq` / `\geq`（不要写 `\le` / `\ge`，否则会报解析错误）；下标统一用 `$x_1$`，不要直接写 Unicode 下标（`₁, ₂`）或特殊叉号（`✕`），避免中文字体缺字显示成方块。
- **双向弯箭弧度方向**：`arc3,rad=±0.15` 的弯曲侧随 `p1 -> p2` 方向翻转（从左向右时 `rad < 0` 向上拱，从右向左时相反）；绘制正/反双向残量边后务必打开导出的 PNG 目视核对，确认弧线与文字标签贴在同一侧且不交叉。
- **圆心留白与防裁切**：有向边接入圆形节点时按节点半径设置 `shrinkA`/`shrinkB`（典型 `15–17pt`），防止箭头尖端刺入圆框；保存前显式设定 `xlim`/`ylim` 留白再 `tight_layout`，防止外侧标签被切边。

## 6. 可编辑草稿与格式规范

使用 Excalidraw 时，将节点、文字和连接保留为可编辑图元；导出 SVG/PDF 时核对字体替代、公式下标与分面对齐。通用字体与矢量规格可参考 [Nature 图稿规格](https://research-figure-guide.nature.com/figures/preparing-figures-our-specifications/) 和 [IEEE 图表指南](https://proceedingsoftheieee.ieee.org/resources/guidelines-for-figures-and-tables/)。
