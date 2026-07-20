---
aliases:
  - "F087 导出后台报表"
  - "export_admin_report"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/后台管理"
keywords:
  - "报表导出"
  - "数据统计"
  - "文件生成"
---

# 案例编号：F087

# 函数名称：export_admin_report()

---

## 1. 业务需求

后台按时间范围导出订单报表，并记录导出文件。

---

## 2. 示例代码

```python
def export_admin_report(admin_id, start_date, end_date):
    orders = db.query_orders_by_date(start_date, end_date)
    rows = []
    total_amount = 0
    for order in orders:
        total_amount += order["paid_amount"]
        rows.append({
            "order_no": order["order_no"],
            "user_id": order["user_id"],
            "amount": order["paid_amount"],
            "status": order["status"]
        })

    file_path = excel.write("order_report.xlsx", rows)
    db.insert_export_task({
        "admin_id": admin_id,
        "file_path": file_path,
        "total_amount": total_amount
    })
    return success({"file_path": file_path, "total": len(rows)})
```

## 3. 中文代码流程图

输入：管理员 ID、开始日期、结束日期

↓

查询：按时间范围读取订单

↓

判断：逐条订单参与统计

↓

处理：整理导出字段，累计金额，生成 Excel 文件

↓

数据变化：订单数据变成文件，新增导出记录

↓

输出：文件路径和导出条数

## 4. 代码扫描分析

输入是什么？admin_id、start_date、end_date。

数据来自哪里？订单表和后台导出请求。

核心判断在哪里？这里没有复杂判断，主要是遍历和统计。

修改了什么数据？新增导出任务记录，生成报表文件。

返回什么结果？file_path 和 total。

## 5. 对应母模式

- 查询模式
- 数据转换模式
- 数据统计模式
- 生命周期管理模式

## 6. 对应组合模式

- P098 导出数据-查询-生成文件
- P038 数值累计-输出总和
- P031 字段映射-生成新字典
- P018 文件写入-导出结果

## 7. 中文动作画面

像财务把一段时间的订单票据拿出来，逐张抄到表格里，最后算总金额并装订成文件。

## 8. 反向设计

如果需求是：“我要导出后台订单报表”

需要：

- 数据：时间范围、订单列表、管理员
- 判断：哪些订单在范围内
- 组合模式：查询、字段映射、累计统计、文件写入
- 核心代码：`query`, `for`, `append`, `+=`, `excel.write`, `return`

