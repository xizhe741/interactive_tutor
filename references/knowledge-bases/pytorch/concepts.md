# PyTorch 概念知识库

本文档提供 PyTorch 核心概念的定义、源流和典范例子。
供教学时作为素材引用。

---

## torch.Tensor

### 定义

多维数组，存储同质数据，支持 GPU 加速和自动微分。

### 源流

```
【问题背景】
NumPy ndarray 缺少两个关键能力：
1. GPU 计算支持
2. 自动微分（深度学习必需）

【历史演化】
- Torch (Lua)：2002年，支持 GPU 但用 Lua
- Theano：计算图方式，但静态图难调试
- TensorFlow 1.x：同样是静态图

【当前实现】
PyTorch Tensor (2016)：
- 动态计算图（define-by-run）
- 与 NumPy 高度兼容的 API
- .to(device) 无缝切换 CPU/GPU
- requires_grad 开启自动微分

【未来方向】
- torch.compile：JIT 编译优化
- DTensor：分布式张量
```

### 例子

**例子 1：与 ndarray 的互操作**
```python
import numpy as np
import torch

a = np.array([1, 2, 3])
t = torch.from_numpy(a)      # 共享内存
t_copy = torch.tensor(a)     # 独立拷贝
back = t.numpy()             # 转回 numpy
```
→ 体现：设计决策是最大化与 NumPy 生态兼容

**例子 2：设备透明**
```python
x = torch.randn(3, 4)
x_gpu = x.to('cuda')         # 移动到 GPU
y = x_gpu * 2                # 计算发生在 GPU
y_cpu = y.to('cpu')          # 移回 CPU
```
→ 体现：同一套 API，设备切换只需 `.to()`

---

## autograd（自动微分）

### 定义

自动计算张量运算的梯度，通过记录前向操作构建计算图，反向时沿图传播梯度。

### 源流

```
【问题背景】
训练神经网络需要计算损失对每个参数的梯度。
手动推导 + 实现：
- 容易出错
- 修改网络结构需重新推导

【历史演化】
- 符号微分（Mathematica）：精确但表达式爆炸
- 数值微分（有限差分）：简单但慢且不稳定
- 手动反向传播：每个层单独写 backward

【当前实现】
自动微分（Automatic Differentiation）：
- 前向时记录操作到计算图
- 反向时应用链式法则
- PyTorch 用动态图（每次 forward 新建图）

【未来方向】
- torch.func：函数式变换（vmap, grad）
- 高阶导数优化
```

### 例子

**例子 1：基础梯度计算**
```python
x = torch.tensor([2.0], requires_grad=True)
y = x ** 2 + 3 * x
y.backward()
print(x.grad)  # tensor([7.]) 即 dy/dx = 2x + 3 = 7
```
→ 体现：用户只写前向，反向自动完成

**例子 2：计算图的动态性**
```python
x = torch.randn(3, requires_grad=True)
if x.sum() > 0:
    y = x * 2
else:
    y = x * 3
y.sum().backward()  # 梯度取决于运行时条件
```
→ 体现：图在运行时构建，支持条件分支

### 边界

- `torch.no_grad()` 内不记录计算图
- `.detach()` 返回脱离图的 tensor
- 原地操作（`x.add_(1)`）可能破坏图

---

## nn.Module

### 定义

神经网络模块的基类，管理参数、子模块和前向计算。

### 源流

```
【问题背景】
神经网络由多个层组成，需要：
1. 统一管理所有可训练参数
2. 组合嵌套多个子模块
3. 方便地切换 train/eval 模式、移动设备

【当前实现】
nn.Module 提供：
- __init__：定义层结构
- forward：定义计算流程
- parameters()：递归收集所有参数
- to(device)：递归移动所有参数和 buffer
- train()/eval()：递归切换模式
```

### 例子

**例子 1：基础结构**
```python
class MLP(nn.Module):
    def __init__(self, in_dim, hidden_dim, out_dim):
        super().__init__()
        self.fc1 = nn.Linear(in_dim, hidden_dim)
        self.fc2 = nn.Linear(hidden_dim, out_dim)
    
    def forward(self, x):
        x = F.relu(self.fc1(x))
        return self.fc2(x)
```
→ 体现：`__init__` 定义结构，`forward` 定义计算

**例子 2：参数自动注册**
```python
model = MLP(10, 20, 5)
for name, param in model.named_parameters():
    print(name, param.shape)
# fc1.weight torch.Size([20, 10])
# fc1.bias torch.Size([20])
# fc2.weight torch.Size([5, 20])
# fc2.bias torch.Size([5])
```
→ 体现：赋值为 `nn.Module` 或 `nn.Parameter` 的属性自动注册

### 边界

- 用普通 list/dict 存放子模块 → 参数不会被追踪
- 必须用 `nn.ModuleList` / `nn.ModuleDict`

---

## 广播机制（Broadcasting）

### 定义

当两个 tensor 形状不完全匹配时，自动扩展较小的 tensor 以匹配较大的，无需显式复制数据。

### 源流

```
【问题背景】
常见操作如"给每行加一个偏置向量"：
- 手动扩展：bias = bias.unsqueeze(0).expand(B, -1)
- 冗余且易错

【当前实现】
继承自 NumPy 的广播规则：
1. 从右向左对齐维度
2. 维度为 1 可以扩展到任意大小
3. 缺失的维度视为 1
```

### 例子

**例子 1：向量 + 矩阵**
```python
x = torch.randn(3, 4)      # shape: (3, 4)
bias = torch.randn(4)      # shape: (4,) → 视为 (1, 4)
result = x + bias          # shape: (3, 4)
```
→ bias 沿第 0 维广播

**例子 2：外积**
```python
a = torch.tensor([1, 2, 3])           # shape: (3,)
b = torch.tensor([10, 20])            # shape: (2,)
outer = a.unsqueeze(1) * b.unsqueeze(0)  # (3,1) * (1,2) → (3,2)
```
→ 利用广播实现外积

### 边界

```python
a = torch.randn(3, 4)
b = torch.randn(2, 4)
# a + b → RuntimeError: 3 和 2 都不是 1，无法广播
```
