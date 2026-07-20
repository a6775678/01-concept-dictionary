---
aliases:
  - "F037 过滤无效订单"
  - "filter_invalid_orders"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/数据处理"
keywords:
  - "订单过滤"
  - "无效数据"
  - "筛选"
---

# 案例编号：F037

# 函数名称：filter_invalid_orders()

---

## 1. 业务需求

从订单列表中筛出可统计的有效订单，排除取消和金额异常订单。

---

## 2. 示例代码

```python
def filter_invalid_orders(orders):
    valid_orders = []
    skipped = []
    for order in orders:
        if order["status"] in ["cancelled", "refunded"]:
            skipped.append(order["id"])
            continue
        if order["amount"] <= 0:
            skipped.append(order["id"])
            continue
        valid_orders.append(order)

    return {
        "valid_orders": valid_orders,
        "skipped_ids": skipped
    }
```

## 3. 中文代码流程图

输入：订单列表

↓

查询：不查询外部数据

↓

判断：订单是否取消、退款、金额是否异常

↓

处理：有效订单放入 valid_orders，无效 ID 放入 skipped

↓

数据变化：一批订单被分成有效和跳过两类

↓

输出：有效订单列表和跳过 ID

## 4. 代码扫描分析

输入是什么？订单列表。

数据来自哪里？数据库查询结果或报表任务。

核心判断在哪里？状态和金额判断。

修改了什么数据？只修改临时列表。

返回什么结果？有效订单和跳过 ID。

## 5. 对应母模式

- 数据过滤模式
- 验证模式

## 6. 对应组合模式

- P003 遍历-筛选-收集
- P032 多字段过滤-返回列表
- P044 批量修改-收集成功失败

## 7. 中文动作画面

像报表员整理订单，取消和退款单放一边，金额正常的订单放进统计文件夹。

## 8. 反向设计

如果需求是：“我要过滤有效订单”

需要：

- 数据：订单状态、订单金额、订单 ID
- 判断：哪些状态无效、金额是否正常
- 组合模式：遍历筛选、跳过无效、收集结果
- 核心代码：`for`, `if`, `in`, `continue`, `append`

