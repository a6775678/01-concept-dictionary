---
aliases:
  - "F096 综合商品搜索"
  - "search_products_with_filters"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/综合业务"
keywords:
  - "搜索"
  - "筛选"
  - "缓存"
---

# 案例编号：F096

# 函数名称：search_products_with_filters()

---

## 1. 业务需求

用户搜索商品时，支持关键词、分类、价格区间筛选，并缓存热门搜索结果。

---

## 2. 示例代码

```python
def search_products_with_filters(keyword, category_id=None, min_price=None, max_price=None, page=1):
    cache_key = f"search:{keyword}:{category_id}:{min_price}:{max_price}:{page}"
    cached = cache.get(cache_key)
    if cached:
        return success(cached)

    filters = {"keyword": keyword}
    if category_id:
        filters["category_id"] = category_id
    if min_price is not None:
        filters["min_price"] = min_price
    if max_price is not None:
        filters["max_price"] = max_price

    products, total = search_engine.search_products(filters, page=page, size=20)
    items = [{"id": p["id"], "name": p["name"], "price": p["price"]} for p in products]
    result = {"items": items, "total": total}
    cache.set(cache_key, result, ttl=120)
    db.insert_search_log({"keyword": keyword, "result_count": total})
    return success(result)
```

## 3. 中文代码流程图

输入：关键词、分类、价格区间、页码

↓

查询：先查缓存，未命中再查搜索服务

↓

判断：缓存是否存在，各筛选条件是否有值

↓

处理：组装筛选条件，执行搜索，整理字段，写入缓存和搜索日志

↓

数据变化：搜索结果被转换为展示列表，新增缓存和搜索日志

↓

输出：商品列表和总数

## 4. 代码扫描分析

输入是什么？keyword、category_id、min_price、max_price、page。

数据来自哪里？用户搜索条件、缓存、搜索服务。

核心判断在哪里？cache 是否命中，筛选条件是否存在。

修改了什么数据？缓存和搜索日志。

返回什么结果？items 和 total。

## 5. 对应母模式

- 查询模式
- 缓存模式
- 数据过滤模式
- 日志监控模式

## 6. 对应组合模式

- P009 缓存查询-数据库查询
- P050 查询条件组装-动态筛选
- P022 分页参数-查询列表-返回总数
- P061 日志上下文-关键节点记录

## 7. 中文动作画面

像图书馆检索台：先看常用查询抽屉里有没有现成结果，没有就按书名、分类、价格标签去书架找，再把结果存一份。

## 8. 反向设计

如果需求是：“我要做商品搜索和筛选”

需要：

- 数据：关键词、筛选条件、分页、搜索结果
- 判断：缓存是否命中、哪些条件参与搜索
- 组合模式：缓存读取、动态筛选、分页查询、字段映射
- 核心代码：`cache.get`, `if`, `dict`, `search`, `list`, `cache.set`

