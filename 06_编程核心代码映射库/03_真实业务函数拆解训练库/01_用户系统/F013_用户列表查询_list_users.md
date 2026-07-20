---
aliases:
  - "F013 用户列表查询"
  - "list_users"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/用户系统"
keywords:
  - "用户列表"
  - "分页"
  - "动态筛选"
---

# 案例编号：F013

# 函数名称：list_users()

---

## 1. 业务需求

后台按状态和关键词分页查询用户列表。

---

## 2. 示例代码

```python
def list_users(params):
    page = int(params.get("page", 1))
    page_size = int(params.get("page_size", 20))

    filters = {}
    if params.get("status"):
        filters["status"] = params["status"]
    if params.get("keyword"):
        filters["keyword"] = params["keyword"].strip()

    users = db.list_users(filters, page, page_size)
    total = db.count_users(filters)
    return {
        "items": users,
        "total": total,
        "page": page,
        "page_size": page_size
    }
```

## 3. 中文代码流程图

输入：分页参数、状态、关键词

↓

查询：按 filters 查询用户列表和总数

↓

判断：状态和关键词是否传入

↓

处理：组装查询条件，转换分页数字

↓

数据变化：没有修改业务数据，只生成查询结果

↓

输出：用户列表、总数、分页信息

## 4. 代码扫描分析

输入是什么？params 字典。

数据来自哪里？后台用户列表接口。

核心判断在哪里？是否传入 status 和 keyword。

修改了什么数据？不修改数据库，只组装 filters。

返回什么结果？分页列表结构。

## 5. 对应母模式

- 查询模式
- 数据转换模式

## 6. 对应组合模式

- P022 分页参数-查询列表-返回总数
- P050 查询条件组装-动态筛选
- P037 数据标准化-统一格式

## 7. 中文动作画面

像管理员填筛选单，系统按状态和关键词去档案柜查用户，再按页码拿一叠回来。

## 8. 反向设计

如果需求是：“我要实现后台用户列表”

需要：

- 数据：page、page_size、status、keyword
- 判断：哪些筛选条件有值
- 组合模式：分页查询、动态筛选、数据标准化
- 核心代码：`get`, `int`, `if`, `filters`, `db.list`, `return`

