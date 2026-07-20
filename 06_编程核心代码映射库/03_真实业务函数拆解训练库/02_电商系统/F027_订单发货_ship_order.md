---
aliases:
  - "F027 订单发货"
  - "ship_order"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/电商系统"
keywords:
  - "发货"
  - "物流"
  - "订单状态"
---

# 案例编号：F027

# 函数名称：ship_order()

---

## 1. 业务需求

后台给已支付订单填写物流单号并标记为已发货。

---

## 2. 示例代码

```python
def ship_order(admin_id, order_id, tracking_no):
    if not check_user_permission(admin_id, "order.ship"):
        return {"success": False, "message": "无权限"}

    order = db.find_order(order_id)
    if not order:
        return {"success": False, "message": "订单不存在"}

    if order["status"] != "paid":
        return {"success": False, "message": "订单未支付，不能发货"}

    order["status"] = "shipped"
    order["tracking_no"] = tracking_no
    order["shipped_at"] = now()
    db.update_order(order)
    logging.info(f"订单已发货 order_id={order_id}")
    return {"success": True, "message": "发货成功"}
```

## 3. 中文代码流程图

输入：管理员 ID、订单 ID、物流单号

↓

查询：检查权限，查询订单

↓

判断：是否有发货权限、订单是否存在、是否已支付

↓

处理：写入物流单号，状态改为 shipped

↓

数据变化：订单状态和物流字段更新

↓

输出：发货结果

## 4. 代码扫描分析

输入是什么？管理员 ID、订单 ID、物流单号。

数据来自哪里？后台发货页面。

核心判断在哪里？权限检查和订单状态。

修改了什么数据？订单 status、tracking_no、shipped_at。

返回什么结果？发货成功或失败原因。

## 5. 对应母模式

- 权限控制模式
- 状态迁移模式
- 日志监控模式

## 6. 对应组合模式

- P026 权限检查-拒绝或继续
- P008 状态读取-状态判断-状态改变
- P048 修改字段-记录操作日志

## 7. 中文动作画面

像仓库发货员先确认自己有发货权限，再看订单已付款，最后贴上快递单并盖“已发货”章。

## 8. 反向设计

如果需求是：“我要实现后台发货”

需要：

- 数据：管理员 ID、订单 ID、物流单号
- 判断：权限、订单存在、状态 paid
- 组合模式：权限控制、状态迁移、日志记录
- 核心代码：`check_permission`, `if`, `status`, `db.update`, `logging`

