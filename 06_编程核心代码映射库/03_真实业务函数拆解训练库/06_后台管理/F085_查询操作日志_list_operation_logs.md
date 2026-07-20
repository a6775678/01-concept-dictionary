---
aliases:
  - "F085 查询操作日志"
  - "list_operation_logs"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/后台管理"
keywords:
  - "操作日志"
  - "后台查询"
  - "分页"
---

# 案例编号：F085

# 函数名称：list_operation_logs()

---

## 1. 业务需求

后台按管理员、动作和时间范围查询操作日志。

---

## 2. 示例代码

```python
def list_operation_logs(admin_id=None, action=None, start_date=None, end_date=None, page=1, size=20):
    filters = {}
    if admin_id:
        filters["admin_id"] = admin_id
    if action:
        filters["action"] = action
    if start_date and end_date:
        filters["created_between"] = [start_date, end_date]

    logs, total = db.query_operation_logs(filters, page=page, size=size)
    rows = []
    for log in logs:
        rows.append({
            "admin_id": log["admin_id"],
            "action": log["action"],
            "target_id": log["target_id"],
            "created_at": log["created_at"]
        })
    return success({"items": rows, "total": total})
```

## 3. 中文代码流程图

输入：筛选条件、分页参数

↓

查询：按条件查询操作日志

↓

判断：哪些筛选条件有值

↓

处理：组装查询条件，整理日志字段

↓

数据变化：原始日志列表变成前端需要的列表结构

↓

输出：日志列表和总数

## 4. 代码扫描分析

输入是什么？admin_id、action、start_date、end_date、page、size。

数据来自哪里？后台日志查询页面和操作日志表。

核心判断在哪里？筛选条件是否存在。

修改了什么数据？不修改数据库，只转换返回数据。

返回什么结果？日志 items 和 total。

## 5. 对应母模式

- 查询模式
- 数据转换模式
- 数据过滤模式
- 日志监控模式

## 6. 对应组合模式

- P022 分页参数-查询列表-返回总数
- P050 查询条件组装-动态筛选
- P031 字段映射-生成新字典
- P061 日志上下文-关键节点记录

## 7. 中文动作画面

像查门卫登记簿：先告诉门卫“查谁、查什么事、查哪几天”，再把符合条件的记录整理成表格。

## 8. 反向设计

如果需求是：“我要按条件查询后台操作日志”

需要：

- 数据：管理员、动作、时间范围、分页
- 判断：哪些条件参与查询
- 组合模式：动态筛选、分页查询、字段映射
- 核心代码：`dict`, `if`, `query`, `for`, `append`, `return`

