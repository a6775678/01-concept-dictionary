---
aliases:
  - "F095 生成推荐商品"
  - "recommend_products"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/综合业务"
keywords:
  - "推荐"
  - "用户画像"
  - "商品列表"
---

# 案例编号：F095

# 函数名称：recommend_products()

---

## 1. 业务需求

根据用户画像和浏览记录，为用户返回一组可售商品推荐。

---

## 2. 示例代码

```python
def recommend_products(user_id, limit=10):
    profile = db.get_user_profile(user_id)
    if not profile:
        products = db.list_hot_products(limit=limit)
        return success({"items": products})

    seen_ids = set(db.list_user_seen_product_ids(user_id))
    candidates = search_engine.query_products({
        "tags": profile["favorite_tags"],
        "price_level": profile["price_level"]
    })

    items = []
    for product in candidates:
        if product["id"] in seen_ids:
            continue
        if product["stock"] <= 0:
            continue
        items.append(product)
        if len(items) >= limit:
            break

    return success({"items": items})
```

## 3. 中文代码流程图

输入：用户 ID、推荐数量

↓

查询：读取用户画像、已看商品、候选商品

↓

判断：是否有画像、商品是否看过、是否有库存、数量是否够

↓

处理：过滤候选商品，收集推荐列表

↓

数据变化：候选商品列表变成推荐商品列表

↓

输出：推荐商品 items

## 4. 代码扫描分析

输入是什么？user_id 和 limit。

数据来自哪里？用户画像、浏览记录、商品搜索服务。

核心判断在哪里？profile 是否存在、商品是否已看过、库存是否大于 0。

修改了什么数据？不修改数据库，只生成推荐结果。

返回什么结果？商品推荐列表。

## 5. 对应母模式

- 查询模式
- 数据过滤模式
- 数据转换模式
- 外部接口模式

## 6. 对应组合模式

- P003 遍历-筛选-收集
- P012 查询为空-返回空结果
- P023 排序-取前N个
- P010 请求-响应处理

## 7. 中文动作画面

像导购先看你的购物偏好，再从货架上挑东西；你看过的跳过，没库存的也跳过，直到凑够一篮子。

## 8. 反向设计

如果需求是：“我要给用户推荐商品”

需要：

- 数据：用户画像、看过的商品、候选商品、库存
- 判断：是否有画像、是否已看过、是否可售
- 组合模式：查询画像、候选过滤、收集列表、数量截断
- 核心代码：`get`, `set`, `for`, `continue`, `append`, `break`

