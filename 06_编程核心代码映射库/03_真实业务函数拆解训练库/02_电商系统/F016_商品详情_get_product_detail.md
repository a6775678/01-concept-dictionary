---
aliases:
  - "F016 商品详情"
  - "get_product_detail"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/电商系统"
keywords:
  - "商品详情"
  - "缓存"
  - "库存"
---

# 案例编号：F016

# 函数名称：get_product_detail()

---

## 1. 业务需求

用户查看商品详情，系统返回商品、库存和分类信息。

---

## 2. 示例代码

```python
def get_product_detail(product_id):
    cached = cache.get(f"product:{product_id}")
    if cached:
        return cached

    product = db.find_product(product_id)
    if not product or product["status"] != "on_sale":
        return None

    category = db.find_category(product["category_id"])
    stock = db.get_stock(product_id)
    result = {
        "id": product["id"],
        "name": product["name"],
        "price": product["price"],
        "category": category["name"],
        "stock": stock
    }
    cache.set(f"product:{product_id}", result)
    return result
```

## 3. 中文代码流程图

输入：商品 ID

↓

查询：先查缓存，再查商品、分类、库存

↓

判断：缓存是否命中、商品是否存在、是否上架

↓

处理：组装商品详情

↓

数据变化：商品详情写入缓存

↓

输出：商品详情或空结果

## 4. 代码扫描分析

输入是什么？商品 ID。

数据来自哪里？商品详情页。

核心判断在哪里？商品是否存在和是否上架。

修改了什么数据？商品缓存。

返回什么结果？商品详情字典或 None。

## 5. 对应母模式

- 查询模式
- 缓存模式
- 数据转换模式

## 6. 对应组合模式

- P009 缓存查询-数据库查询
- P046 详情查询-关联数据组装
- P031 字段映射-生成新字典

## 7. 中文动作画面

像顾客问商品详情，店员先看手边商品卡，没有就去仓库查商品、分类和库存，再整理成展示卡。

## 8. 反向设计

如果需求是：“我要实现商品详情”

需要：

- 数据：商品 ID、商品记录、分类、库存
- 判断：商品是否存在、是否上架
- 组合模式：缓存查询、详情组装、字段映射
- 核心代码：`cache.get`, `db.find`, `if`, `dict`, `cache.set`

