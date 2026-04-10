# PyTorch 最佳实践

本文档供教学时展示规范代码。

---

## Tensor 操作

### 创建

```python
# ✓ 推荐：显式指定 dtype 和 device
x = torch.zeros(3, 4, dtype=torch.float32, device='cuda')

# ✓ 推荐：从已有 tensor 继承属性
y = torch.zeros_like(x)
z = x.new_zeros(5, 6)  # 继承 dtype 和 device

# ✗ 避免：隐式类型（默认 int64 可能不是你想要的）
x = torch.tensor([1, 2, 3])
```

### 视图 vs 拷贝

```python
# 视图操作（共享内存）
y = x.view(2, -1)       # y 和 x 共享数据
y = x.transpose(0, 1)   # 同上
y = x.squeeze()         # 同上

# 拷贝操作
y = x.clone()                  # 深拷贝，保留梯度图
y = x.detach().clone()         # 深拷贝，脱离梯度图

# 确保连续内存（某些操作要求）
x = x.transpose(0, 1).contiguous()
```

---

## nn.Module 编写

### 标准结构

```python
class MyModel(nn.Module):
    def __init__(self, in_dim: int, hidden: int, out_dim: int):
        super().__init__()  # Python 3 风格
        
        # 所有层在 __init__ 中定义
        self.fc1 = nn.Linear(in_dim, hidden)
        self.fc2 = nn.Linear(hidden, out_dim)
        self.norm = nn.LayerNorm(hidden)
        self.dropout = nn.Dropout(0.1)
        
        # 不可训练的常量用 register_buffer
        self.register_buffer('scale', torch.tensor(1.0))
    
    def forward(self, x: torch.Tensor) -> torch.Tensor:
        x = self.fc1(x)
        x = self.norm(x)
        x = F.gelu(x)           # 激活函数用 F.xxx
        x = self.dropout(x)
        x = self.fc2(x)
        return x * self.scale
```

### 动态子模块

```python
# ✓ 正确：使用 ModuleList/ModuleDict
self.layers = nn.ModuleList([
    nn.Linear(dim, dim) for _ in range(n)
])

self.blocks = nn.ModuleDict({
    'encoder': Encoder(...),
    'decoder': Decoder(...),
})

# ✗ 错误：普通 list/dict（参数不会被追踪）
self.layers = [nn.Linear(dim, dim) for _ in range(n)]
```

---

## 训练循环

### 标准模式

```python
model.train()

for epoch in range(num_epochs):
    for batch in dataloader:
        x, y = batch
        x, y = x.to(device), y.to(device)
        
        optimizer.zero_grad()       # 1. 清零梯度
        logits = model(x)           # 2. 前向
        loss = criterion(logits, y) # 3. 计算损失
        loss.backward()             # 4. 反向
        
        # 5. (可选) 梯度裁剪
        torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
        
        optimizer.step()            # 6. 更新参数
```

### 验证模式

```python
model.eval()

with torch.no_grad():
    for batch in val_loader:
        x, y = batch
        x, y = x.to(device), y.to(device)
        logits = model(x)
        # 计算指标...
```

---

## 设备管理

### 设备无关代码

```python
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')

model = model.to(device)
x = x.to(device)
```

### 在模块内创建 tensor

```python
class MyModule(nn.Module):
    def forward(self, x):
        # ✓ 推荐：继承输入的设备
        mask = torch.ones_like(x)
        
        # ✓ 或者用参数的设备
        weight = self.weight
        bias = torch.zeros(10, device=weight.device, dtype=weight.dtype)
        
        # ✗ 避免：硬编码设备
        bad = torch.zeros(10, device='cuda')  # 可能不兼容
```

---

## 检查点与恢复

### 保存

```python
torch.save({
    'epoch': epoch,
    'model_state_dict': model.state_dict(),
    'optimizer_state_dict': optimizer.state_dict(),
    'loss': loss,
}, 'checkpoint.pt')
```

### 加载

```python
checkpoint = torch.load('checkpoint.pt')
model.load_state_dict(checkpoint['model_state_dict'])
optimizer.load_state_dict(checkpoint['optimizer_state_dict'])
epoch = checkpoint['epoch']
```
