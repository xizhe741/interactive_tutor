# Durrett《Probability: Theory and Examples》概念知识库

本文档提供测度论概率论核心概念的定义、源流和典范例子。基于 Durrett 第五版。

---

## 目录

1. [概率空间](#概率空间)
2. [σ-代数与可测空间](#σ-代数与可测空间)
3. [测度的基本性质](#测度的基本性质)
4. [随机变量](#随机变量)
5. [期望与积分](#期望与积分)
6. [独立性](#独立性)
7. [大数律](#大数律)
8. [特征函数](#特征函数)
9. [弱收敛](#弱收敛)
10. [中心极限定理](#中心极限定理)
11. [条件期望](#条件期望)
12. [鞅](#鞅)
13. [鞅收敛定理](#鞅收敛定理)
14. [停时与可选停止定理](#停时与可选停止定理)
15. [马尔可夫链](#马尔可夫链)
16. [遍历定理](#遍历定理)
17. [布朗运动](#布朗运动)

---

## 概率空间

### 定义

概率空间是三元组 $(\Omega, \mathcal{F}, P)$，其中：
- $\Omega$：样本空间（outcomes 的集合）
- $\mathcal{F}$：事件的 σ-代数
- $P: \mathcal{F} \to [0,1]$：概率测度，满足 $P(\Omega) = 1$

### 源流

```
【问题背景】
早期概率论基于组合学和直观，缺乏严格的数学基础。
Bertrand 悖论等反例暴露了"等可能性"概念的模糊性。

【历史演化】
- Borel (1909)：引入可测集的概念
- Kolmogorov (1933)：《概率论基础》奠定公理化体系
- 将概率论建立在测度论基础上

【当前形态】
概率空间公理：
1. P(A) ≥ 0
2. P(Ω) = 1
3. 若 {Aᵢ} 两两不交，则 P(∪ᵢAᵢ) = ∑ᵢP(Aᵢ)（可列可加性）

【深层原因】
可列可加性而非有限可加性是关键。
它确保了极限运算的良好性质，使分析工具可用。
```

### 例子

**例子 1（离散概率空间）**：$\Omega$ 可数，$\mathcal{F} = 2^\Omega$，$P(A) = \sum_{\omega \in A} p(\omega)$

**例子 2（Lebesgue 测度）**：$\Omega = \mathbb{R}$，$\mathcal{F} = \mathcal{B}(\mathbb{R})$，由 Stieltjes 测度函数 $F(x) = x$ 定义

---

## σ-代数与可测空间

### 定义

集合 $\mathcal{F} \subseteq 2^\Omega$ 是 **σ-代数**（或 σ-域），当且仅当：
1. $A \in \mathcal{F} \Rightarrow A^c \in \mathcal{F}$
2. $\{A_i\}_{i \geq 1} \subseteq \mathcal{F} \Rightarrow \bigcup_i A_i \in \mathcal{F}$

$(\Omega, \mathcal{F})$ 称为**可测空间**。

### 源流

```
【核心构造】
给定集合族 A，存在最小的包含 A 的 σ-代数，记为 σ(A)。

【Borel σ-代数】
R^d 上的 Borel 集 B^d 是包含所有开集的最小 σ-代数。
等价地，它由形如 (a₁,b₁] × ··· × (aₐ,bₐ] 的半开矩形生成。

【π-λ 定理】
若 P 是 π-系统（对交封闭），L 是 λ-系统且 P ⊆ L，则 σ(P) ⊆ L。
这是证明独立性等结果的关键工具。
```

### 半代数与代数

**半代数** $\mathcal{S}$：对交封闭，且补集是 $\mathcal{S}$ 中有限不交并

**代数**（或域）$\mathcal{A}$：对补和有限并封闭

**关系**：半代数生成代数，代数生成 σ-代数

---

## 测度的基本性质

### 定义

测度 $\mu: \mathcal{F} \to [0, \infty]$ 满足：
1. $\mu(A) \geq \mu(\emptyset) = 0$
2. 可列可加性：若 $\{A_i\}$ 两两不交，则 $\mu(\bigcup_i A_i) = \sum_i \mu(A_i)$

### 基本性质

**Thm 1.1.1**：设 $\mu$ 是 $(\Omega, \mathcal{F})$ 上的测度：

1. **单调性**：$A \subseteq B \Rightarrow \mu(A) \leq \mu(B)$

2. **次可加性**：$A \subseteq \bigcup_{m=1}^\infty A_m \Rightarrow \mu(A) \leq \sum_{m=1}^\infty \mu(A_m)$

3. **下连续性**：$A_i \uparrow A \Rightarrow \mu(A_i) \uparrow \mu(A)$

4. **上连续性**：$A_i \downarrow A$ 且 $\mu(A_1) < \infty \Rightarrow \mu(A_i) \downarrow \mu(A)$

### Stieltjes 测度函数

**Thm 1.1.4**：设 $F: \mathbb{R} \to \mathbb{R}$ 非降且右连续。则存在唯一测度 $\mu$ 使得
$$\mu((a, b]) = F(b) - F(a)$$

当 $F(x) = x$ 时，$\mu$ 是 **Lebesgue 测度**。

---

## 随机变量

### 定义

设 $(\Omega, \mathcal{F})$ 和 $(S, \mathcal{S})$ 是可测空间。函数 $X: \Omega \to S$ 是**随机变量**（或可测函数），当且仅当
$$X^{-1}(B) \in \mathcal{F}, \quad \forall B \in \mathcal{S}$$

### 源流

```
【等价条件】
对于实值随机变量 X: Ω → R，以下等价：
- {X ≤ x} ∈ F 对所有 x ∈ R
- {X < x} ∈ F 对所有 x ∈ R
- {X ∈ B} ∈ F 对所有 B ∈ B(R)

【σ(X) 的含义】
σ(X) = {X⁻¹(B) : B ∈ B} 是 X 生成的 σ-代数。
直观上，σ(X) 包含了"知道 X 的值"能告诉我们的所有信息。
```

### 分布函数

$X$ 的**分布函数**：$F(x) = P(X \leq x)$

$X$ 的**分布**（或法则）：$\mu = P \circ X^{-1}$，即 $\mu(B) = P(X \in B)$

---

## 期望与积分

### 定义

对简单函数 $\phi = \sum_{i=1}^n a_i \mathbf{1}_{A_i}$：
$$\int \phi \, dP = \sum_{i=1}^n a_i P(A_i)$$

对非负可测函数 $f$：
$$\int f \, dP = \sup\left\{\int \phi \, dP : 0 \leq \phi \leq f, \phi \text{ 简单}\right\}$$

对一般可测函数 $f = f^+ - f^-$：若 $\int f^+ dP$ 或 $\int f^- dP$ 有限，则
$$\int f \, dP = \int f^+ dP - \int f^- dP$$

### 收敛定理

**单调收敛定理**：若 $f_n \geq 0$，$f_n \uparrow f$，则 $\int f_n \uparrow \int f$

**Fatou 引理**：若 $f_n \geq 0$，则 $\int \liminf f_n \leq \liminf \int f_n$

**控制收敛定理**：若 $f_n \to f$ a.s.，$|f_n| \leq g$，$\int g < \infty$，则 $\int f_n \to \int f$

### 期望

$X$ 的**期望**：$EX = \int X \, dP$

**变量替换**：若 $X$ 有分布 $\mu$，则 $Eg(X) = \int g \, d\mu$

---

## 独立性

### 定义

事件 $A, B$ **独立**：$P(A \cap B) = P(A)P(B)$

σ-代数 $\mathcal{F}_1, \ldots, \mathcal{F}_n$ **独立**：
$$P\left(\bigcap_{i=1}^n A_i\right) = \prod_{i=1}^n P(A_i), \quad \forall A_i \in \mathcal{F}_i$$

随机变量 $X_1, \ldots, X_n$ **独立**：$\sigma(X_1), \ldots, \sigma(X_n)$ 独立

### 源流

```
【关键定理 (Thm 2.1.7)】
若 A₁, ..., Aₙ 独立且每个 Aᵢ 是 π-系统，则 σ(A₁), ..., σ(Aₙ) 独立。

【证明工具】
π-λ 定理：固定其他集合，证明满足独立性的集合构成 λ-系统。

【应用】
只需检验 P(X₁ ≤ x₁, ..., Xₙ ≤ xₙ) = ∏ᵢ P(Xᵢ ≤ xᵢ)
即分布函数的乘积形式。
```

### 独立随机变量的性质

**Thm 2.1.12**：若 $X, Y$ 独立，则
$$E[f(X)g(Y)] = Ef(X) \cdot Eg(Y)$$
（前提：$f, g \geq 0$ 或 $E|f(X)|, E|g(Y)| < \infty$）

**卷积公式**：若 $X, Y$ 独立，$X$ 有分布函数 $F$，$Y$ 有分布函数 $G$，则
$$P(X + Y \leq z) = \int F(z - y) \, dG(y) = (F * G)(z)$$

---

## 大数律

### 弱大数律

**Thm (L² 弱大数律)**：设 $X_1, X_2, \ldots$ 两两不相关，$EX_i = \mu$，$\text{Var}(X_i) \leq C$。则
$$\frac{S_n}{n} \xrightarrow{P} \mu$$
其中 $S_n = X_1 + \cdots + X_n$。

### 强大数律

**Thm 2.4.1 (Kolmogorov 强大数律)**：设 $X_1, X_2, \ldots$ i.i.d.，$E|X_1| < \infty$，$EX_1 = \mu$。则
$$\frac{S_n}{n} \xrightarrow{a.s.} \mu$$

### 源流

```
【弱大数律的证明】
使用 Chebyshev 不等式：P(|X - μ| ≥ ε) ≤ Var(X)/ε²
应用于 Sₙ/n，利用方差的可加性。

【强大数律的证明】
关键步骤：
1. 截断：X̃ᵢ = Xᵢ𝟙(|Xᵢ| ≤ i)
2. Kronecker 引理：若 ∑aₙ 收敛，bₙ ↑ ∞，则 (1/bₙ)∑ₖ₌₁ⁿ aₖbₖ → 0
3. 证明 ∑ X̃ₙ/n 收敛（用四阶矩或 Kolmogorov 不等式）
```

### Borel-Cantelli 引理

**第一 Borel-Cantelli**：若 $\sum P(A_n) < \infty$，则 $P(A_n \text{ i.o.}) = 0$

**第二 Borel-Cantelli**：若 $\{A_n\}$ 独立且 $\sum P(A_n) = \infty$，则 $P(A_n \text{ i.o.}) = 1$

---

## 特征函数

### 定义

随机变量 $X$ 的**特征函数**：
$$\varphi(t) = E[e^{itX}] = E[\cos(tX)] + iE[\sin(tX)]$$

### 基本性质

1. $\varphi(0) = 1$，$|\varphi(t)| \leq 1$
2. $\varphi(-t) = \overline{\varphi(t)}$
3. $\varphi$ 一致连续
4. 特征函数唯一确定分布

### 反演公式

**Thm 3.3.4**：设 $\varphi$ 是分布函数 $F$ 的特征函数。若 $a < b$ 都是 $F$ 的连续点，则
$$F(b) - F(a) = \lim_{T \to \infty} \frac{1}{2\pi} \int_{-T}^{T} \frac{e^{-ita} - e^{-itb}}{it} \varphi(t) \, dt$$

### 矩与导数

若 $E|X|^n < \infty$，则 $\varphi^{(k)}(0) = i^k EX^k$ 对 $k \leq n$ 成立。

---

## 弱收敛

### 定义

分布函数列 $\{F_n\}$ **弱收敛**到 $F$（记 $F_n \Rightarrow F$）：
$$F_n(x) \to F(x), \quad \forall x \text{ 是 } F \text{ 的连续点}$$

### 等价刻画

**Thm 3.2.9**：$X_n \Rightarrow X_\infty$ 当且仅当对所有有界连续函数 $g$：
$$Eg(X_n) \to Eg(X_\infty)$$

**Thm 3.2.8 (Skorokhod 表示)**：若 $F_n \Rightarrow F$，则存在 $Y_n$ 有分布 $F_n$ 使得 $Y_n \to Y_\infty$ a.s.

### 连续映射定理

**Thm 3.2.10**：设 $g$ 可测，$D_g = \{x : g \text{ 在 } x \text{ 不连续}\}$。若 $X_n \Rightarrow X_\infty$ 且 $P(X_\infty \in D_g) = 0$，则
$$g(X_n) \Rightarrow g(X_\infty)$$

---

## 中心极限定理

### 经典形式

**Thm 3.4.1**：设 $X_1, X_2, \ldots$ i.i.d.，$EX_i = \mu$，$\text{Var}(X_i) = \sigma^2 \in (0, \infty)$。则
$$\frac{S_n - n\mu}{\sigma\sqrt{n}} \Rightarrow N(0, 1)$$

### 源流

```
【证明方法】
使用特征函数。设 EX = 0，Var(X) = 1。
φ(t) = 1 - t²/2 + o(t²)

则 Sₙ/√n 的特征函数为 [φ(t/√n)]ⁿ
取对数：n log φ(t/√n) = n log(1 - t²/(2n) + o(1/n))
                      → -t²/2

故 [φ(t/√n)]ⁿ → e^{-t²/2}，这是 N(0,1) 的特征函数。

【Lindeberg-Feller 条件】
对于三角阵列 {Xₙ,ₖ}，中心极限定理成立当且仅当：
1. max_k Var(Xₙ,ₖ)/sₙ² → 0
2. Lindeberg 条件：对所有 ε > 0，
   (1/sₙ²) ∑ₖ E[Xₙ,ₖ² 𝟙(|Xₙ,ₖ| > εsₙ)] → 0
```

### Berry-Esseen 定理

若 $E|X|^3 < \infty$，则
$$\sup_x |P(S_n/\sigma\sqrt{n} \leq x) - \Phi(x)| \leq \frac{CE|X|^3}{\sigma^3 \sqrt{n}}$$
其中 $C \leq 0.4748$。

---

## 条件期望

### 定义

设 $X \in L^1$，$\mathcal{G} \subseteq \mathcal{F}$ 是子 σ-代数。$E(X|\mathcal{G})$ 是满足以下条件的随机变量 $Y$：
1. $Y \in \mathcal{G}$（$\mathcal{G}$-可测）
2. $\int_A X \, dP = \int_A Y \, dP$，$\forall A \in \mathcal{G}$

### 存在性与唯一性

**存在性**：由 Radon-Nikodym 定理保证。

**唯一性**：a.s. 意义下唯一。

### 基本性质

1. **线性**：$E(aX + Y|\mathcal{G}) = aE(X|\mathcal{G}) + E(Y|\mathcal{G})$

2. **单调性**：$X \leq Y \Rightarrow E(X|\mathcal{G}) \leq E(Y|\mathcal{G})$

3. **塔性质**：若 $\mathcal{H} \subseteq \mathcal{G}$，则 $E(E(X|\mathcal{G})|\mathcal{H}) = E(X|\mathcal{H})$

4. **提取已知量**：若 $Y \in \mathcal{G}$，则 $E(XY|\mathcal{G}) = Y \cdot E(X|\mathcal{G})$

5. **独立性**：若 $X \perp \mathcal{G}$，则 $E(X|\mathcal{G}) = EX$

---

## 鞅

### 定义

设 $\{\mathcal{F}_n\}$ 是 filtration（$\mathcal{F}_1 \subseteq \mathcal{F}_2 \subseteq \cdots$）。

适应过程 $\{X_n\}$（即 $X_n \in \mathcal{F}_n$）是：
- **鞅**：若 $E|X_n| < \infty$ 且 $E(X_{n+1}|\mathcal{F}_n) = X_n$
- **上鞅**：若 $E(X_{n+1}|\mathcal{F}_n) \leq X_n$
- **下鞅**：若 $E(X_{n+1}|\mathcal{F}_n) \geq X_n$

### 源流

```
【直观理解】
鞅：公平赌博中的财富过程
上鞅：不利赌博（期望递减）
下鞅：有利赌博（期望递增）

【基本例子】
1. 随机游走：Sₙ = X₁ + ··· + Xₙ，其中 EXᵢ = 0
2. 乘积鞅：Mₙ = ∏ᵢ₌₁ⁿ Xᵢ，其中 EXᵢ = 1，Xᵢ 独立
3. Doob 鞅：Mₙ = E(X|Fₙ)
```

### Doob 分解

**Thm**：任何适应可积过程 $\{X_n\}$ 可唯一分解为
$$X_n = M_n + A_n$$
其中 $M_n$ 是鞅，$A_0 = 0$，$A_n$ 可预测（$A_n \in \mathcal{F}_{n-1}$）。

---

## 鞅收敛定理

### Doob 上穿不等式

**Thm 4.2.9**：设 $X_n$ 是上鞅。令 $U_n$ 为 $X_0, \ldots, X_n$ 上穿 $[a, b]$ 的次数。则
$$(b - a) EU_n \leq E(X_n - a)^-$$

### 鞅收敛定理

**Thm 4.2.11**：设 $X_n$ 是上鞅，$\sup_n E X_n^+ < \infty$。则 $X_n \to X_\infty$ a.s.，且 $E|X_\infty| < \infty$。

### 源流

```
【证明思路】
1. 若 liminf < limsup 在正测集上成立，
   则存在有理数 a < b 使得上穿 [a,b] 无穷多次的概率 > 0
2. 但上穿不等式给出 EU_∞ < ∞，故 U_∞ < ∞ a.s.
3. 矛盾，故 lim 存在 a.s.
```

### $L^p$ 收敛

**Thm 4.4.1**：设 $X_n$ 是鞅，$p > 1$，$\sup_n E|X_n|^p < \infty$。则 $X_n \to X_\infty$ a.s. 且在 $L^p$ 中。

**Doob 不等式**：
$$E\left[\max_{1 \leq k \leq n} |X_k|^p\right] \leq \left(\frac{p}{p-1}\right)^p E|X_n|^p$$

---

## 停时与可选停止定理

### 定义

$N: \Omega \to \{0, 1, 2, \ldots\} \cup \{\infty\}$ 是**停时**：若 $\{N \leq n\} \in \mathcal{F}_n$，$\forall n$

### 可选停止定理

**Thm 4.8.4**：设 $X_n$ 是鞅，$N$ 是停时。若以下之一成立：
1. $N$ 有界
2. $E|X_N| < \infty$ 且 $E(X_n \mathbf{1}_{N > n}) \to 0$
3. $EN < \infty$ 且存在 $c$ 使得 $|X_{n+1} - X_n| \leq c$

则 $EX_N = EX_0$。

### 应用：随机游走

设 $S_n = X_1 + \cdots + X_n$，$X_i$ i.i.d.，$EX_i = 0$，$\text{Var}(X_i) = \sigma^2$。

令 $T_a = \inf\{n : S_n \geq a\}$。

若 $X_i$ 有界，则 $ET_a < \infty$（当 $a > 0$），且 $ES_{T_a} = 0$ 给出 $P(S_{T_a} = a)$ 的信息。

---

## 马尔可夫链

### 定义

$\{X_n\}$ 是状态空间 $S$ 上的**马尔可夫链**：
$$P(X_{n+1} = j | X_0, \ldots, X_n) = P(X_{n+1} = j | X_n)$$

**转移矩阵**：$p(i, j) = P(X_{n+1} = j | X_n = i)$

### 常返与暂态

设 $T_i = \inf\{n \geq 1 : X_n = i\}$，$\rho_{ii} = P_i(T_i < \infty)$。

- $i$ **常返**：$\rho_{ii} = 1$
- $i$ **暂态**：$\rho_{ii} < 1$

**等价刻画**：$i$ 常返 $\Leftrightarrow$ $\sum_n p^n(i, i) = \infty$

### 平稳测度

$\pi$ 是**平稳测度**：$\pi = \pi P$，即 $\pi(j) = \sum_i \pi(i) p(i, j)$

**Thm**：不可约常返链存在平稳测度（唯一至常数倍）。

**遍历定理**：若 $\pi$ 是概率测度，则
$$\frac{1}{n} \sum_{k=0}^{n-1} f(X_k) \to \sum_j f(j) \pi(j) \quad \text{a.s.}$$

---

## 遍历定理

### 保测变换

$T: \Omega \to \Omega$ **保测**：$P(T^{-1}A) = P(A)$，$\forall A \in \mathcal{F}$

$T$ **遍历**：若 $T^{-1}A = A \Rightarrow P(A) \in \{0, 1\}$

### Birkhoff 遍历定理

**Thm 6.2.1**：设 $T$ 保测，$f \in L^1$。则
$$\frac{1}{n} \sum_{k=0}^{n-1} f(T^k \omega) \to \bar{f}(\omega) \quad \text{a.s.}$$
其中 $\bar{f}$ 是 $f$ 关于不变 σ-代数 $\mathcal{I}$ 的条件期望。

若 $T$ 遍历，则 $\bar{f} = Ef$ a.s.

---

## 布朗运动

### 定义

$\{B_t\}_{t \geq 0}$ 是**标准布朗运动**：
1. $B_0 = 0$
2. 增量独立：$B_{t_1}, B_{t_2} - B_{t_1}, \ldots, B_{t_n} - B_{t_{n-1}}$ 独立
3. 平稳高斯增量：$B_t - B_s \sim N(0, t - s)$
4. 样本轨道 a.s. 连续

### 存在性

**Kolmogorov 连续性判据**：若
$$E|X_t - X_s|^\alpha \leq C |t - s|^{1 + \beta}$$
则存在连续修正。

布朗运动满足此条件（取 $\alpha = 4$，$\beta = 1$）。

### 强马尔可夫性

**Thm 7.3.2**：设 $T$ 是停时。在 $\{T < \infty\}$ 上，$\{B_{T+t} - B_T\}_{t \geq 0}$ 是独立于 $\mathcal{F}_T$ 的标准布朗运动。

### 轨道性质

1. 处处连续但处处不可微（a.s.）
2. 零点集是完美集（无孤立点）
3. **重对数律**：$\limsup_{t \to \infty} \frac{B_t}{\sqrt{2t \log \log t}} = 1$ a.s.

### 相关鞅

1. $B_t$ 是鞅
2. $B_t^2 - t$ 是鞅
3. $\exp(\theta B_t - \theta^2 t / 2)$ 是鞅
