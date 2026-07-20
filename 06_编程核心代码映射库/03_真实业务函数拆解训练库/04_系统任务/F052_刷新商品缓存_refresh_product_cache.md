---
aliases:
  - "F052 刷新商品缓存"
  - "refresh_product_cache"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/系统任务"
keywords:
  - "缓存刷新"
  - "商品缓存"
  - "批量处理"
---

# 案例编号：F052

# 函数名称：refresh_product_cache()

---

## 1. 业务需求

系统定时刷新热门商品缓存，减少用户访问商品详情时的数据库压力。

---

## 2. 示例代码

```python
def refresh_product_cache():
    products = db.list_hot_products(limit=100)
    refreshed = 0
    for product in products:
        stock = db.get_stock(product["id"])
        detail = {
            "id": product["id"],
            "name": product["name"],
            "price": product["price"],
            "stock": stock,
            "status": product["status"]
        }
        cache.set(f"product:{product['id']}", detail)
        refreshed += 1

    logging.info(f"刷新商品缓存 count={refreshed}")
    return {"success": True, "count": refreshed}
```

## 3. 中文代码流程图

输入：定时任务触发

↓

查询：查询热门商品和库存

↓

判断：没有复杂判断，逐个处理热门商品

↓

处理：组装商品详情并写入缓存

↓

数据变化：商品缓存被更新

↓

输出：刷新数量

## 4. 代码扫描分析

输入是什么？定时任务触发。

数据来自哪里？商品表和库存表。

核心判断在哪里？这里重点不是判断，而是批量刷新。

修改了什么数据？商品缓存。

返回什么结果？刷新商品数量。

## 5. 对应母模式

- 缓存模式
- 定时任务模式
- 数据转换模式

## 6. 对应组合模式

- P067 缓存更新-数据库同步
- P030 定时任务-批量扫描-处理
- P031 字段映射-生成新字典

## 7. 中文动作画面

像每天把热门商品卡片提前复印好放在前台抽屉，顾客来问时不用每次跑仓库。

## 8. 反向设计

如果需求是：“我要定时刷新热门商品缓存”

需要：

- 数据：热门商品、库存、缓存 key
- 判断：哪些商品算热门
- 组合模式：定时任务、字段映射、缓存更新
- 核心代码：`db.list`, `for`, `dict`, `cache.set`, `logging`

