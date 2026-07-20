---
aliases:
  - "F028 确认收货"
  - "confirm_receipt"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/电商系统"
keywords:
  - "确认收货"
  - "订单完成"
  - "状态迁移"
---

# 案例编号：F028

# 函数名称：confirm_receipt()

---

## 1. 业务需求

用户确认已收到商品，系统把订单状态改为已完成。

---

## 2. 示例代码

```python
def confirm_receipt(user_id, order_id):
    order = db.find_order(order_id)
    if not order or order["user_id"] != user_id:
        return {"success": False, "message": "订单不存在"}

    if order["status"] != "shipped":
        return {"success": False, "message": "订单不能确认收货"}

    order["status"] = "completed"
    order["completed_at"] = now()
    db.update_order(order)

    points = int(order["amount"] / 10)
    user_service.add_points(user_id, points)
    return {"success": True, "message": "确认收货成功"}
```

## 3. 中文代码流程图

输入：用户 ID、订单 ID

↓

查询：查询订单

↓

判断：订单是否属于用户、状态是否为 shipped

↓

处理：订单改为 completed，发放积分

↓

数据变化：订单完成时间写入，用户积分增加

↓

输出：确认收货结果

## 4. 代码扫描分析

输入是什么？用户 ID 和订单 ID。

数据来自哪里？订单详情确认收货按钮。

核心判断在哪里？订单归属和状态是否 shipped。

修改了什么数据？订单状态、完成时间、用户积分。

返回什么结果？确认成功或错误提示。

## 5. 对应母模式

- 状态迁移模式
- 修改模式
- 输入-处理-输出模式

## 6. 对应组合模式

- P008 状态读取-状态判断-状态改变
- P054 额度检查-扣减额度
- P100 主流程编排-多个步骤串联

## 7. 中文动作画面

像顾客签收包裹后，订单档案从“已发货”移到“已完成”，会员积分本也加上一笔。

## 8. 反向设计

如果需求是：“我要确认收货”

需要：

- 数据：用户 ID、订单 ID、订单金额
- 判断：订单归属、状态 shipped
- 组合模式：状态迁移、积分修改、主流程编排
- 核心代码：`db.find`, `if`, `status`, `db.update`, `add_points`

