---
aliases:
  - "F017 商品搜索"
  - "search_products"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/电商系统"
keywords:
  - "商品搜索"
  - "筛选"
  - "分页"
---

# 案例编号：F017

# 函数名称：search_products()

---

## 1. 业务需求

用户按关键词、分类和价格区间搜索商品。

---

## 2. 示例代码

```python
def search_products(params):
    page = int(params.get("page", 1))
    page_size = int(params.get("page_size", 20))

    filters = {"status": "on_sale"}
    if params.get("keyword"):
        filters["keyword"] = params["keyword"].strip()
    if params.get("category_id"):
        filters["category_id"] = params["category_id"]
    if params.get("min_price"):
        filters["min_price"] = float(params["min_price"])
    if params.get("max_price"):
        filters["max_price"] = float(params["max_price"])

    items = db.search_products(filters, page, page_size)
    total = db.count_products(filters)
    return {"items": items, "total": total, "page": page}
```

## 3. 中文代码流程图

输入：关键词、分类、价格、分页参数

↓

查询：按动态 filters 查询商品和总数

↓

判断：用户传了哪些筛选条件

↓

处理：清洗关键词，转换价格类型，组装查询条件

↓

数据变化：不修改商品，只生成搜索结果

↓

输出：商品列表和总数

## 4. 代码扫描分析

输入是什么？搜索参数。

数据来自哪里？商品搜索页。

核心判断在哪里？每个可选筛选条件的 `if params.get(...)`。

修改了什么数据？只修改 filters 临时字典。

返回什么结果？分页商品列表。

## 5. 对应母模式

- 查询模式
- 数据转换模式

## 6. 对应组合模式

- P050 查询条件组装-动态筛选
- P022 分页参数-查询列表-返回总数
- P037 数据标准化-统一格式

## 7. 中文动作画面

像顾客填筛选单，店员把关键词、分类和价格条件写到查询单上，再按页拿商品清单。

## 8. 反向设计

如果需求是：“我要实现商品搜索”

需要：

- 数据：关键词、分类、价格区间、分页参数
- 判断：哪些条件有值
- 组合模式：动态筛选、分页查询、类型转换
- 核心代码：`params.get`, `if`, `filters`, `db.search`, `return`

