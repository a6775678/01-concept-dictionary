---
aliases:
  - "F051 关闭超时订单"
  - "close_expired_orders"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/系统任务"
keywords:
  - "定时任务"
  - "超时订单"
  - "状态迁移"
---

# 案例编号：F051

# 函数名称：close_expired_orders()

---

## 1. 业务需求

系统定时关闭超过支付时间仍未付款的订单，并恢复占用库存。

---

## 2. 示例代码

```python
def close_expired_orders():
    if not lock.acquire("close_expired_orders"):
        return {"success": True, "message": "任务正在运行"}

    closed_count = 0
    try:
        orders = db.list_expired_orders(status="created")
        for order in orders:
            items = db.find_order_items(order["id"])
            order["status"] = "closed"
            order["closed_reason"] = "支付超时"
            db.update_order(order)
            for item in items:
                db.increase_stock(item["product_id"], item["count"])
            closed_count += 1
    finally:
        lock.release("close_expired_orders")

    logging.info(f"关闭超时订单 count={closed_count}")
    return {"success": True, "count": closed_count}
```

## 3. 中文代码流程图

输入：定时任务触发

↓

查询：查询超时未支付订单和订单明细

↓

判断：任务锁是否拿到

↓

处理：关闭订单，恢复库存，释放任务锁

↓

数据变化：订单状态变为 closed，商品库存增加

↓

输出：关闭订单数量

## 4. 代码扫描分析

输入是什么？定时任务触发信号。

数据来自哪里？订单数据库和订单明细表。

核心判断在哪里？`lock.acquire` 防止重复执行。

修改了什么数据？订单状态、关闭原因、商品库存。

返回什么结果？关闭数量。

## 5. 对应母模式

- 定时任务模式
- 状态迁移模式
- 生命周期管理模式

## 6. 对应组合模式

- P030 定时任务-批量扫描-处理
- P068 定时任务-加锁防重复
- P027 状态机-合法迁移
- P094 库存检查-扣减-失败恢复

## 7. 中文动作画面

像每天巡检订单柜，把超过付款时间的订单盖上“已关闭”章，并把之前占住的货放回仓库。

## 8. 反向设计

如果需求是：“我要自动关闭超时订单”

需要：

- 数据：超时订单、订单明细、库存
- 判断：任务是否重复运行
- 组合模式：定时扫描、加锁防重复、状态迁移、库存恢复
- 核心代码：`lock.acquire`, `try/finally`, `for`, `db.update`, `increase_stock`

