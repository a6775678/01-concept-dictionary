---
aliases:
  - "F039 统计每日订单"
  - "count_orders_by_day"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/数据处理"
keywords:
  - "每日统计"
  - "订单统计"
  - "分桶"
---

# 案例编号：F039

# 函数名称：count_orders_by_day()

---

## 1. 业务需求

把一批订单按日期统计每天的订单数和订单金额。

---

## 2. 示例代码

```python
def count_orders_by_day(orders):
    stats = {}
    for order in orders:
        day = order["created_at"][:10]
        if day not in stats:
            stats[day] = {"count": 0, "amount": 0}

        stats[day]["count"] += 1
        stats[day]["amount"] += order["amount"]

    result = []
    for day, value in stats.items():
        result.append({
            "day": day,
            "count": value["count"],
            "amount": value["amount"]
        })
    return result
```

## 3. 中文代码流程图

输入：订单列表

↓

查询：不查询外部数据

↓

判断：当天统计桶是否已存在

↓

处理：按日期分组，累计数量和金额

↓

数据变化：订单明细变成每日统计列表

↓

输出：每天的订单数和金额

## 4. 代码扫描分析

输入是什么？订单列表。

数据来自哪里？数据库查询结果。

核心判断在哪里？`if day not in stats`。

修改了什么数据？临时 stats 字典和 result 列表。

返回什么结果？每日统计列表。

## 5. 对应母模式

- 数据统计模式
- 数据转换模式

## 6. 对应组合模式

- P039 按日期分桶-统计数量
- P024 分组-聚合-输出统计
- P038 数值累计-输出总和

## 7. 中文动作画面

像把订单按日期放进不同盒子，每放一张就给当天数量和金额加一笔。

## 8. 反向设计

如果需求是：“我要统计每天订单数和金额”

需要：

- 数据：订单创建时间、订单金额
- 判断：日期桶是否已创建
- 组合模式：日期分桶、分组聚合、累计求和
- 核心代码：`dict`, `for`, `if`, `+=`, `items`, `append`

