---
aliases:
  - "F025 处理退款回调"
  - "handle_refund_callback"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/电商系统"
keywords:
  - "退款回调"
  - "状态更新"
  - "恢复库存"
---

# 案例编号：F025

# 函数名称：handle_refund_callback()

---

## 1. 业务需求

支付平台通知退款成功后，系统更新退款单和订单状态。

---

## 2. 示例代码

```python
def handle_refund_callback(callback_data):
    if not payment_api.verify_signature(callback_data):
        return "signature error"

    refund = db.find_refund(callback_data["refund_id"])
    if not refund:
        return "refund not found"

    if refund["status"] == "success":
        return "success"

    order = db.find_order(refund["order_id"])
    with db.transaction():
        refund["status"] = "success"
        refund["refund_no"] = callback_data["refund_no"]
        db.update_refund(refund)
        order["status"] = "refunded"
        db.update_order(order)

    return "success"
```

## 3. 中文代码流程图

输入：退款平台回调数据

↓

查询：查询退款单和订单

↓

判断：签名是否正确、退款单是否存在、是否已处理

↓

处理：事务内更新退款单和订单状态

↓

数据变化：退款单 success，订单 refunded

↓

输出：success 或错误标记

## 4. 代码扫描分析

输入是什么？退款回调参数。

数据来自哪里？支付平台退款通知。

核心判断在哪里？验签和退款单状态。

修改了什么数据？退款单状态、退款流水号、订单状态。

返回什么结果？回调处理结果。

## 5. 对应母模式

- 外部接口模式
- 状态迁移模式
- 数据库存储模式

## 6. 对应组合模式

- P095 支付回调-验签-更新订单
- P059 数据库事务-失败回滚
- P008 状态读取-状态判断-状态改变

## 7. 中文动作画面

像退款平台寄来通知，财务先验印章，再把退款单盖成功章，同时把订单档案改成已退款。

## 8. 反向设计

如果需求是：“我要处理退款成功回调”

需要：

- 数据：退款回调、退款单、订单
- 判断：签名、退款单存在、是否重复回调
- 组合模式：回调验签、事务更新、状态迁移
- 核心代码：`verify_signature`, `db.find`, `if`, `transaction`, `db.update`

