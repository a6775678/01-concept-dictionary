---
aliases:
  - "F020 取消订单"
  - "cancel_order"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/电商系统"
keywords:
  - "取消订单"
  - "状态流转"
  - "恢复库存"
---

# 案例编号：F020

# 函数名称：cancel_order()

---

## 1. 业务需求

用户取消未发货订单，系统修改订单状态并恢复库存。

---

## 2. 示例代码

```python
def cancel_order(user_id, order_id, reason):
    order = db.find_order(order_id)
    if not order or order["user_id"] != user_id:
        return {"success": False, "message": "订单不存在"}

    if order["status"] not in ["created", "paid"]:
        return {"success": False, "message": "订单不能取消"}

    items = db.find_order_items(order_id)
    with db.transaction():
        order["status"] = "cancelled"
        order["cancel_reason"] = reason or "用户取消"
        db.update_order(order)
        for item in items:
            db.increase_stock(item["product_id"], item["count"])

    logging.info(f"订单取消 order_id={order_id}")
    return {"success": True, "message": "订单已取消"}
```

## 3. 中文代码流程图

输入：用户 ID、订单 ID、取消原因

↓

查询：查询订单和订单明细

↓

判断：订单是否属于用户、状态是否允许取消

↓

处理：事务内修改订单状态，逐项恢复库存

↓

数据变化：订单变为 cancelled，库存增加

↓

输出：取消成功或失败原因

## 4. 代码扫描分析

输入是什么？用户 ID、订单 ID、取消原因。

数据来自哪里？订单详情页取消按钮。

核心判断在哪里？订单归属和状态是否允许取消。

修改了什么数据？订单状态、取消原因、商品库存。

返回什么结果？取消成功或错误提示。

## 5. 对应母模式

- 状态迁移模式
- 数据库存储模式
- 异常恢复模式

## 6. 对应组合模式

- P027 状态机-合法迁移
- P047 创建主表-创建明细-事务
- P094 库存检查-扣减-失败恢复
- P061 日志上下文-关键节点记录

## 7. 中文动作画面

像客户来取消未发货订单，工作人员先确认订单还能取消，再给订单盖“已取消”章，并把已占用的货放回仓库。

## 8. 反向设计

如果需求是：“我要取消订单并恢复库存”

需要：

- 数据：用户 ID、订单 ID、订单明细、取消原因
- 判断：订单是否本人、状态是否可取消
- 组合模式：状态迁移、事务处理、库存恢复、日志记录
- 核心代码：`if`, `not in`, `transaction`, `for`, `update`, `increase_stock`

