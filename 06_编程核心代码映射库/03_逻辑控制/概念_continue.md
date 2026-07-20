---
aliases:
  - "continue"
  - "跳过本次"
tags:
  - "概念字典/编程核心代码"
  - "代码原子/逻辑控制"
keywords:
  - "跳过"
  - "过滤"
  - "下一轮"
---

# continue

## 1. 一句话解释

continue 是跳过本次循环，直接处理下一个。

## 2. 代码形状

```python
for order in orders:
    if order["status"] == "cancelled":
        continue
    process(order)
```

## 3. 中文动作画面

像看到取消订单就先放一边，继续处理下一张订单。

## 4. 程序行为

程序跳过本轮剩余代码，进入下一轮循环。

## 5. 业务用途

常用于跳过无效数据、过滤取消订单、忽略异常记录。

## 6. 常见组合

`for`, `while`, `if`

## 7. 出现位置

- 跳过无效数据
- 跳过取消订单
- 忽略不符合条件的记录

## 8. 反向预测

需求：需求里出现“这个不要，继续下一个”

想到：for + if + continue
