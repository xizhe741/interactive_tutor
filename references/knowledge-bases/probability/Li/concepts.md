# 李贤平《概率论基础》概念知识库

本文档提供本科概率论核心概念的定义、计算方法和典型例题。基于李贤平第三版，面向课堂学习与考试。

---

## 目录

1. [事件与概率](#事件与概率)
2. [古典概型与几何概型](#古典概型与几何概型)
3. [概率空间公理化](#概率空间公理化)
4. [条件概率与全概率公式](#条件概率与全概率公式)
5. [事件独立性](#事件独立性)
6. [随机变量与分布函数](#随机变量与分布函数)
7. [常见离散分布](#常见离散分布)
8. [常见连续分布](#常见连续分布)
9. [随机变量函数的分布](#随机变量函数的分布)
10. [多维随机变量](#多维随机变量)
11. [数学期望](#数学期望)
12. [方差与协方差](#方差与协方差)
13. [特征函数与母函数](#特征函数与母函数)
14. [大数律](#大数律)
15. [中心极限定理](#中心极限定理)

---

## 事件与概率

### 基本概念

- **随机试验**：可重复、结果不确定、所有可能结果已知
- **样本空间** $\Omega$：所有可能结果的集合
- **样本点** $\omega$：$\Omega$ 的元素
- **事件**：$\Omega$ 的子集
- **必然事件**：$\Omega$
- **不可能事件**：$\emptyset$

### 事件的关系与运算

| 运算 | 记号 | 含义 |
|------|------|------|
| 包含 | $A \subseteq B$ | $A$ 发生 $\Rightarrow$ $B$ 发生 |
| 并 | $A \cup B$ | $A$ 或 $B$ 至少一个发生 |
| 交 | $A \cap B$ 或 $AB$ | $A$ 和 $B$ 同时发生 |
| 差 | $A - B$ | $A$ 发生但 $B$ 不发生 |
| 补 | $A^c$ 或 $\bar{A}$ | $A$ 不发生 |
| 互斥 | $AB = \emptyset$ | $A$ 和 $B$ 不能同时发生 |

### De Morgan 律

$$\left(\bigcup_i A_i\right)^c = \bigcap_i A_i^c, \quad \left(\bigcap_i A_i\right)^c = \bigcup_i A_i^c$$

---

## 古典概型与几何概型

### 古典概型

**条件**：样本空间有限，各样本点等可能

**公式**：
$$P(A) = \frac{|A|}{|\Omega|} = \frac{\text{有利场合数}}{\text{所有场合数}}$$

### 常用计数公式

| 问题类型 | 公式 |
|---------|------|
| 排列 $A_n^k$ | $\frac{n!}{(n-k)!}$ |
| 组合 $C_n^k$ | $\frac{n!}{k!(n-k)!}$ |
| 可重复排列 | $n^k$ |
| 多重组合 | $C_{n+k-1}^{k}$ |
| 多项式系数 | $\frac{n!}{n_1! n_2! \cdots n_r!}$ |

### 典型例题

**超几何分布问题**：$N$ 件产品中 $M$ 件次品，抽 $n$ 件，恰有 $k$ 件次品的概率：
$$P(X = k) = \frac{C_M^k C_{N-M}^{n-k}}{C_N^n}$$

**生日问题**：$n$ 人中至少两人同生日的概率：
$$P = 1 - \frac{A_{365}^n}{365^n}$$

### 几何概型

**条件**：样本空间是有界区域，概率与位置无关只与测度（长度/面积/体积）有关

**公式**：
$$P(A) = \frac{|A|\text{ 的测度}}{|\Omega|\text{ 的测度}}$$

### 典型例题

**Buffon 投针**：针长 $l$，间距 $a$（$l < a$），针与线相交的概率：
$$P = \frac{2l}{\pi a}$$

---

## 概率空间公理化

### Kolmogorov 公理

概率 $P$ 是定义在事件域 $\mathcal{F}$ 上的函数，满足：
1. **非负性**：$P(A) \geq 0$
2. **规范性**：$P(\Omega) = 1$
3. **可列可加性**：若 $\{A_i\}$ 两两互斥，则 $P\left(\bigcup_{i=1}^\infty A_i\right) = \sum_{i=1}^\infty P(A_i)$

### 基本性质

1. $P(\emptyset) = 0$
2. **有限可加性**：$P(A_1 \cup \cdots \cup A_n) = \sum_{i=1}^n P(A_i)$（互斥时）
3. **单调性**：$A \subseteq B \Rightarrow P(A) \leq P(B)$
4. **补的概率**：$P(A^c) = 1 - P(A)$
5. **容斥原理**：
   $$P(A \cup B) = P(A) + P(B) - P(AB)$$
   $$P\left(\bigcup_{i=1}^n A_i\right) = \sum_i P(A_i) - \sum_{i<j} P(A_i A_j) + \cdots + (-1)^{n-1} P(A_1 \cdots A_n)$$

### 连续性

- **下连续**：$A_n \uparrow A \Rightarrow P(A_n) \uparrow P(A)$
- **上连续**：$A_n \downarrow A \Rightarrow P(A_n) \downarrow P(A)$

---

## 条件概率与全概率公式

### 条件概率

**定义**：在 $B$ 发生的条件下 $A$ 发生的概率：
$$P(A|B) = \frac{P(AB)}{P(B)}, \quad P(B) > 0$$

### 乘法公式

$$P(AB) = P(A|B)P(B) = P(B|A)P(A)$$

**链式法则**：
$$P(A_1 A_2 \cdots A_n) = P(A_1) P(A_2|A_1) P(A_3|A_1 A_2) \cdots P(A_n|A_1 \cdots A_{n-1})$$

### 全概率公式

设 $\{B_i\}$ 是 $\Omega$ 的划分（两两互斥，并为 $\Omega$），$P(B_i) > 0$，则：
$$P(A) = \sum_i P(A|B_i) P(B_i)$$

### Bayes 公式

$$P(B_j|A) = \frac{P(A|B_j) P(B_j)}{\sum_i P(A|B_i) P(B_i)}$$

**术语**：
- $P(B_j)$：先验概率
- $P(B_j|A)$：后验概率
- $P(A|B_j)$：似然

### 典型例题

**三门问题**：选定一门后，主持人打开另一门（有山羊），换门的获奖概率：
- 先验：$P(\text{选中汽车}) = 1/3$
- 不换：仍为 $1/3$
- 换门：$P(\text{获奖}|\text{换}) = 2/3$

---

## 事件独立性

### 定义

事件 $A, B$ **独立**：$P(AB) = P(A)P(B)$

事件 $A_1, \ldots, A_n$ **相互独立**：对任意 $I \subseteq \{1, \ldots, n\}$，
$$P\left(\bigcap_{i \in I} A_i\right) = \prod_{i \in I} P(A_i)$$

### 注意

- 两两独立 $\not\Rightarrow$ 相互独立
- 独立性与互斥性是不同概念

### 性质

若 $A, B$ 独立，则以下各对也独立：
- $A, B^c$
- $A^c, B$
- $A^c, B^c$

### Bernoulli 试验

$n$ 次独立重复试验，每次成功概率 $p$。

$n$ 次中恰好 $k$ 次成功的概率：
$$P(X = k) = C_n^k p^k (1-p)^{n-k}$$

---

## 随机变量与分布函数

### 随机变量

**定义**：$X: \Omega \to \mathbb{R}$ 是可测函数

### 分布函数

**定义**：$F(x) = P(X \leq x)$

**性质**：
1. **单调不减**：$x_1 < x_2 \Rightarrow F(x_1) \leq F(x_2)$
2. **右连续**：$\lim_{x \to x_0^+} F(x) = F(x_0)$
3. **边界值**：$F(-\infty) = 0$，$F(+\infty) = 1$

**计算概率**：
$$P(a < X \leq b) = F(b) - F(a)$$
$$P(X = a) = F(a) - F(a^-)$$

### 离散型随机变量

取值为有限或可数个，有**概率质量函数**：
$$p_k = P(X = x_k), \quad \sum_k p_k = 1$$

### 连续型随机变量

存在**概率密度函数** $f(x)$ 使得：
$$F(x) = \int_{-\infty}^x f(t) \, dt$$

**性质**：
- $f(x) \geq 0$
- $\int_{-\infty}^{+\infty} f(x) \, dx = 1$
- $P(a < X < b) = \int_a^b f(x) \, dx$

---

## 常见离散分布

### 二项分布 $B(n, p)$

$$P(X = k) = C_n^k p^k (1-p)^{n-k}, \quad k = 0, 1, \ldots, n$$

- $EX = np$
- $\text{Var}(X) = np(1-p)$

### Poisson 分布 $P(\lambda)$

$$P(X = k) = \frac{\lambda^k e^{-\lambda}}{k!}, \quad k = 0, 1, 2, \ldots$$

- $EX = \lambda$
- $\text{Var}(X) = \lambda$

**Poisson 逼近**：当 $n$ 大、$p$ 小、$np = \lambda$ 适中时，$B(n, p) \approx P(\lambda)$

### 几何分布 $Ge(p)$

首次成功在第 $k$ 次：
$$P(X = k) = (1-p)^{k-1} p, \quad k = 1, 2, \ldots$$

- $EX = 1/p$
- $\text{Var}(X) = (1-p)/p^2$

**无记忆性**：$P(X > m + n | X > m) = P(X > n)$

### 负二项分布 $NB(r, p)$

第 $r$ 次成功在第 $k$ 次：
$$P(X = k) = C_{k-1}^{r-1} p^r (1-p)^{k-r}, \quad k = r, r+1, \ldots$$

### 超几何分布

$$P(X = k) = \frac{C_M^k C_{N-M}^{n-k}}{C_N^n}$$

---

## 常见连续分布

### 均匀分布 $U(a, b)$

$$f(x) = \begin{cases} \frac{1}{b-a}, & a < x < b \\ 0, & \text{其他} \end{cases}$$

- $EX = \frac{a+b}{2}$
- $\text{Var}(X) = \frac{(b-a)^2}{12}$

### 指数分布 $\text{Exp}(\lambda)$

$$f(x) = \begin{cases} \lambda e^{-\lambda x}, & x > 0 \\ 0, & x \leq 0 \end{cases}$$

- $EX = 1/\lambda$
- $\text{Var}(X) = 1/\lambda^2$

**无记忆性**：$P(X > s + t | X > s) = P(X > t)$

### 正态分布 $N(\mu, \sigma^2)$

$$f(x) = \frac{1}{\sqrt{2\pi}\sigma} \exp\left(-\frac{(x-\mu)^2}{2\sigma^2}\right)$$

- $EX = \mu$
- $\text{Var}(X) = \sigma^2$

**标准化**：若 $X \sim N(\mu, \sigma^2)$，则 $Z = \frac{X - \mu}{\sigma} \sim N(0, 1)$

**标准正态分布函数**：$\Phi(x) = P(Z \leq x)$

**性质**：$\Phi(-x) = 1 - \Phi(x)$

### Gamma 分布 $\Gamma(\alpha, \lambda)$

$$f(x) = \frac{\lambda^\alpha}{\Gamma(\alpha)} x^{\alpha-1} e^{-\lambda x}, \quad x > 0$$

- $\Gamma(1, \lambda) = \text{Exp}(\lambda)$
- $\Gamma(n/2, 1/2) = \chi^2(n)$（自由度 $n$ 的卡方分布）

---

## 随机变量函数的分布

### 离散情形

若 $X$ 取值 $\{x_k\}$，$Y = g(X)$，则：
$$P(Y = y) = \sum_{k: g(x_k) = y} P(X = x_k)$$

### 连续情形：公式法

设 $X$ 有密度 $f_X(x)$，$Y = g(X)$，$g$ 严格单调可微，则：
$$f_Y(y) = f_X(g^{-1}(y)) \cdot \left|\frac{d g^{-1}(y)}{dy}\right|$$

### 连续情形：分布函数法

1. 求 $F_Y(y) = P(Y \leq y) = P(g(X) \leq y)$
2. 对 $y$ 求导得 $f_Y(y)$

### 典型例题

**例**：$X \sim N(0, 1)$，求 $Y = X^2$ 的分布。

$F_Y(y) = P(X^2 \leq y) = P(-\sqrt{y} \leq X \leq \sqrt{y}) = 2\Phi(\sqrt{y}) - 1$（$y > 0$）

$f_Y(y) = \frac{1}{\sqrt{2\pi y}} e^{-y/2}$，即 $\chi^2(1)$ 分布。

---

## 多维随机变量

### 联合分布函数

$$F(x, y) = P(X \leq x, Y \leq y)$$

### 边缘分布

$$F_X(x) = F(x, +\infty), \quad F_Y(y) = F(+\infty, y)$$

### 离散情形

**联合分布律**：$p_{ij} = P(X = x_i, Y = y_j)$

**边缘分布**：$p_{i \cdot} = \sum_j p_{ij}$，$p_{\cdot j} = \sum_i p_{ij}$

### 连续情形

**联合密度**：$f(x, y)$ 满足 $F(x, y) = \int_{-\infty}^x \int_{-\infty}^y f(u, v) \, du \, dv$

**边缘密度**：
$$f_X(x) = \int_{-\infty}^{+\infty} f(x, y) \, dy, \quad f_Y(y) = \int_{-\infty}^{+\infty} f(x, y) \, dx$$

### 条件分布

**离散**：$P(Y = y_j | X = x_i) = \frac{p_{ij}}{p_{i \cdot}}$

**连续**：$f_{Y|X}(y|x) = \frac{f(x, y)}{f_X(x)}$

### 随机变量的独立性

$X, Y$ **独立** $\Leftrightarrow$ $F(x, y) = F_X(x) F_Y(y)$

等价于：
- 离散：$p_{ij} = p_{i \cdot} \cdot p_{\cdot j}$
- 连续：$f(x, y) = f_X(x) f_Y(y)$

---

## 数学期望

### 定义

**离散**：$EX = \sum_k x_k P(X = x_k)$

**连续**：$EX = \int_{-\infty}^{+\infty} x f(x) \, dx$

**存在条件**：上述级数/积分绝对收敛

### 函数的期望

**离散**：$E[g(X)] = \sum_k g(x_k) P(X = x_k)$

**连续**：$E[g(X)] = \int_{-\infty}^{+\infty} g(x) f(x) \, dx$

**二维**：$E[g(X, Y)] = \iint g(x, y) f(x, y) \, dx \, dy$

### 性质

1. **线性**：$E(aX + bY) = aEX + bEY$
2. **单调性**：$X \leq Y \Rightarrow EX \leq EY$
3. **独立时**：$E(XY) = EX \cdot EY$

### 条件期望

$$E(Y|X = x) = \int y f_{Y|X}(y|x) \, dy$$

**全期望公式**：$EY = E[E(Y|X)]$

---

## 方差与协方差

### 方差

**定义**：$\text{Var}(X) = E(X - EX)^2 = EX^2 - (EX)^2$

**性质**：
1. $\text{Var}(X) \geq 0$
2. $\text{Var}(aX + b) = a^2 \text{Var}(X)$
3. $\text{Var}(X + Y) = \text{Var}(X) + \text{Var}(Y) + 2\text{Cov}(X, Y)$

**标准差**：$\sigma(X) = \sqrt{\text{Var}(X)}$

### 协方差

**定义**：$\text{Cov}(X, Y) = E[(X - EX)(Y - EY)] = E(XY) - EX \cdot EY$

**性质**：
1. $\text{Cov}(X, X) = \text{Var}(X)$
2. $\text{Cov}(X, Y) = \text{Cov}(Y, X)$
3. $\text{Cov}(aX, bY) = ab \cdot \text{Cov}(X, Y)$
4. $\text{Cov}(X_1 + X_2, Y) = \text{Cov}(X_1, Y) + \text{Cov}(X_2, Y)$

### 相关系数

$$\rho(X, Y) = \frac{\text{Cov}(X, Y)}{\sigma(X) \sigma(Y)}$$

**性质**：
1. $|\rho| \leq 1$
2. $|\rho| = 1 \Leftrightarrow$ 存在线性关系 $Y = aX + b$（a.s.）
3. $\rho = 0$：不相关

**独立 $\Rightarrow$ 不相关**，但反之不一定成立

---

## 特征函数与母函数

### 特征函数

**定义**：$\varphi(t) = E[e^{itX}]$

**性质**：
1. $\varphi(0) = 1$，$|\varphi(t)| \leq 1$
2. $\varphi(-t) = \overline{\varphi(t)}$
3. 唯一确定分布
4. $\varphi_{X+Y}(t) = \varphi_X(t) \varphi_Y(t)$（独立时）

**矩与导数**：若 $E|X|^n < \infty$，则 $\varphi^{(k)}(0) = i^k EX^k$

### 常见分布的特征函数

| 分布 | 特征函数 |
|------|---------|
| $B(n, p)$ | $(pe^{it} + 1 - p)^n$ |
| $P(\lambda)$ | $\exp(\lambda(e^{it} - 1))$ |
| $N(\mu, \sigma^2)$ | $\exp(i\mu t - \sigma^2 t^2 / 2)$ |
| $\text{Exp}(\lambda)$ | $\frac{\lambda}{\lambda - it}$ |

### 母函数（矩生成函数）

**定义**：$M(t) = E[e^{tX}]$（$t$ 是实数）

**矩的计算**：$M^{(k)}(0) = EX^k$

---

## 大数律

### Chebyshev 不等式

$$P(|X - EX| \geq \varepsilon) \leq \frac{\text{Var}(X)}{\varepsilon^2}$$

### 弱大数律

**Khinchin 定理**：设 $X_1, X_2, \ldots$ i.i.d.，$EX_i = \mu$，则
$$\frac{1}{n}\sum_{i=1}^n X_i \xrightarrow{P} \mu$$

### 强大数律

**Kolmogorov 定理**：设 $X_1, X_2, \ldots$ i.i.d.，$E|X_i| < \infty$，则
$$\frac{1}{n}\sum_{i=1}^n X_i \xrightarrow{a.s.} EX_1$$

### Bernoulli 大数律

设 $S_n$ 是 $n$ 次独立试验中成功的次数，每次成功概率 $p$，则
$$\frac{S_n}{n} \xrightarrow{P} p$$

---

## 中心极限定理

### Lindeberg-Lévy CLT

设 $X_1, X_2, \ldots$ i.i.d.，$EX_i = \mu$，$\text{Var}(X_i) = \sigma^2 \in (0, \infty)$，则
$$\frac{\sum_{i=1}^n X_i - n\mu}{\sigma\sqrt{n}} \xrightarrow{d} N(0, 1)$$

等价地：
$$P\left(\frac{\sum_{i=1}^n X_i - n\mu}{\sigma\sqrt{n}} \leq x\right) \to \Phi(x)$$

### De Moivre-Laplace 定理

设 $S_n \sim B(n, p)$，则
$$\frac{S_n - np}{\sqrt{np(1-p)}} \xrightarrow{d} N(0, 1)$$

### 应用：近似计算

当 $n$ 足够大时：
$$P(a < S_n \leq b) \approx \Phi\left(\frac{b - np}{\sqrt{np(1-p)}}\right) - \Phi\left(\frac{a - np}{\sqrt{np(1-p)}}\right)$$

**连续性修正**：对离散型，用 $a - 0.5$ 和 $b + 0.5$ 替代

### 典型例题

**例**：抛硬币 100 次，正面出现次数在 45 到 55 之间的概率。

$S_{100} \sim B(100, 0.5)$，$ES = 50$，$\sqrt{\text{Var}(S)} = 5$

$$P(45 \leq S \leq 55) = P\left(\frac{45 - 50}{5} \leq Z \leq \frac{55 - 50}{5}\right) = P(-1 \leq Z \leq 1)$$
$$= 2\Phi(1) - 1 \approx 0.6826$$
