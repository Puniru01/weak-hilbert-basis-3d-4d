# The weak Hilbert basis conjecture in dimensions three and four

**三维与四维的弱 Hilbert 基猜想** · Puniru · 研究预印稿 v1.0 · 2026-12-22

[英文论文 PDF](paper.pdf) · [LaTeX 源码](paper.tex) · [核验与来源](verification/README.md) · [引用信息](CITATION.cff)

后续研究 · [五维弱 Hilbert 基猜想与非整数取等分类 · Dimension five, v1.0](https://github.com/Puniru01/weak-hilbert-basis-higher-dimensions/tree/v1.0)

## 主要结论

设 U 是有 d 列的满列秩整矩阵，行向量记为 u₁, …, uₘ。取锥 Ux ≥ 0 中非零、不能写成两个非零整点之和的整点 h。当 d = 3 或 4 时，对任意实数行向量 c，都有以下界。

> **三维**　|ch| ≤ max |det(c, uᵢ, uⱼ)|，其中 i < j。
>
> **四维**　|ch| ≤ max |det(c, uᵢ, uⱼ, uₖ)|，其中 i < j < k。

行列式的各行按括号内的次序排列，最大值取遍满足条件的行下标。矩阵的行数没有上限，允许冗余约束和低维锥。取单位矩阵及一个坐标方向即可达到等号。几何上，h 落在所有带正负号的余子式向量的凸包里。三维时这些向量就是行向量的叉积。

[第 2 节](paper.pdf#page=2)选取三个平面整数方向，用不可分解性限制取整误差。[第 3 节](paper.pdf#page=3)先用体积估计找到一个短整数方向，再消去一个坐标，处理两组相互约束的余数。

## 与前人工作的关系

[Henk、Kuhlmann 和 Weismantel，第 10–12 页](https://arxiv.org/pdf/2110.02893v1#page=10)提出弱猜想。对原猜想中的对偶锥整数方向，将测试行乘以正整数再取极限即可消去不含该行的子式。本文定理直接适用于任意实方向。

[Kuhlmann 与 Xu，第 4 页和附录 A](https://arxiv.org/pdf/2611.14052v1#page=4)给出了强版本的反例。强版本使用锥内的归一化极射线，本文凸包中的向量可以位于锥外。该文标准型的等式条数和这里的环境维数是不同参数。本文只讨论三维与四维的弱猜想。

## 验证和编译

证明不依赖计算机枚举。数学推导、内部复核、文献核对和写作使用了 AI 辅助。本文尚未经过外部同行评审或 Lean 形式化，未作全球优先权断言。欢迎在 Issues 提交勘误或补充文献。

参考文献内置于源码。在仓库根目录运行

```sh
pdflatex -no-shell-escape -halt-on-error paper.tex
pdflatex -no-shell-escape -halt-on-error paper.tex
```

## English summary

Theorem 1 proves the weak Hilbert basis conjecture in ambient dimensions three and four. It places every indecomposable integer point in the convex hull of the signed cofactor vectors of the defining rows. The proof uses three planar directions and a simultaneous rounding lemma. The result allows an arbitrary real testing row and any number of constraints. This AI-assisted preprint has not been externally peer reviewed or formally verified.
