---
aliases:
  - "F057 同步支付状态"
  - "sync_payment_status"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/系统任务"
keywords:
  - "支付状态"
  - "第三方同步"
  - "轮询"
---

# 案例编号：F057

# 函数名称：sync_payment_status()

---

## 1. 业务需求

系统定时查询支付中的订单，向支付平台同步最终支付状态。

---

## 2. 示例代码

```python
def sync_payment_status():
    orders = db.list_orders({"status": "paying"})
    updated = 0
    for order in orders:
        try:
            result = payment_api.query(order["pay_no"])
        except Exception as error:
            logging.error(f"查询支付状态失败 order_id={order['id']} error={error}")
            continue

        if result["status"] != "paid":
            continue

        order["status"] = "paid"
        order["paid_at"] = result["paid_at"]
        db.update_order(order)
        updated += 1

    return {"success": True, "updated": updated}
```

## 3. 中文代码流程图

输入：定时任务触发

↓

查询：查询 paying 订单，调用支付平台查询状态

↓

判断：外部查询是否成功、支付状态是否 paid

↓

处理：更新订单状态和支付时间

↓

数据变化：部分订单从 paying 变为 paid

↓

输出：更新订单数量

## 4. 代码扫描分析

输入是什么？任务触发信号。

数据来自哪里？订单表和支付平台。

核心判断在哪里？支付平台返回状态是否 paid。

修改了什么数据？订单状态和 paid_at。

返回什么结果？更新数量。

## 5. 对应母模式

- 外部接口模式
- 定时任务模式
- 状态迁移模式

## 6. 对应组合模式

- P030 定时任务-批量扫描-处理
- P010 请求-响应处理
- P016 try请求-except日志-return失败
- P008 状态读取-状态判断-状态改变

## 7. 中文动作画面

像财务定时拿着“支付中”订单去支付平台核对，确认到账的订单就盖“已支付”章。

## 8. 反向设计

如果需求是：“我要同步支付状态”

需要：

- 数据：paying 订单、支付流水号、外部支付状态
- 判断：接口是否失败、状态是否已支付
- 组合模式：定时扫描、接口请求、异常处理、状态迁移
- 核心代码：`db.list`, `for`, `try/except`, `continue`, `db.update`

