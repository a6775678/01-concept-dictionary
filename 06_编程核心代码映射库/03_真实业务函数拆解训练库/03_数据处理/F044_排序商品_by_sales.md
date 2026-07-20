---
aliases:
  - "F044 按销量排序商品"
  - "sort_products_by_sales"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/数据处理"
keywords:
  - "排序"
  - "销量"
  - "排行榜"
---

# 案例编号：F044

# 函数名称：sort_products_by_sales()

---

## 1. 业务需求

根据商品销量生成销量排行榜。

---

## 2. 示例代码

```python
def sort_products_by_sales(products, limit=10):
    valid_products = []
    for product in products:
        if product["status"] != "on_sale":
            continue
        valid_products.append(product)

    sorted_products = sorted(
        valid_products,
        key=lambda item: item.get("sales", 0),
        reverse=True
    )
    return sorted_products[:limit]
```

## 3. 中文代码流程图

输入：商品列表、数量限制

↓

查询：读取每个商品的状态和销量

↓

判断：商品是否上架

↓

处理：过滤未上架商品，按销量倒序排序，取前 N 个

↓

数据变化：原始商品列表变成排行榜列表

↓

输出：销量前 N 的商品

## 4. 代码扫描分析

输入是什么？商品列表和 limit。

数据来自哪里？商品查询结果。

核心判断在哪里？商品 status 是否 on_sale。

修改了什么数据？临时 valid_products 和 sorted_products。

返回什么结果？排行榜商品列表。

## 5. 对应母模式

- 数据统计模式
- 数据过滤模式

## 6. 对应组合模式

- P023 排序-取前N个
- P003 遍历-筛选-收集
- P032 多字段过滤-返回列表

## 7. 中文动作画面

像先把正在销售的商品挑出来，再按销量从高到低排队，只拿前十名。

## 8. 反向设计

如果需求是：“我要生成销量榜”

需要：

- 数据：商品状态、销量、limit
- 判断：是否上架
- 组合模式：筛选收集、排序取前 N
- 核心代码：`for`, `if`, `append`, `sorted`, `return [:limit]`

