# 复分析概念知识库

本文档提供复分析核心概念的定义、源流和典范例子。

---

## 目录

1. [全纯函数](#全纯函数)
2. [Cauchy-Riemann 方程](#cauchy-riemann-方程)
3. [Weierstrass 定理](#weierstrass-定理)
4. [Laurent 级数](#laurent-级数)
5. [孤立奇点分类](#孤立奇点分类)
6. [留数](#留数)
7. [留数定理与计算引理](#留数定理与计算引理)
8. [整函数](#整函数)
9. [亚纯函数](#亚纯函数)
10. [Weierstrass 因子分解](#weierstrass-因子分解)
11. [Mittag-Leffler 定理](#mittag-leffler-定理)
12. [Riemann 球面与 Möbius 变换](#riemann-球面与-möbius-变换)
13. [单值化定理](#单值化定理)

---

## 全纯函数

### 定义

设 $\Omega \subset \mathbb{C}$ 为开集，$f: \Omega \to \mathbb{C}$ 在 $z_0 \in \Omega$ 处全纯，当且仅当极限
$$f'(z_0) = \lim_{h \to 0} \frac{f(z_0 + h) - f(z_0)}{h}$$
存在（$h \in \mathbb{C}$，可从任意方向趋于 0）。

### 源流

```
【问题背景】
实分析中，可微函数的行为可能很"野"。复分析中是否有更强的结构？

【历史演化】
- Cauchy (1820s)：发现复可微蕴含无穷次可微
- Riemann：从几何角度理解（保角映射）
- Weierstrass：从幂级数角度统一理论

【当前形态】
全纯 = 复可微 = 解析 = 满足 Cauchy-Riemann 方程
这四个条件在开集上等价。

【深层原因】
复可微要求"复数乘法结构下的线性近似"，
迫使实部和虚部满足 C-R 方程（椭圆型 PDE），具有极强的正则性。
```

### 例子

**例子 1**：$f(z) = z^2$ 是全纯的，$f'(z) = 2z$

**例子 2**：$f(z) = \bar{z}$ 不是全纯的（沿实轴极限为 1，沿虚轴为 -1）

---

## Cauchy-Riemann 方程

### 定义

设 $f(z) = u(x,y) + iv(x,y)$，$z = x + iy$，C-R 方程为：
$$u_x = v_y, \quad u_y = -v_x$$

### 源流

从 $f'(z_0)$ 存在出发，取实方向和虚方向极限：
- 实方向：$f'(z_0) = u_x + iv_x$
- 虚方向：$f'(z_0) = v_y - iu_y$

两者相等即得 C-R 方程。进一步，$u, v$ 都是调和函数：$\Delta u = 0$，$\Delta v = 0$。

---

## Weierstrass 定理

### 定义

**Thm (Weierstrass)**：若全纯函数列 $\{f_i\}$ 在 $U$ 上内闭一致收敛到 $f$，则 $f$ 在 $U$ 上全纯，并且 $\{f_n^{(k)}\}$ 也内闭一致收敛到 $f^{(k)}$。

### 源流

```
【问题背景】
实分析中，可微函数的极限未必可微。复分析中是否有更好的性质？

【核心洞察】
由 Morera 定理：若 $f$ 连续且沿任意三角形积分为 0，则 $f$ 全纯。
一致收敛保持连续性，也保持积分（可交换极限与积分），
因此极限函数也满足 Morera 条件。

【导数的收敛】
由 Cauchy 积分公式估计（Lemma.2）：
$$\sup_{|z-z_0| \le r/2} |f_n^{(k)}(z) - f^{(k)}(z)| \le c_n \sup_{|z-z_0| < r} |f_n(z) - f(z)|$$
```

### 推广

上述条件可减弱为：在任意可求长闭曲线上一致收敛。

---

## Laurent 级数

### 定义

$$\sum_{n=-\infty}^{\infty} c_n(z-a)^n$$

- **正项** $\sum_{n=0}^{\infty} c_n(z-a)^n$：**全纯部分**（或正则部分），收敛半径 $R$
- **负项** $\sum_{n=0}^{\infty} c_{-n}(z-a)^{-n}$：**主要部分**，收敛半径 $1/r$

### 源流

```
【问题背景】
Taylor 级数只能表示在圆盘内全纯的函数。
如何表示在圆环 $r < |z-a| < R$ 内全纯但在 $a$ 处有奇点的函数？

【核心构造】
在圆环内，取 $\gamma_1 = \partial D(a, r_1)$，$\gamma_2 = \partial D(a, r_2)$，在 $r_1 < |z-a| < r_2$ 内：
$$f(z) = \frac{1}{2\pi i} \int_{\gamma_2} \frac{f(\zeta)}{\zeta - z} d\zeta - \frac{1}{2\pi i} \int_{\gamma_1} \frac{f(\zeta)}{\zeta - z} d\zeta$$

对 $\zeta \in \gamma_2$：$\frac{1}{\zeta - z} = \sum_{n=0}^{\infty} \frac{(z-a)^n}{(\zeta-a)^{n+1}}$（正幂次）
对 $\zeta \in \gamma_1$：展开得负幂次项。
```

### 系数公式

$$c_n = \frac{1}{2\pi i} \int_{|\zeta - a| = \rho} \frac{f(\zeta)}{(\zeta - a)^{n+1}} d\zeta, \quad r < \rho < R$$

### 唯一性

Laurent 展开是**唯一的**。（证明：计算 $\int_{|z-a|=\rho} \frac{f(z)}{(z-a)^{m+1}} dz$）

### 收敛性

- $r > R$：处处发散
- $r = R$：至多在 $|z-a| = R$ 处收敛
- $r < R$：在圆环 $r < |z-a| < R$ 上绝对且内闭一致收敛

**Lemma.1**：若 $f$ 在圆环 $r < |z-a| < R$ 上全纯，则 $f$ 在该圆环上有 Laurent 展开，且展开唯一。

---

## 孤立奇点分类

### 定义

设 $f$ 在 $B(a, R) \setminus \{a\}$ 上全纯，则 $a$ 是 $f$ 的**孤立奇点**。

Laurent 展开 $f(z) = \varphi(z) + \psi(z)$，其中 $\psi$ 是主要部分。

### 分类

1. **可去奇点**：$\lim_{z \to a} f(z)$ 存在有限
   - Riemann 定理：$f$ 可解析延拓到 $B(a, R)$
   - 等价于：主要部分 $\psi = 0$

2. **$m$ 阶极点**：$\lim_{z \to a} |f(z)| = \infty$，且 $c_{-m} \neq 0$，$c_{-n} = 0$ 对 $n > m$
   - 等价于：考虑 $1/f$，则 $\psi$ 是有理分式
   - 等价于：$(z-a)^m f(z)$ 在 $a$ 处有可去奇点且极限非零

3. **本性奇点**：$\{c_{-n}\}$ 有无穷多个非零
   - **Thm.2 (Casorati-Weierstrass)**：若 $a$ 是 $f$ 的本性奇点，则 $a$ 邻域的像在 $\mathbb{C}$ 中稠密
   - 更强：**Picard 大定理**

### 例子

**可去奇点**：$\frac{\sin z}{z}$ 在 $z=0$，补充定义 $f(0) = 1$ 即全纯

**二阶极点**：$\frac{1}{z^2}$ 在 $z=0$

**本性奇点**：$e^{1/z}$ 在 $z=0$，Laurent 展开有无穷多负幂次项

---

## 留数

### 定义

设 $z_0$ 是 $f(z) = \sum c_n(z-z_0)^n$ 的孤立奇点，定义留数：
$$\text{Res}(f, z_0) := \frac{1}{2\pi i} \int_{|z-z_0|=r} f(z) \, dz = c_{-1}$$

对孤立奇点 $\infty$，定义 $\text{Res}(f, \infty) = -c_{-1}$。

### 计算公式

**$m$ 阶极点**：
$$\text{Res}(f, z_0) = \frac{1}{(m-1)!} \lim_{z \to z_0} \frac{d^{m-1}}{dz^{m-1}} [(z-z_0)^m f(z)]$$

**单极点**：
$$\text{Res}(f, z_0) = \lim_{z \to z_0} (z-z_0) f(z)$$

**商形式**：若 $f = g/h$，$g(z_0) \neq 0$，$h(z_0) = 0$，$h'(z_0) \neq 0$，则
$$\text{Res}(f, z_0) = \frac{g(z_0)}{h'(z_0)}$$

---

## 留数定理与计算引理

### 留数定理

**Thm.5**：
$$\int_\gamma f(z) \, dz = 2\pi i \sum_k \text{Res}(f, z_k)$$

**留数和**：
$$\sum_k \text{Res}(f, z_k) + \text{Res}(f, \infty) = 0$$

### Jordan 引理

**Lemma.2 (Jordan)**：设 $f$ 在上半平面 $\mathbb{H}$ 全纯，$a > 0$，则
$$\left| \int_{C_R} f(z) e^{iaz} \, dz \right| \le \frac{\pi}{a} M_R$$
其中 $C_R = \{Re^{i\theta} \mid 0 \le \theta \le \pi\}$，$M_R = \max_{z \in C_R} |f(z)|$。

**证明要点**：
$$\left| \int_{C_R} f(z) e^{iaz} \, dz \right| \le 2R M_R \int_0^{\pi/2} e^{-aR\sin\theta} d\theta \le 2R M_R \int_0^{\pi/2} e^{-2aR\theta/\pi} d\theta$$

### 大圆弧引理

**Lemma.3**：设 $C_R = \{z_0 + Re^{i\theta} \mid \theta_0 \le \theta \le \theta_0 + \alpha\}$，且
$$\lim_{C_R \ni z \to \infty} (z - z_0) f(z) = A$$
则
$$\lim_{R \to +\infty} \int_{C_R} f(z) \, dz = i A \alpha$$

### 小圆弧引理

**Lemma.4**：设 $C_R = \{z_0 + Re^{i\theta} \mid \theta_0 \le \theta \le \theta_0 + \alpha\}$，且
$$\lim_{C_R \ni z \to z_0} (z - z_0) f(z) = A$$
则
$$\lim_{R \to 0^+} \int_{C_R} f(z) \, dz = i A \alpha$$

---

## 整函数

### 定义

在整个 $\mathbb{C}$ 上全纯的函数称为**整函数**。

### 无穷远点的分类

整函数只有孤立奇点 $\infty$。若孤立奇点是 $\infty$，作变换 $z \mapsto 1/z$ 即可。

1. **$\infty$ 是可去奇点**：Liouville 定理 $\Rightarrow$ $f$ 是常函数
2. **$\infty$ 是 $m$ 级奇点**：$f$ 是 $m$ 次多项式
3. **$\infty$ 是本性奇点**：$f$ 称为**超越整函数**，如 $e^z$, $\sin z$, $\cos z$

### 零点结构

设 $f \neq \text{const}$ 是整函数：
- 若 $f$ 无零点：存在整函数 $\varphi$ 使 $f(z) = e^{\varphi(z)}$（取 $\varphi$ 为 $f$ 对数导数之负积分）
- 若 $f$ 只有有限多零点：$f(z) = p(z) e^{\varphi(z)}$，$p \in \mathbb{C}[z]$ 与 $f$ 同零点
- 若 $f$ 有可数个零点：按模递增排列 $\{a_n\}$，$|a_n| \to +\infty$

**收敛条件**：$\sum |u_n|$ 与 $\prod (1 + |u_n|)$ 同敛散，此时绝对收敛，允许换序。

---

## Weierstrass 因子分解

### 定理

**Thm.3 (Weierstrass)**：设整函数 $f$ 有 $m$ 重零点 $z=0$ 以及模递增零点列 $\{a_n\}$，若 $\{k_n\} \subseteq \mathbb{N}$ 满足
$$\forall R > 0, \quad \sum_{n=1}^{\infty} \left( \frac{R}{|a_n|} \right)^{k_n + 1} < +\infty$$
则 $f$ 有无穷乘积展开：
$$f(z) = z^m e^{h(z)} \prod_{n=1}^{\infty} \left(1 - \frac{z}{a_n}\right) e^{P_n(z)}$$
其中 $h$ 是整函数，
$$P_n(z) = \frac{z}{a_n} + \frac{1}{2}\left(\frac{z}{a_n}\right)^2 + \cdots + \frac{1}{k_n}\left(\frac{z}{a_n}\right)^{k_n}$$

### 证明要点

记 $Q_n(z) = \ln(1 - z/a_n) + P_n(z)$。当 $n \ge N$ 使 $|a_n| > 2R$ 时，在 $|z| \le R$ 上展开 $\ln$ 得
$$|Q_n(z)| \le \sum_{j > k_n} \frac{1}{j} \left| \frac{z}{a_n} \right|^j \le \left| \frac{z}{a_n} \right|^{k_n+1} \frac{1}{1 - |z/a_n|} \le 2\left( \frac{R}{|a_n|} \right)^{k_n+1}$$

故 $\sum_{n \ge N} Q_n$ 在 $|z| \le R$ 上绝对且一致收敛，$\prod_{n \ge N} E_n = \prod_{n \ge N} e^{Q_n}$ 在 $|z| < R$ 上全纯且非零。

### 例子

**$\sin z$ 的乘积展开**（取 $k_n = 1$）：
$$\sin z = z \prod_{n=1}^{\infty} \left(1 - \frac{z^2}{n^2 \pi^2}\right)$$

---

## 亚纯函数

### 定义

若 $f$ 在 $\mathbb{C}$ 上只有极点（无本性奇点），称 $f$ 为**亚纯函数**。

### 性质

**Cor.** 亚纯函数是整函数之比。
（构造整函数 $h$ 以 $f$ 的极点为零点，则 $g = fh$ 是整函数，即 $f = g/h$）

**Prop.1** 亚纯函数 $f$ 是有理函数 $\Leftrightarrow$ $\infty$ 是 $f$ 的可去奇点或极点。

**证明**：$\infty$ 孤立非本性奇点，$f$ 在 $R < |z| < \infty$ 上全纯，设 $\infty$ 处 Laurent 展开主要部分为多项式 $p(z)$。在圆 $|z| \le R$ 内 $f$ 至多有有限个极点 $z_1, \ldots, z_k$，设各孤立奇点处主要部分为 $\psi_i$。则
$$F = f - p - \sum \psi_i$$
只有可去奇点，$\lim_{z \to \infty} F(z)$ 存在有限，$F$ 是有界整函数，故为常数。

### 分类

- **超越亚纯函数**：$\infty$ 是极点的聚点或本性奇点
- **非有理亚纯函数**，且 $\infty$ 是本性奇点但只有有限多极点：$f = U + \sum \psi_j$，$U$ 是超越整函数

---

## Mittag-Leffler 定理

### 定理

**Thm.4 (Mittag-Leffler)**：存在亚纯函数 $f$ 以 $\{a_n\}$ 为极点，$\{\psi_n\}$ 为相应的主要部分，并且
$$f(z) = U(z) + \sum_{n=1}^{\infty} (\psi_n(z) - P_n(z))$$
其中 $P_n \in \mathbb{C}[z]$ 而 $U$ 为整函数。

### 证明要点

取 $a_i$ 的不交邻域 $U_i$ 和光滑截断 $\phi_i$ 满足 $\phi_i|_{V_i} = 1$ 且 $\text{supp } \phi_i \subseteq U_i$。则
$$u = \sum \phi_i \psi_i$$
在 $\mathbb{C} \setminus \{a_n\}$ 上光滑。将 $\frac{\partial u}{\partial \bar{z}}$ 在 $\{a_n\}$ 处零延拓成为 $\mathbb{C}$ 上光滑函数 $F$。

适当选取 $V_i$ 保证绝对可积，则 $\bar{\partial}$-问题有光滑解 $v$。令 $f = u - v$，则 $f$ 亚纯且在对应极点有对应主要部分。

### 插值推论

**Prop.2**：设 $\{z_n\} \subseteq \mathbb{C}$ 是孤立点集，$\{n_k\} \subseteq \mathbb{N}^*$，对任意 $\{a_{jk}\}_{j \ge 1, 0 \le k < n_j} \subseteq \mathbb{C}$，存在整函数 $g$ 满足：
$$g^{(k)}(z_j) = k! a_{jk}$$

---

## Riemann 球面与 Möbius 变换

### 定义

**扩充复平面** $\overline{\mathbb{C}} = \mathbb{C} \cup \{\infty\}$，即 Riemann 球面 $S^2$。

### 自同构群

$\mathbb{C}$ 的全纯自同构有单极点 $\infty$，故 $\text{Aut}(\mathbb{C}) = \text{Aff}(\mathbb{C})$（仿射变换）。

$\overline{\mathbb{C}}$ 上的亚纯自同构：
- 若保持 $\infty$：属于 $\text{Aut}(\mathbb{C})$，即仿射变换
- 若 $\alpha(\infty) \neq \infty$：则 $1/(\alpha(z) - \alpha(\infty))$ 是仿射变换，故
$$\alpha(z) = \frac{az + b}{cz + d}$$
是 **Möbius 变换**。

### 结构

$$\text{Aut}(\overline{\mathbb{C}}) \cong \text{PSL}(2, \mathbb{C})$$

---

## 单值化定理

### 定理

**Thm.3 (Poincaré-Koebe 单值化)**：单连通 Riemann 曲面都共形等价于 $D^2$（单位圆盘）、$\mathbb{C}$ 或 $S^2$ 之一。

### 意义

这是复分析中最深刻的定理之一：
- 所有单连通 Riemann 曲面分为三类
- 每类内部共形等价
- 下一步研究共形映射和 Riemann 映照定理
