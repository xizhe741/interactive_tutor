# 经典力学概念知识库

本文档提供分析力学核心概念的定义、源流和典范例子。

主要参考：李思《经典力学与几何》，朗道《力学》（线路参考）。

强调力学与微分几何、辛几何的深层联系。

---

## 目录

1. [最小作用量原理](#最小作用量原理)
2. [Lagrangian 与 Euler-Lagrange 方程](#lagrangian-与-euler-lagrange-方程)
3. [Noether 定理](#noether-定理)
4. [Legendre 变换](#legendre-变换)
5. [Hamilton 方程](#hamilton-方程)
6. [相空间与 Poisson 括号](#相空间与-poisson-括号)
7. [Liouville 定理](#liouville-定理)
8. [正则变换](#正则变换)
9. [Hamilton-Jacobi 方程](#hamilton-jacobi-方程)
10. [辛形式与辛流形](#辛形式与辛流形)
11. [Liouville 可积性](#liouville-可积性)
12. [Laplace-Runge-Lenz 向量](#laplace-runge-lenz-向量)

---

## 最小作用量原理

### 定义

给定 Lagrangian $L(q, \dot{q}, t)$，作用量泛函定义为
$$S[q] = \int_{t_0}^{t_1} L(q(t), \dot{q}(t), t) \, dt$$

**最小作用量原理**：物理轨道 $q(t)$ 使 $S[q]$ 在固定端点条件 $q(t_0) = q_0$, $q(t_1) = q_1$ 下取驻值（$\delta S = 0$）。

### 源流

```
【问题背景】
Newton 力学基于"力"的概念：$\vec{F} = m\vec{a}$。
但力有明显缺陷：
- 依赖坐标选择
- 约束问题难处理（如单摆）
- 无法自然推广到场论

【历史演化】
- Fermat (1662)：光学中的最短时间原理
- Maupertuis (1744)：模糊的"最小作用量"想法
- Euler (1744)：变分法的数学基础
- Lagrange (1788)：《分析力学》完整体系
- Hamilton (1834)：相空间表述

【当前形态】
最小作用量原理是所有基础物理的统一框架：
- 经典力学：$\delta S = 0$ → Euler-Lagrange 方程
- 电动力学：Maxwell 方程来自 $\int F \wedge *F$
- 广义相对论：Einstein 方程来自 Einstein-Hilbert 作用量
- 量子场论：路径积分 $\int \mathcal{D}\phi \, e^{iS[\phi]/\hbar}$

【深层原因】
作用量原理的成功源于：
1. 协变性：作用量是标量，自动保持坐标不变性
2. 对称性直通守恒律（Noether 定理）
3. 与量子力学的自然联系（Feynman 路径积分）
```

### 例子

**例子 1**：自由粒子，$L = \frac{1}{2}m\dot{x}^2$，Euler-Lagrange 方程给出 $m\ddot{x} = 0$

**例子 2**：带约束的系统（如单摆），用广义坐标 $\theta$ 代替 $(x, y)$，约束自动满足

**例子 3**（Fermat 原理）：光从 A 到 B 选择时间最短的路径，可推导 Snell 定律 $n_1 \sin\theta_1 = n_2 \sin\theta_2$

---

## Lagrangian 与 Euler-Lagrange 方程

### 定义

**Lagrangian**：$L: TQ \to \mathbb{R}$，定义在位形空间 $Q$ 的切丛上。

对力学系统，$L = K - V$（动能减势能）。

**Euler-Lagrange 方程**：
$$\frac{d}{dt} \frac{\partial L}{\partial \dot{q}^i} - \frac{\partial L}{\partial q^i} = 0$$

### 源流

```
【推导】
设 $q(t)$ 是真实轨道，考虑变分 $q(t) + s\gamma(t)$，$\gamma(t_0) = \gamma(t_1) = 0$。

$$\delta S = \int_{t_0}^{t_1} \left( \frac{\partial L}{\partial q} \gamma + \frac{\partial L}{\partial \dot{q}} \dot{\gamma} \right) dt$$

分部积分后：
$$\delta S = \int_{t_0}^{t_1} \left( \frac{\partial L}{\partial q} - \frac{d}{dt}\frac{\partial L}{\partial \dot{q}} \right) \gamma \, dt = 0$$

由 $\gamma$ 的任意性得 Euler-Lagrange 方程。

【与微分几何的联系】
- 位形空间 $Q$ 是光滑流形
- 速度 $\dot{q}$ 是切向量，$(q, \dot{q}) \in TQ$
- Euler-Lagrange 流是 $TQ$ 上的向量场
- 这是 Hamilton 力学（相空间 $T^*Q$）的"Lagrangian 侧"
```

### 广义坐标的威力

Euler-Lagrange 方程对任意广义坐标成立：
- 可以选择最方便的坐标
- 约束自动满足
- 坐标变换下方程形式不变

### 例子

**例子 1**（保守力）：$L = \frac{1}{2}m\dot{q}^2 - V(q)$，E-L 方程得 $m\ddot{q} = -\nabla V = \vec{F}$

**例子 2**（Lorentz 力）：带电粒子在电磁场中
$$L = \frac{1}{2}m\dot{\vec{x}}^2 - Q\phi + Q\vec{A} \cdot \dot{\vec{x}}$$
E-L 方程得 $\vec{F} = Q\vec{E} + Q\vec{v} \times \vec{B}$

**例子 3**（有心力场）：用极坐标 $(r, \theta)$
$$L = \frac{1}{2}m(\dot{r}^2 + r^2\dot{\theta}^2) - U(r)$$
得 $J = mr^2\dot{\theta}$ 守恒（角动量）

---

## Noether 定理

### 定义

**Thm (Noether)**：若 Lagrangian 在无穷小变换 $\delta_\epsilon q = \epsilon X(q, \dot{q}, t)$ 下满足
$$\delta_\epsilon L = \epsilon \frac{dl}{dt}$$
（即变分是全导数），则存在守恒量
$$I = \frac{\partial L}{\partial \dot{q}^i} X^i - l$$

### 源流

```
【问题背景】
物理学中充满守恒量：能量、动量、角动量...
这些守恒律从何而来？它们之间有什么联系？

【核心洞察】
Noether (1918) 发现：每个连续对称性对应一个守恒量。

这不是偶然——在 Lagrangian 框架下，对称性 → 作用量不变 → 运动方程的特殊结构 → 守恒律。

【基本对应】
| 对称性 | 变换 | 守恒量 |
|--------|------|--------|
| 时间平移 | $t \mapsto t + \epsilon$ | 能量 $H$ |
| 空间平移 | $\vec{r} \mapsto \vec{r} + \epsilon\vec{n}$ | 动量 $\vec{p} \cdot \vec{n}$ |
| 旋转 | $\vec{r} \mapsto R_\epsilon \vec{r}$ | 角动量 $\vec{L} \cdot \vec{n}$ |

【深层结构】
在 Hamilton 形式下，守恒量生成对称变换：
$$\{I, f\} = \xi_I f$$
对称性群的 Lie 代数结构反映在 Poisson 括号中。
```

### 证明要点

设 $\delta_{\epsilon(t)} q = \epsilon(t) X$，则
$$\delta_{\epsilon(t)} S = \int \epsilon(t) \frac{dJ}{dt} \, dt$$
若 $q(t)$ 满足 E-L 方程，则 $\delta S = 0$ 对任意 $\epsilon(t)$，故 $\frac{dJ}{dt} = 0$。

### 例子

**例子 1**（时间平移）：$\delta_\epsilon q = \epsilon \dot{q}$，守恒量 $H = \frac{\partial L}{\partial \dot{q}}\dot{q} - L = K + V$

**例子 2**（空间平移）：若 $\frac{\partial L}{\partial q^i} = 0$（循环坐标），守恒量 $p_i = \frac{\partial L}{\partial \dot{q}^i}$

**例子 3**（旋转）：$\delta_\epsilon \vec{q} = \epsilon X \cdot \vec{q}$，$X \in \mathfrak{so}(3)$，守恒量为角动量

---

## Legendre 变换

### 定义

给定凸函数 $f: \mathbb{R}^n \to \mathbb{R}$，其 **Legendre 变换** 为
$$f^*(p) = \sup_x \left( p \cdot x - f(x) \right)$$

在力学中，从 $(q, \dot{q})$ 变到 $(q, p)$：
$$p_i = \frac{\partial L}{\partial \dot{q}^i}, \quad H(q, p, t) = p_i \dot{q}^i - L(q, \dot{q}, t)$$

### 源流

```
【几何意义】
Legendre 变换将切丛 $TQ$ 映射到余切丛 $T^*Q$：
$$\mathbb{F}L: TQ \to T^*Q, \quad (q, \dot{q}) \mapsto \left(q, \frac{\partial L}{\partial \dot{q}}\right)$$

当 $L$ 关于 $\dot{q}$ 是凸的（正定动能），$\mathbb{F}L$ 是微分同胚。

【对偶性】
- $L$ 和 $H$ 是 Legendre 对偶
- $(f^*)^* = f$（双重变换回到自身）
- 这种对偶性在热力学、凸分析中普遍存在

【与凸几何的联系】
Legendre 变换本质上是凸函数的极分解。
若 $f$ 的图像是下凸的，$f^*$ 编码了支撑超平面的信息。
```

### 例子

**例子**：$L = \frac{1}{2}m\dot{q}^2 - V(q)$

$p = m\dot{q}$，$\dot{q} = p/m$

$H = p \cdot \frac{p}{m} - \frac{1}{2}m\frac{p^2}{m^2} + V(q) = \frac{p^2}{2m} + V(q)$

---

## Hamilton 方程

### 定义

**Hamilton 方程**：
$$\dot{q}^i = \frac{\partial H}{\partial p_i}, \quad \dot{p}_i = -\frac{\partial H}{\partial q^i}$$

等价表述：相空间中的运动由 Hamiltonian 向量场 $X_H$ 生成。

### 源流

```
【与 Euler-Lagrange 的等价性】
Hamilton 方程是 Euler-Lagrange 方程在相空间的改写：
- $\dot{q}^i = \partial H/\partial p_i$ 是 $p = \partial L/\partial \dot{q}$ 的逆
- $\dot{p}_i = -\partial H/\partial q^i$ 等价于 E-L 方程

【几何意义】
在相空间 $(q, p)$ 中，Hamilton 方程描述一阶系统：
$$\frac{d}{dt}\binom{q}{p} = \binom{\partial H/\partial p}{-\partial H/\partial q}$$

这可以写成 $\dot{z} = J \nabla H$，其中 $J = \begin{pmatrix} 0 & I \\ -I & 0 \end{pmatrix}$

【优势】
1. 一阶方程组比二阶方程更易分析
2. 与辛几何的自然联系
3. 直接通向量子力学（正则量子化）
```

### 能量守恒

若 $\partial H/\partial t = 0$，则
$$\frac{dH}{dt} = \sum_i \left(\frac{\partial H}{\partial q^i}\dot{q}^i + \frac{\partial H}{\partial p_i}\dot{p}_i\right) = \sum_i \left(\frac{\partial H}{\partial q^i}\frac{\partial H}{\partial p_i} - \frac{\partial H}{\partial p_i}\frac{\partial H}{\partial q^i}\right) = 0$$

---

## 相空间与 Poisson 括号

### 定义

**相空间**：$\mathbb{R}^{2n}$，坐标 $(q^1, \ldots, q^n, p_1, \ldots, p_n)$。

**Poisson 括号**：对相空间上的函数 $f, g$，
$$\{f, g\} = \sum_i \left(\frac{\partial f}{\partial q^i}\frac{\partial g}{\partial p_i} - \frac{\partial f}{\partial p_i}\frac{\partial g}{\partial q^i}\right)$$

### 源流

```
【动力学意义】
若 $(q(t), p(t))$ 满足 Hamilton 方程，则对任意 $f(q, p, t)$：
$$\frac{df}{dt} = \{f, H\} + \frac{\partial f}{\partial t}$$

特别地，$f$ 是守恒量 $\Leftrightarrow$ $\{f, H\} + \partial f/\partial t = 0$

【代数结构】
Poisson 括号满足：
1. 反对称：$\{f, g\} = -\{g, f\}$
2. 双线性
3. Leibniz 律：$\{f, gh\} = \{f, g\}h + g\{f, h\}$
4. Jacobi 恒等式：$\{f, \{g, h\}\} + \{g, \{h, f\}\} + \{h, \{f, g\}\} = 0$

这使得 $C^\infty(M)$ 成为一个 Lie 代数。

【基本括号】
$$\{q^i, q^j\} = 0, \quad \{p_i, p_j\} = 0, \quad \{q^i, p_j\} = \delta^i_j$$
```

### 守恒量的代数

若 $I_1, I_2$ 都是守恒量，则 $\{I_1, I_2\}$ 也是守恒量：
$$\{\{I_1, I_2\}, H\} = \{I_1, \{I_2, H\}\} - \{I_2, \{I_1, H\}\} = 0$$

---

## Liouville 定理

### 定义

**相流**：Hamilton 方程的解给出相空间上的流 $\phi_t$。

**Thm (Liouville)**：相流保持相空间体积：
$$\frac{d}{dt}\mathrm{Vol}(\phi_t(D)) = 0$$

等价表述：Hamilton 向量场 $X_H$ 是无散的，$\mathrm{div}\, X_H = 0$。

### 源流

```
【证明】
设 $\vec{v} = (\dot{q}, \dot{p})$，则
$$\mathrm{div}\, \vec{v} = \sum_i \left(\frac{\partial \dot{q}^i}{\partial q^i} + \frac{\partial \dot{p}_i}{\partial p_i}\right) = \sum_i \left(\frac{\partial^2 H}{\partial q^i \partial p_i} - \frac{\partial^2 H}{\partial p_i \partial q^i}\right) = 0$$

【物理意义】
- 相空间中的"流体"不可压缩
- 概率密度 $\rho(q, p, t)$ 沿轨道守恒：$\frac{d\rho}{dt} = 0$
- Liouville 方程：$\frac{\partial \rho}{\partial t} + \{\rho, H\} = 0$

【推论：Poincaré 回归定理】
有限体积相空间中，几乎所有轨道会无限次回到起点附近。
```

---

## 正则变换

### 定义

相空间的坐标变换 $(q, p) \mapsto (Q, P)$ 称为**正则变换**，若它保持 Hamilton 方程的形式：
$$\dot{Q}^i = \frac{\partial K}{\partial P_i}, \quad \dot{P}_i = -\frac{\partial K}{\partial Q^i}$$
对某 Hamiltonian $K(Q, P, t)$。

### 源流

```
【等价刻画】
正则变换等价于保持辛形式：
$$\sum_i dP_i \wedge dQ^i = \sum_i dp_i \wedge dq^i$$

【生成函数】
正则变换可由生成函数 $F$ 确定：
- Type 1: $F_1(q, Q, t)$，$p = \partial F_1/\partial q$，$P = -\partial F_1/\partial Q$
- Type 2: $F_2(q, P, t)$，$p = \partial F_2/\partial q$，$Q = \partial F_2/\partial P$
- Type 3, 4 类似

新旧 Hamiltonian 关系：$K = H + \partial F/\partial t$

【无穷小正则变换】
由 Poisson 括号生成：
$$\delta q^i = \epsilon\{q^i, G\}, \quad \delta p_i = \epsilon\{p_i, G\}$$
$G$ 称为生成元。例如 $G = H$ 生成时间演化。
```

---

## Hamilton-Jacobi 方程

### 定义

**Hamilton-Jacobi 方程**：
$$\frac{\partial S}{\partial t} + H\left(q, \frac{\partial S}{\partial q}, t\right) = 0$$

其中 $S(q, t)$ 是 Hamilton 主函数。

### 源流

```
【来源】
考虑作用量作为端点 $q$ 的函数：$S(q, t) = \int_{t_0}^t L \, dt$

沿着真实轨道，$p = \partial S/\partial q$，且 $S$ 满足 H-J 方程。

【与正则变换的联系】
若 $S(q, P, t)$ 是 H-J 方程的完全解（含 $n$ 个积分常数 $P_i$），
则 $Q^i = \partial S/\partial P_i$ 给出一个正则变换使新 Hamiltonian $K = 0$。
故 $Q, P$ 都是常数，问题完全求解。

【与 Schrödinger 方程的联系】
设 $\psi = e^{iS/\hbar}$，则 H-J 方程是 Schrödinger 方程的经典极限（$\hbar \to 0$）。
```

---

## 辛形式与辛流形

### 定义

**辛形式**：$2n$ 维流形 $M$ 上的闭非退化 2-形式 $\omega$：
- 闭：$d\omega = 0$
- 非退化：$\omega^n \neq 0$（处处非零）

**标准辛形式**：在 $\mathbb{R}^{2n}$ 上，
$$\omega = \sum_i dp_i \wedge dq^i$$

### 源流

```
【与 Hamilton 力学的联系】
相空间 $T^*Q$ 自然具有辛结构 $\omega = d\theta$，其中 $\theta = \sum p_i dq^i$ 是 Liouville 1-形式。

Hamilton 向量场 $X_H$ 由 $\iota_{X_H}\omega = dH$ 定义。

【Darboux 定理】
任意辛流形局部都形如 $(\mathbb{R}^{2n}, \sum dp_i \wedge dq^i)$。

这是辛几何与 Riemann 几何的关键差异：辛流形没有局部不变量。

【正则变换的几何意义】
正则变换 = 辛同构（保持 $\omega$ 的微分同胚）

【Lagrangian 子流形】
$n$ 维子流形 $L \subset M^{2n}$，若 $\omega|_L = 0$，称为 Lagrangian 子流形。
例：$q$-空间是 $T^*Q$ 的 Lagrangian 子流形。
```

---

## Liouville 可积性

### 定义

$2n$ 维辛流形上的 Hamiltonian 系统称为 **Liouville 可积**，若存在 $n$ 个独立的守恒量 $I_1, \ldots, I_n$（$I_1 = H$）满足：
$$\{I_i, I_j\} = 0 \quad \forall i, j$$
（对合条件）

### 源流

```
【Liouville-Arnol'd 定理】
若系统 Liouville 可积，且公共能级集 $M_c = \{I_1 = c_1, \ldots, I_n = c_n\}$ 紧致连通，则：
1. $M_c$ 微分同胚于 $n$ 维环面 $T^n$
2. 存在 action-angle 坐标 $(I, \theta)$ 使 $H = H(I)$
3. 运动是拟周期的：$\theta_i(t) = \omega_i t + \theta_i^0$

【例子】
- Kepler 问题：$H$, $\vec{L}^2$, $L_z$ + LRL 向量给出完全可积
- 谐振子：每个方向的能量独立守恒
- Toda 链：Lax 形式给出无穷多守恒量

【与 Hamilton-Jacobi 的联系】
可积系统 $\Leftrightarrow$ Hamilton-Jacobi 方程可分离变量
```

---

## Laplace-Runge-Lenz 向量

### 定义

对 Kepler 问题（$V(r) = -k/r$），**Laplace-Runge-Lenz 向量**：
$$\vec{A} = \frac{\dot{\vec{r}} \times \vec{J}}{k} - \frac{\vec{r}}{r}$$
其中 $\vec{J} = m\vec{r} \times \dot{\vec{r}}$ 是角动量。

### 源流

```
【守恒性】
$\vec{A}$ 是守恒量：$\frac{d\vec{A}}{dt} = 0$

【证明要点】
利用运动方程 $m\ddot{\vec{r}} = -k\vec{r}/r^3$ 和 $\vec{J}$ 守恒，直接计算验证。

【几何意义】
$\vec{A}$ 指向椭圆轨道的近日点方向，其长度 $|\vec{A}| = e$（离心率）。

【轨道方程】
$$\vec{A} \cdot \vec{r} = Ar\cos\theta = \frac{J^2}{mk} - r$$
得
$$r = \frac{J^2/mk}{1 + A\cos\theta}$$
直接证明轨道是圆锥曲线。

【隐藏对称性】
LRL 向量揭示了 Kepler 问题的隐藏 $SO(4)$ 对称性（束缚态）或 $SO(3,1)$ 对称性（散射态）。

这解释了为何氢原子能级只依赖主量子数 $n$（不同 $l$ 简并）。

【Noether 视角】
存在无穷小变换
$$\delta_{\vec{\epsilon}} \vec{r} = \frac{1}{2}(\vec{\epsilon} \times \dot{\vec{r}}) \times \vec{r} + \frac{1}{2}(\vec{\epsilon} \times \vec{r}) \times \dot{\vec{r}}$$
使 $\delta_{\vec{\epsilon}} L$ 是全导数，由 Noether 定理得 $\vec{A}$ 守恒。
```

---

## 刚体与 Euler 方程

### 定义

**刚体**：各点相对距离不变的连续体。

**角速度**：刚体绕定点转动时，$\dot{\vec{r}}_\alpha = \vec{\Omega} \times \vec{r}_\alpha$

**惯性张量**：$I_{ij} = \sum_\alpha m_\alpha (|\vec{r}_\alpha|^2 \delta_{ij} - (r_\alpha)_i (r_\alpha)_j)$

**Euler 方程**（体坐标系）：
$$I_1 \dot{\Omega}_1 = (I_2 - I_3)\Omega_2\Omega_3$$
及其轮换

### Lax 形式

定义矩阵 $\omega_{ij} = \sum_k \epsilon_{ijk}\Omega_k$，$\phi_{ij} = \sum_k \epsilon_{ijk}J_k$，则 Euler 方程可写为
$$\frac{d\phi}{dt} = [\omega, \phi]$$
这是 **Lax 方程**，$\mathrm{Tr}\,\phi^n$ 自动守恒。

引入谱参数 $z$：$L = \Lambda^2 + \phi/z$，$A = z\Lambda + \omega$，则 $\partial_t L = [A, L]$。
