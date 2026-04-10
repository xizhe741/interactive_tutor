# 经典力学常见误区

本文档记录学习分析力学时的常见误解和陷阱。

---

## Lagrangian 力学

### 误区 1：$L = K - V$ 是定义

**错误理解**：Lagrangian 必须等于动能减势能。

**正确理解**：$L = K - V$ 只对特定系统成立。一般地，Lagrangian 是任何使运动方程正确的函数。例如：
- 带电粒子在电磁场中：$L = \frac{1}{2}m\dot{x}^2 - Q\phi + Q\vec{A} \cdot \dot{\vec{x}}$，势能项依赖速度
- 相对论粒子：$L = -mc^2\sqrt{1 - v^2/c^2}$，不能分解为 $K - V$

### 误区 2：变分只考虑路径变形

**错误理解**：$\delta q$ 只是路径的"横向"变形。

**正确理解**：变分是泛函空间中的方向导数。$\delta S$ 测量的是沿 $\gamma$ 方向的变化率：
$$\delta S = \frac{d}{ds}\Big|_{s=0} S[q + s\gamma]$$
理解为"向 $\gamma$ 方向走一小步后作用量的变化"。

### 误区 3：广义坐标可以随意选取

**错误理解**：任何参数化都可以作为广义坐标。

**正确理解**：广义坐标必须：
1. 足以唯一确定系统状态
2. 相互独立
3. 满足约束条件

例如，对单摆，$(x, y)$ 不是好的广义坐标（不独立），$\theta$ 才是。

---

## Noether 定理

### 误区 4：$\delta L = 0$ 才是对称性

**错误理解**：只有 Lagrangian 严格不变才有对称性。

**正确理解**：$\delta L = \frac{dl}{dt}$（全导数）也算对称性！
- 例如时间平移：$\delta L = \frac{d}{dt}(K - V) \neq 0$，但 $\delta L = \frac{dL}{dt}$
- 只要变分是全导数，就有守恒量

### 误区 5：守恒量只来自对称性

**错误理解**：所有守恒量都来自 Noether 定理。

**正确理解**：
- Noether 定理：连续对称性 → 守恒量
- 但某些守恒量来自系统的特殊结构（如 LRL 向量对应"隐藏对称性"）
- 离散对称性不产生守恒量（但产生选择定则）

---

## Legendre 变换

### 误区 6：Legendre 变换总是存在

**错误理解**：任何 Lagrangian 都能做 Legendre 变换得到 Hamiltonian。

**正确理解**：Legendre 变换需要 $L$ 关于 $\dot{q}$ 是凸的（Hessian $\frac{\partial^2 L}{\partial \dot{q}^i \partial \dot{q}^j}$ 正定）。
- 对普通力学系统，动能项保证这一点
- 但奇异 Lagrangian（如规范场论）需要 Dirac 约束分析

### 误区 7：$H$ 就是能量

**错误理解**：Hamiltonian 等于总能量。

**正确理解**：$H = E$ 需要：
1. $L$ 不显含时间
2. 势能不依赖速度
3. 动能是速度的二次型

反例：
- $L$ 显含 $t$：$H$ 守恒但不等于 $E$
- 相对论：$H = \gamma mc^2$（包含静能）

---

## Hamilton 力学

### 误区 8：$(q, p)$ 和 $(q, \dot{q})$ 只是记号不同

**错误理解**：Hamilton 力学只是 Lagrangian 力学的改写。

**正确理解**：它们是不同的几何对象：
- $(q, \dot{q}) \in TQ$：切丛（速度是切向量）
- $(q, p) \in T^*Q$：余切丛（动量是余切向量）

Legendre 变换 $\mathbb{F}L: TQ \to T^*Q$ 建立它们的联系。

### 误区 9：Poisson 括号只是计算工具

**错误理解**：$\{f, g\}$ 只是一种简化记号。

**正确理解**：Poisson 括号具有深刻的代数和几何意义：
- 代数：使 $C^\infty(M)$ 成为 Lie 代数
- 几何：由辛形式 $\omega$ 诱导
- 量子化：$\{f, g\} \to \frac{1}{i\hbar}[\hat{f}, \hat{g}]$

---

## 正则变换

### 误区 10：保持 $\{q, p\} = 1$ 就是正则变换

**错误理解**：只要基本括号不变，变换就是正则的。

**正确理解**：正则变换保持**所有** Poisson 括号：
$$\{F, G\}_{q,p} = \{F, G\}_{Q,P}$$
对任意 $F, G$。

等价刻画：保持辛形式 $\sum dp_i \wedge dq^i$。

### 误区 11：生成函数总存在

**错误理解**：任何正则变换都有生成函数。

**正确理解**：生成函数存在需要"混合条件"：
- $F_1(q, Q)$ 存在当 $q, Q$ 独立
- $F_2(q, P)$ 存在当 $q, P$ 独立
- 恒等变换 $(Q, P) = (q, p)$ 没有 $F_1$ 型生成函数

---

## Hamilton-Jacobi 方程

### 误区 12：H-J 方程是运动方程

**错误理解**：解 H-J 方程等同于解 Hamilton 方程。

**正确理解**：H-J 方程是关于**主函数** $S$ 的 PDE，而非关于 $q(t)$ 的 ODE。

- H-J 方程的解 $S(q, \alpha, t)$ 定义一族正则变换
- 从 $S$ 可以构造出 $q(t)$，但需要额外的代数运算

### 误区 13：分离变量总是可行

**错误理解**：H-J 方程在合适坐标下都能分离变量。

**正确理解**：H-J 方程可分离 $\Leftrightarrow$ 系统 Liouville 可积。
- 大多数系统不可积（混沌）
- 可分离是非常特殊的性质

---

## 辛几何

### 误区 14：辛流形有曲率

**错误理解**：辛流形像 Riemann 流形一样有局部不变量。

**正确理解**：Darboux 定理说所有辛流形**局部**都一样：
$$(M, \omega) \cong_{\text{局部}} (\mathbb{R}^{2n}, \sum dp_i \wedge dq^i)$$

辛几何的不变量是**整体**的（如辛容量、Gromov-Witten 不变量）。

### 误区 15：正则变换保体积等价于正则

**错误理解**：保相空间体积的变换就是正则变换。

**正确理解**：
- 正则变换保 $\omega = \sum dp_i \wedge dq^i$
- 保体积只要求保 $\omega^n$（顶形式）
- 保体积是必要条件，不是充分条件

例如：$(q, p) \mapsto (2q, p/2)$ 保体积但不正则。

---

## 可积性

### 误区 16：有 $n$ 个守恒量就可积

**错误理解**：$2n$ 维相空间中有 $n$ 个守恒量就 Liouville 可积。

**正确理解**：守恒量还需满足：
1. **函数独立**：$dI_1 \wedge \cdots \wedge dI_n \neq 0$
2. **对合**：$\{I_i, I_j\} = 0$

例如：Kepler 问题中 $L_x, L_y, L_z$ 不对合（$\{L_x, L_y\} = L_z$），不能直接用于 Liouville 定理。

### 误区 17：可积系统完全可解

**错误理解**：Liouville 可积意味着能写出 $q(t)$ 的解析表达式。

**正确理解**：Liouville 定理保证：
1. 轨道约束在环面 $T^n$ 上
2. 运动是拟周期的
3. 存在 action-angle 变量

但**实际求解**（如椭圆积分）可能非常复杂。

---

## 计算陷阱

### 陷阱 1：混淆偏导数和全导数

在 $\frac{df}{dt} = \{f, H\} + \frac{\partial f}{\partial t}$ 中：
- $\frac{df}{dt}$ 是沿轨道的全导数
- $\frac{\partial f}{\partial t}$ 是 $q, p$ 固定时的偏导数

### 陷阱 2：Poisson 括号中变量的独立性

计算 $\{f, g\}$ 时，$q$ 和 $p$ 是独立变量：
$$\frac{\partial}{\partial q^i}p_j = 0, \quad \frac{\partial}{\partial p_i}q^j = 0$$

### 陷阱 3：循环坐标的识别

$q^i$ 是循环坐标要求 $\frac{\partial L}{\partial q^i} = 0$，不是 $\frac{\partial H}{\partial q^i} = 0$！

（实际上两者等价，但概念上 Lagrangian 定义更直接。）

### 陷阱 4：Legendre 变换后的时间依赖

$H(q, p, t) = p\dot{q} - L(q, \dot{q}, t)$ 中，$\dot{q}$ 要用 $p = \partial L/\partial \dot{q}$ 的逆 $\dot{q}(q, p)$ 代入。

如果 $L$ 显含 $t$，$H$ 也显含 $t$，且 $K = H + \partial F/\partial t$。
