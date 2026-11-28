# 论文架构图与方法示意图指南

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

## 5. 可编辑草稿与格式规范

使用 Excalidraw 时，将节点、文字和连接保留为可编辑图元；导出 SVG/PDF 时核对字体替代、公式下标与分面对齐。通用字体与矢量规格可参考 [Nature 图稿规格](https://research-figure-guide.nature.com/figures/preparing-figures-our-specifications/) 和 [IEEE 图表指南](https://proceedingsoftheieee.ieee.org/resources/guidelines-for-figures-and-tables/)。
