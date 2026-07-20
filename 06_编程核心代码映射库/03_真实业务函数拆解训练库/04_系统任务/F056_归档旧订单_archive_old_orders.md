---
aliases:
  - "F056 归档旧订单"
  - "archive_old_orders"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/系统任务"
keywords:
  - "订单归档"
  - "批量处理"
  - "状态标记"
---

# 案例编号：F056

# 函数名称：archive_old_orders()

---

## 1. 业务需求

系统定期把超过一年的已完成订单标记为已归档。

---

## 2. 示例代码

```python
def archive_old_orders():
    orders = db.list_orders({
        "status": "completed",
        "before": days_ago(365)
    })
    archived = 0
    for order in orders:
        if order.get("archived"):
            continue

        order["archived"] = True
        order["archived_at"] = now()
        db.update_order(order)
        archived += 1

    logging.info(f"归档旧订单 archived={archived}")
    return {"success": True, "archived": archived}
```

## 3. 中文代码流程图

输入：定时任务触发

↓

查询：查询超过一年的已完成订单

↓

判断：订单是否已经归档

↓

处理：设置 archived 和 archived_at

↓

数据变化：旧订单被标记为归档

↓

输出：归档数量

## 4. 代码扫描分析

输入是什么？任务触发信号。

数据来自哪里？订单数据库。

核心判断在哪里？`if order.get("archived")`。

修改了什么数据？订单 archived 字段和归档时间。

返回什么结果？归档数量。

## 5. 对应母模式

- 定时任务模式
- 状态迁移模式
- 修改模式

## 6. 对应组合模式

- P030 定时任务-批量扫描-处理
- P049 删除改状态-软删除
- P005 查询-修改-更新

## 7. 中文动作画面

像档案管理员定期把老订单从常用柜移到归档柜，并在档案上盖“已归档”章。

## 8. 反向设计

如果需求是：“我要归档旧订单”

需要：

- 数据：订单状态、完成时间、归档标记
- 判断：是否超过时间、是否已归档
- 组合模式：定时扫描、状态标记、批量更新
- 核心代码：`db.list`, `for`, `if`, `order["archived"]`, `db.update`

