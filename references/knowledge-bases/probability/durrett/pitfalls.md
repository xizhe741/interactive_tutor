# Durrett《Probability: Theory and Examples》常见误区

---

## 误区 1：σ-代数只需对有限并封闭

### 错误理解

"σ-代数对补和并封闭就够了，为什么要可列并？"

### 正确理解

**可列可加性是概率论的灵魂**。

- 有限可加性不足以保证极限运算的良好性质
- 例如：$A_n \uparrow A$ 时，我们需要 $P(A_n) \uparrow P(A)$（测度的下连续性）
- 这依赖于可列可加性

### 反例

Banach-Tarski 悖论的本质：某些集合不能被赋予一致的测度。
$\mathbb{R}$ 上 Lebesgue 不可测集的存在性依赖选择公理。

---

## 误区 2：独立 = 不相关

### 错误理解

"$E(XY) = EX \cdot EY$ 就是独立"

### 正确理解

- **不相关**：$\text{Cov}(X, Y) = 0$，即 $E(XY) = EX \cdot EY$
- **独立**：对所有 Borel 集 $A, B$，$P(X \in A, Y \in B) = P(X \in A)P(Y \in B)$

独立 $\Rightarrow$ 不相关，但反之不成立。

### 反例

设 $X \sim \text{Uniform}(-1, 1)$，$Y = X^2$。

- $EX = 0$，$EY = E(X^2) = 1/3$
- $E(XY) = E(X^3) = 0$
- 所以 $E(XY) = EX \cdot EY$

但 $X$ 和 $Y$ 显然不独立：知道 $X$ 完全确定 $Y$。

---

## 误区 3：a.s. 收敛等价于逐点收敛

### 错误理解

"$X_n \to X$ a.s. 就是对几乎所有 $\omega$，$X_n(\omega) \to X(\omega)$"

### 正确理解

这个理解是**正确的**，但常见的错误是：

1. 忽略"几乎所有"中的零测集可能依赖于收敛的方式
2. 混淆 a.s. 收敛与依概率收敛

### 关键区分

- **a.s. 收敛**：$P(\{\omega : X_n(\omega) \to X(\omega)\}) = 1$
- **依概率收敛**：$\forall \varepsilon > 0$，$P(|X_n - X| > \varepsilon) \to 0$

**蕴涵关系**：a.s. $\Rightarrow$ P，但反之不成立。

### 反例（P 收敛但非 a.s.）

在 $[0, 1]$ 上取 Lebesgue 测度。
令 $X_n = \mathbf{1}_{I_n}$，其中 $\{I_n\}$ 是长度趋于 0 但周期性覆盖 $[0, 1]$ 的区间。
则 $X_n \to 0$ 依概率，但对任何 $\omega$，$X_n(\omega)$ 不收敛。

---

## 误区 4：强大数律不需要 $E|X| < \infty$

### 错误理解

"只要 $X_i$ i.i.d.，$S_n/n$ 就应该收敛到某个值"

### 正确理解

$E|X| < \infty$ 是**必要且充分**的：

**Thm**：设 $X_1, X_2, \ldots$ i.i.d.
$$\frac{S_n}{n} \to c \text{ a.s. for some } c \in \mathbb{R} \quad \Leftrightarrow \quad E|X_1| < \infty$$
此时 $c = EX_1$。

### 反例

设 $X_i$ i.i.d. Cauchy 分布。则 $E|X_1| = \infty$，且 $S_n/n$ 不收敛。
事实上，$S_n/n$ 与 $X_1$ 同分布（Cauchy 的稳定性）。

---

## 误区 5：特征函数是实值函数

### 错误理解

"$\varphi(t) = E[\cos(tX)]$，忽略虚部"

### 正确理解

$$\varphi(t) = E[e^{itX}] = E[\cos(tX)] + i E[\sin(tX)]$$

特征函数一般是**复值**的，只有当 $X$ 关于原点对称时才是实值。

### 重要性质

- $\varphi(0) = 1$
- $|\varphi(t)| \leq 1$
- $\varphi(-t) = \overline{\varphi(t)}$
- $\varphi$ 一致连续

---

## 误区 6：弱收敛意味着分布函数逐点收敛

### 错误理解

"$X_n \Rightarrow X$ 意味着 $F_n(x) \to F(x)$ 对所有 $x$"

### 正确理解

只在 $F$ 的**连续点**处收敛。

### 反例

$X_n = 1/n$（退化分布），$X = 0$。

- $F_n(x) = \mathbf{1}_{x \geq 1/n}$
- $F(x) = \mathbf{1}_{x \geq 0}$
- 在 $x = 0$：$F_n(0) = 0$ 但 $F(0) = 1$

$x = 0$ 是 $F$ 的不连续点，所以不要求 $F_n(0) \to F(0)$。

---

## 误区 7：条件期望 $E(X|\mathcal{G})$ 是一个数

### 错误理解

"$E(X|Y)$ 是当 $Y$ 固定时 $X$ 的期望"

### 正确理解

$E(X|\mathcal{G})$ 是一个**随机变量**（$\mathcal{G}$-可测函数）。

"$E(X|Y = y)$" 是函数 $h(y)$ 使得 $E(X|Y) = h(Y)$，
但 $E(X|Y)$ 本身是 $Y$ 的函数，仍然是随机的。

### 定义回顾

$Y = E(X|\mathcal{G})$ 满足：
1. $Y \in \mathcal{G}$
2. $\int_A Y \, dP = \int_A X \, dP$，$\forall A \in \mathcal{G}$

---

## 误区 8：鞅 $\Rightarrow$ 期望守恒

### 错误理解

"若 $\{X_n\}$ 是鞅，则 $EX_n = EX_0$ 对所有 $n$"

### 正确理解

这对**有限** $n$ 是正确的（由鞅定义直接得到）。

但对**停时** $N$，$EX_N = EX_0$ 需要额外条件（可选停止定理）。

### 反例

简单随机游走 $S_n$，$T = \inf\{n : S_n = 1\}$。

- $S_n$ 是鞅
- $ES_0 = 0$
- $ES_T = 1 \neq 0$

问题在于 $T$ 可能是无穷，且 $E[S_n \mathbf{1}_{T > n}] \not\to 0$。

---

## 误区 9：上鞅是"递增"的

### 错误理解

"上鞅的值倾向于增加"

### 正确理解

术语容易混淆。正确的是：

- **上鞅 (supermartingale)**：$E(X_{n+1}|\mathcal{F}_n) \leq X_n$（期望**递减**）
- **下鞅 (submartingale)**：$E(X_{n+1}|\mathcal{F}_n) \geq X_n$（期望**递增**）

助记：上鞅是"向下"的趋势，类比"上界"对应最小值。

---

## 误区 10：马尔可夫链的常返性与初始分布有关

### 错误理解

"从不同初始状态出发，常返性可能不同"

### 正确理解

常返性是**状态**的性质，不依赖初始分布。

若状态空间不可约，则所有状态同时常返或同时暂态。

### 分类

- **常返**：$P_i(T_i < \infty) = 1$，等价于 $\sum_n p^n(i, i) = \infty$
- **正常返**：$E_i[T_i] < \infty$
- **零常返**：$E_i[T_i] = \infty$

---

## 误区 11：平稳分布总存在

### 错误理解

"每个马尔可夫链都有平稳分布"

### 正确理解

- 不可约常返链有平稳**测度**（可能是无穷测度）
- **正常返**才能归一化为概率测度
- 暂态链可能没有平稳测度

### 例子

$\mathbb{Z}$ 上的简单随机游走：常返但零常返，平稳测度是计数测度（不能归一化）。

$\mathbb{Z}^3$ 上的简单随机游走：暂态。

---

## 误区 12：布朗运动处处可微

### 错误理解

"布朗运动轨道连续所以应该可微"

### 正确理解

布朗运动轨道**处处连续但处处不可微**（a.s.）。

### 直观理解

增量 $B_{t+h} - B_t \sim N(0, h)$，所以
$$\frac{B_{t+h} - B_t}{h} \sim N(0, 1/h)$$
当 $h \to 0$ 时方差趋于无穷，导数不存在。

### 相关结果

- 轨道的 Hölder 指数：对 $\alpha < 1/2$，轨道 a.s. $\alpha$-Hölder 连续
- 轨道的变差：有限区间上二次变差为 $t$，一次变差为 $\infty$

---

## 误区 13：CLT 的收敛速度总是 $O(1/\sqrt{n})$

### 错误理解

"CLT 说 $S_n/\sqrt{n}$ 收敛到正态，速度是 $1/\sqrt{n}$"

### 正确理解

Berry-Esseen 给出的是**分布函数**的一致逼近速度，需要三阶矩存在。

$$\sup_x |P(S_n/\sigma\sqrt{n} \leq x) - \Phi(x)| \leq \frac{CE|X|^3}{\sigma^3 \sqrt{n}}$$

- 只有二阶矩时，速度可能更慢
- 对某些具体问题，速度可能更快

---

## 误区 14：Borel-Cantelli 第二引理对任意事件成立

### 错误理解

"$\sum P(A_n) = \infty$ 就能推出 $P(A_n \text{ i.o.}) = 1$"

### 正确理解

第二引理需要**独立性**假设。

### 反例

取 $A_n = A$ 对所有 $n$，其中 $P(A) = 1/2$。
则 $\sum P(A_n) = \infty$，但 $P(A_n \text{ i.o.}) = P(A) = 1/2 \neq 1$。

### 更弱条件

Kochen-Stone 引理：若 $\sum P(A_n) = \infty$ 且
$$\sum_{m \neq n} P(A_m \cap A_n) = O\left(\left(\sum_n P(A_n)\right)^2\right)$$
则 $P(A_n \text{ i.o.}) = 1$。

---

## 误区 15：鞅收敛定理的条件是 $\sup_n E|X_n| < \infty$

### 错误理解

"只要期望有界，鞅就收敛"

### 正确理解

**上鞅**收敛定理的条件是 $\sup_n EX_n^+ < \infty$（正部有界）。

对**鞅**，$\sup_n E|X_n| < \infty$ 确实足够。

但 $L^1$ 收敛需要更强条件（一致可积）。

### 区分

- a.s. 收敛：$\sup_n E|X_n| < \infty$
- $L^1$ 收敛：一致可积（或 Doob 闭合条件）
- $L^p$ 收敛（$p > 1$）：$\sup_n E|X_n|^p < \infty$
