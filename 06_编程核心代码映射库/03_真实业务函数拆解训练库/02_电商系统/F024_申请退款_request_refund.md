---
aliases:
  - "F024 申请退款"
  - "request_refund"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/电商系统"
keywords:
  - "退款"
  - "售后"
  - "订单状态"
---

# 案例编号：F024

# 函数名称：request_refund()

---

## 1. 业务需求

用户对已支付未完成的订单申请退款，系统创建退款记录。

---

## 2. 示例代码

```python
def request_refund(user_id, order_id, reason):
    order = db.find_order(order_id)
    if not order or order["user_id"] != user_id:
        return {"success": False, "message": "订单不存在"}

    if order["status"] not in ["paid", "shipped"]:
        return {"success": False, "message": "当前订单不能退款"}

    exists = db.find_refund_by_order(order_id)
    if exists and exists["status"] in ["pending", "approved"]:
        return {"success": False, "message": "退款已申请"}

    refund = {
        "order_id": order_id,
        "amount": order["amount"],
        "reason": reason,
        "status": "pending"
    }
    refund_id = db.insert_refund(refund)
    return {"success": True, "refund_id": refund_id}
```

## 3. 中文代码流程图

输入：用户 ID、订单 ID、退款原因

↓

查询：查询订单和已有退款单

↓

判断：订单是否存在、状态是否可退款、是否重复申请

↓

处理：创建退款记录，状态为 pending

↓

数据变化：新增一条退款申请

↓

输出：退款单 ID 或失败原因

## 4. 代码扫描分析

输入是什么？用户 ID、订单 ID、退款原因。

数据来自哪里？订单售后页面。

核心判断在哪里？订单状态和是否已有进行中的退款。

修改了什么数据？新增退款记录。

返回什么结果？refund_id 或错误提示。

## 5. 对应母模式

- 创建模式
- 状态迁移模式
- 验证模式

## 6. 对应组合模式

- P041 唯一性检查-创建对象
- P019 数据库新增-返回ID
- P027 状态机-合法迁移
- P055 幂等检查-防重复提交

## 7. 中文动作画面

像顾客来售后窗口申请退款，工作人员先看订单是否能退、有没有正在处理的退款单，再新建一张退款申请。

## 8. 反向设计

如果需求是：“我要申请退款”

需要：

- 数据：用户 ID、订单 ID、退款原因、订单金额
- 判断：订单归属、订单状态、是否重复申请
- 组合模式：唯一性检查、创建记录、状态判断、防重复提交
- 核心代码：`db.find`, `if`, `not in`, `dict`, `db.insert`

