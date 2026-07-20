---
aliases:
  - "F041 合并用户订单"
  - "merge_user_orders"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/数据处理"
keywords:
  - "数据合并"
  - "用户订单"
  - "映射"
---

# 案例编号：F041

# 函数名称：merge_user_orders()

---

## 1. 业务需求

把用户列表和订单列表按用户 ID 合并，生成用户订单概览。

---

## 2. 示例代码

```python
def merge_user_orders(users, orders):
    user_map = {}
    for user in users:
        user_map[user["id"]] = {
            "user_id": user["id"],
            "name": user["nickname"],
            "orders": []
        }

    for order in orders:
        user_info = user_map.get(order["user_id"])
        if not user_info:
            continue
        user_info["orders"].append({
            "order_id": order["id"],
            "amount": order["amount"]
        })

    return list(user_map.values())
```

## 3. 中文代码流程图

输入：用户列表、订单列表

↓

查询：不查外部数据，按 user_id 找本地映射

↓

判断：订单对应用户是否存在

↓

处理：先建用户映射，再把订单挂到用户下面

↓

数据变化：两组列表合并成用户订单结构

↓

输出：用户订单概览列表

## 4. 代码扫描分析

输入是什么？users 和 orders。

数据来自哪里？数据库查询结果或报表任务。

核心判断在哪里？`if not user_info`。

修改了什么数据？临时 user_map。

返回什么结果？合并后的用户订单列表。

## 5. 对应母模式

- 数据转换模式
- 查询模式

## 6. 对应组合模式

- P034 两组数据合并-生成映射
- P031 字段映射-生成新字典
- P035 嵌套数据展开-生成平铺列表

## 7. 中文动作画面

像先按用户编号做档案夹，再把每张订单小票塞进对应用户的夹子里。

## 8. 反向设计

如果需求是：“我要把用户和订单按 ID 合并”

需要：

- 数据：用户 ID、订单 user_id、订单金额
- 判断：订单是否能找到对应用户
- 组合模式：映射表、数据合并、字段映射
- 核心代码：`dict`, `for`, `get`, `continue`, `append`

