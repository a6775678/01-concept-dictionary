---
aliases:
  - "F019 修改订单地址"
  - "update_order_address"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/电商系统"
keywords:
  - "订单地址"
  - "状态判断"
  - "更新订单"
---

# 案例编号：F019

# 函数名称：update_order_address()

---

## 1. 业务需求

用户在订单发货前修改收货地址。

---

## 2. 示例代码

```python
def update_order_address(user_id, order_id, address):
    order = db.find_order(order_id)
    if not order or order["user_id"] != user_id:
        return {"success": False, "message": "订单不存在"}

    if order["status"] not in ["created", "paid"]:
        return {"success": False, "message": "当前状态不能修改地址"}

    old_address = order.get("address")
    order["address"] = address
    db.update_order(order)
    logging.info(f"订单地址修改 order_id={order_id} {old_address}->{address}")
    return {"success": True, "data": order}
```

## 3. 中文代码流程图

输入：用户 ID、订单 ID、新地址

↓

查询：查询订单

↓

判断：订单是否属于当前用户、状态是否允许修改

↓

处理：替换地址字段，记录修改日志

↓

数据变化：订单地址发生变化

↓

输出：更新后的订单或失败原因

## 4. 代码扫描分析

输入是什么？用户 ID、订单 ID、新地址。

数据来自哪里？订单详情页修改地址请求。

核心判断在哪里？订单归属和状态判断。

修改了什么数据？订单 address 字段。

返回什么结果？更新后的订单或错误提示。

## 5. 对应母模式

- 修改模式
- 状态迁移模式
- 日志监控模式

## 6. 对应组合模式

- P005 查询-修改-更新
- P027 状态机-合法迁移
- P048 修改字段-记录操作日志

## 7. 中文动作画面

像订单还没发货前，客户拿着订单来改收货地址，工作人员先确认订单归属和状态，再改档案并记录旧地址。

## 8. 反向设计

如果需求是：“我要修改订单地址”

需要：

- 数据：用户 ID、订单 ID、新地址
- 判断：订单是否存在、是否本人订单、是否未发货
- 组合模式：查询修改更新、状态判断、操作日志
- 核心代码：`db.find`, `if`, `not in`, `order["address"]`, `logging`

