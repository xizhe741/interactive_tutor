# PyTorch 常见陷阱

本文档收集常见错误和误区，供教学时作为"调试型练习"素材。

---

## 陷阱 1：忘记 train() / eval()

### 现象

验证集准确率波动大，或 Dropout 层在推理时仍生效。

### 原因

```python
# Dropout 行为
model.train()  # Dropout 生效，随机丢弃
model.eval()   # Dropout 关闭，全部保留

# BatchNorm 行为
model.train()  # 用当前 batch 的均值/方差
model.eval()   # 用 running 统计量
```

### 修复

```python
# 训练时
model.train()
for batch in train_loader:
    ...

# 验证时
model.eval()
with torch.no_grad():
    for batch in val_loader:
        ...
```

---

## 陷阱 2：梯度累积（忘记 zero_grad）

### 现象

Loss 发散或行为异常。

### 原因

PyTorch 默认**累加**梯度，不会自动清零。

```python
# 错误代码
for batch in dataloader:
    loss = model(batch)
    loss.backward()      # 梯度累加到已有值上！
    optimizer.step()
```

### 修复

```python
for batch in dataloader:
    optimizer.zero_grad()  # 必须在 forward 之前
    loss = model(batch)
    loss.backward()
    optimizer.step()

# 更高效的写法
optimizer.zero_grad(set_to_none=True)
```

---

## 陷阱 3：detach vs clone 混淆

### detach()

```python
y = x.detach()
# y 脱离计算图
# y 与 x 共享数据（修改 y 会影响 x）
```

### clone()

```python
y = x.clone()
# y 是深拷贝
# y 仍在计算图中（y.backward() 会传到 x）
```

### 完全独立

```python
y = x.detach().clone()
# 脱离计算图 + 数据独立
```

### 典型错误

```python
# 想保存中间结果但破坏了梯度
hidden = model.hidden.detach()  # 如果后面还要 backward，图断了
```

---

## 陷阱 4：原地操作破坏计算图

### 现象

```
RuntimeError: one of the variables needed for gradient computation 
has been modified by an inplace operation
```

### 原因

```python
x = torch.randn(3, requires_grad=True)
y = x ** 2
x.add_(1)       # 原地修改 x，但 y 的梯度计算需要原来的 x
y.backward()    # 报错！
```

### 修复

```python
x = torch.randn(3, requires_grad=True)
y = x ** 2
x = x + 1       # 创建新 tensor，不影响原 x
y.backward()    # 正常
```

---

## 陷阱 5：索引返回视图

### 现象

修改切片意外影响原 tensor。

### 原因

```python
x = torch.randn(5, 3)
row = x[0]          # row 是 x 的视图
row[0] = 999        # x[0, 0] 也变成 999！
```

### 修复

```python
row = x[0].clone()  # 独立副本
row[0] = 999        # 不影响 x
```

---

## 陷阱 6：ModuleList vs Python list

### 现象

```python
model.parameters()  # 返回空或缺少部分参数
```

### 原因

```python
class Bad(nn.Module):
    def __init__(self):
        super().__init__()
        self.layers = [nn.Linear(10, 10) for _ in range(3)]  # 普通 list

# self.layers 中的参数不会被注册！
list(model.parameters())  # 空
```

### 修复

```python
class Good(nn.Module):
    def __init__(self):
        super().__init__()
        self.layers = nn.ModuleList([
            nn.Linear(10, 10) for _ in range(3)
        ])

list(model.parameters())  # 包含所有层的参数
```

---

## 陷阱 7：to(device) 不是原地操作

### 现象

Tensor 仍在 CPU。

### 原因

```python
x = torch.randn(3)
x.to('cuda')       # 返回新 tensor，原 x 不变
print(x.device)    # cpu
```

### 修复

```python
x = x.to('cuda')   # 必须接收返回值
# 或
x = torch.randn(3, device='cuda')  # 直接创建在 GPU
```

---

## 陷阱 8：requires_grad 的传播

### 现象

期望有梯度的 tensor 没有梯度。

### 原因

```python
x = torch.randn(3, requires_grad=True)
y = x.numpy()              # numpy 数组没有梯度
z = torch.from_numpy(y)    # z.requires_grad = False
```

### 修复

```python
x = torch.randn(3, requires_grad=True)
y = x.detach().numpy()     # 明确脱离梯度图
# 或者保持在 PyTorch 中操作
```

---

## 陷阱 9：loss.item() 在循环中累积图

### 现象

内存持续增长。

### 原因

```python
total_loss = 0
for batch in dataloader:
    loss = model(batch)
    total_loss += loss     # loss 带计算图，累加会保留所有图！
```

### 修复

```python
total_loss = 0
for batch in dataloader:
    loss = model(batch)
    total_loss += loss.item()  # .item() 取标量，不带图
```

---

## 陷阱 10：DataLoader 的 num_workers 与 CUDA

### 现象

多进程加载数据时 CUDA 报错。

### 原因

```python
# 在 worker 进程中使用 CUDA tensor 会出问题
dataset = MyDataset()  # 如果 __getitem__ 返回 CUDA tensor
loader = DataLoader(dataset, num_workers=4)
```

### 修复

```python
# __getitem__ 只返回 CPU tensor
# 在训练循环中移动到 GPU
for x, y in loader:
    x, y = x.to(device), y.to(device)
```
