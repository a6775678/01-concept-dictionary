---
aliases:
  - "F032 订单列表"
  - "list_orders"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/电商系统"
keywords:
  - "订单列表"
  - "分页"
  - "状态筛选"
---

# 案例编号：F032

# 函数名称：list_orders()

---

## 1. 业务需求

用户按订单状态分页查看自己的订单列表。

---

## 2. 示例代码

```python
def list_orders(user_id, params):
    page = int(params.get("page", 1))
    page_size = int(params.get("page_size", 10))

    filters = {"user_id": user_id}
    if params.get("status"):
        filters["status"] = params["status"]

    orders = db.list_orders(filters, page, page_size)
    total = db.count_orders(filters)
    result = []
    for order in orders:
        result.append({
            "id": order["id"],
            "amount": order["amount"],
            "status": order["status"]
        })
    return {"items": result, "total": total, "page": page}
```

## 3. 中文代码流程图

输入：用户 ID、分页参数、状态

↓

查询：按用户和状态查询订单列表和总数

↓

判断：是否传入状态筛选

↓

处理：组装 filters，提取订单展示字段

↓

数据变化：不修改订单，只生成列表结果

↓

输出：分页订单列表

## 4. 代码扫描分析

输入是什么？用户 ID 和 params。

数据来自哪里？订单列表页。

核心判断在哪里？是否有 status。

修改了什么数据？只修改临时 filters 和 result。

返回什么结果？items、total、page。

## 5. 对应母模式

- 查询模式
- 数据转换模式

## 6. 对应组合模式

- P022 分页参数-查询列表-返回总数
- P050 查询条件组装-动态筛选
- P013 列表遍历-字段提取-生成新列表

## 7. 中文动作画面

像用户在订单柜台按状态筛选，工作人员按页拿订单，再把每张订单摘要抄到列表上。

## 8. 反向设计

如果需求是：“我要实现订单列表”

需要：

- 数据：用户 ID、页码、状态
- 判断：是否按状态筛选
- 组合模式：分页查询、动态筛选、字段提取
- 核心代码：`params.get`, `filters`, `db.list`, `for`, `append`

