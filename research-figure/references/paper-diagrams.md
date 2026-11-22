# 论文方法示意图

## 用结构承载解释

- 对算法图先选一个能逐项核对的小例子。把输入画成实际参与运算的图、表或序列，在关键步骤旁直接标出状态或数值。
- 无向关系用线，有方向的运算或数据依赖用箭头。同一符号在各分面保持读法一致。若只用到矩阵的一个条目，可以单独画出它并标明索引。
- 空间相邻的区域用轮廓或虚线框区分。图注按分面的顺序交代发生了什么，以及读者应如何比较结果。

## 低饱和配色示例

对白底算法图，可用近黑色 `#222222` 画结构线和文字，再选淡米黄 `#F6E9D5` 与浅灰绿 `#DCE8D8` 填关键节点或条目。例如用淡米黄表示保存的中间状态，用灰绿表示后续计算采用的结果。若同一个结果在后续分面再次出现，可沿用灰绿。用标签、线粗或轮廓保留灰度下的信息。

有指定配色或已有论文图稿时，先沿用作者的整套图稿风格。学习参考图时，观察颜色分别落在区域、节点、单元格还是数据流上。可参考 G2H 论文图 5–6 中节点角色与子图的用色，以及 Nature 对概念图视觉层次的说明。 [G2H 原文](https://www.vldb.org/pvldb/vol18/p770-li.pdf#page=7) · [Nature 概念图指南](https://www.nature.com/documents/Nature_scientific_illustration_author_guide.pdf)

## 可编辑图稿

使用 Excalidraw 时，将节点、文字和连接保留为可编辑图元。导出版若使用不同字体或借助 SVG 文本样式排公式，核对原稿与导出版的符号和分面。排版前按实际栏宽检查文字。通用字体与矢量交付可参考 [Nature 图稿规格](https://research-figure-guide.nature.com/figures/preparing-figures-our-specifications/) 和 [IEEE 图表指南](https://proceedingsoftheieee.ieee.org/resources/guidelines-for-figures-and-tables/)。
