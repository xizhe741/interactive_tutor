# PyTorch 知识依赖图

本文档定义 PyTorch 学习路径的前置依赖关系。

---

## 核心路径

```
Python 基础
    │
    ├── 变量、函数、类
    ├── 列表推导式
    └── 装饰器（@property 等）
    │
    ▼
NumPy 基础
    │
    ├── ndarray 创建与索引
    ├── 广播机制
    └── 向量化操作
    │
    ▼
┌───────────────────────────────────────────┐
│              torch.Tensor                  │
│  ├── 创建：zeros, randn, from_numpy        │
│  ├── 属性：shape, dtype, device            │
│  ├── 索引：与 NumPy 相同                   │
│  └── 设备移动：.to('cuda')                 │
└───────────────────────────────────────────┘
    │
    ▼
┌───────────────────────────────────────────┐
│              autograd                      │
│  ├── requires_grad                         │
│  ├── 计算图概念                            │
│  ├── backward()                            │
│  └── 梯度累积与清零                        │
└───────────────────────────────────────────┘
    │
    ▼
┌───────────────────────────────────────────┐
│              nn.Module                     │
│  ├── __init__ 与 forward                   │
│  ├── 参数注册（Linear, Conv2d...）         │
│  ├── ModuleList / ModuleDict               │
│  └── train() / eval()                      │
└───────────────────────────────────────────┘
    │
    ▼
┌───────────────────────────────────────────┐
│              训练循环                       │
│  ├── DataLoader                            │
│  ├── Optimizer (SGD, Adam)                 │
│  ├── Loss Functions                        │
│  └── 标准训练模式                          │
└───────────────────────────────────────────┘
    │
    ├─────────────────┬─────────────────┐
    ▼                 ▼                 ▼
高级模块           调试与优化        分布式训练
├── Transformer    ├── torch.compile  ├── DDP
├── 自定义层       ├── Profiler       └── FSDP
└── 自定义 Loss    └── 混合精度
```

---

## 各节点前置要求

| 知识点 | 前置要求 |
|--------|----------|
| torch.Tensor | Python 基础, NumPy ndarray |
| autograd | torch.Tensor, 链式法则(数学) |
| nn.Module | autograd, Python 类 |
| 训练循环 | nn.Module, 优化算法(数学) |
| DataLoader | Python 迭代器, 训练循环 |
| 自定义 autograd.Function | autograd 深入, 链式法则推导 |
| torch.compile | 训练循环, 计算图概念 |
| DDP | 训练循环, 多进程基础 |

---

## 常见跳跃点（需要补课的情况）

### 情况 1：直接学 nn.Module 但不懂 autograd

**症状**：不理解为什么需要 `optimizer.zero_grad()`

**补课路径**：
```
autograd 基础 → 梯度累积机制 → 回到训练循环
```

### 情况 2：直接学 Transformer 但不懂 Attention

**症状**：能调用但不会调试或修改

**补课路径**：
```
矩阵乘法 → scaled dot-product → Multi-Head → Transformer Block
```

### 情况 3：直接学分布式但不懂单机训练

**症状**：报错完全看不懂

**补课路径**：
```
标准训练循环 → 设备管理 → 数据并行概念 → DDP
```

---

## 使用方式

教学时：
1. 确定用户想学的目标节点
2. 追溯其前置依赖
3. 检查用户是否具备前置知识
4. 若缺失，先补充前置节点
