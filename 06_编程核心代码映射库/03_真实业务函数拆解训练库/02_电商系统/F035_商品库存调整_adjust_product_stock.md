---
aliases:
  - "F035 商品库存调整"
  - "adjust_product_stock"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/电商系统"
keywords:
  - "库存调整"
  - "操作日志"
  - "后台管理"
---

# 案例编号：F035

# 函数名称：adjust_product_stock()

---

## 1. 业务需求

后台管理员手动调整商品库存，并记录调整原因。

---

## 2. 示例代码

```python
def adjust_product_stock(admin_id, product_id, new_stock, reason):
    if not check_user_permission(admin_id, "product.stock"):
        return {"success": False, "message": "无权限"}

    if new_stock < 0:
        return {"success": False, "message": "库存不能小于 0"}

    product = db.find_product(product_id)
    if not product:
        return {"success": False, "message": "商品不存在"}

    old_stock = product["stock"]
    product["stock"] = new_stock
    db.update_product(product)
    db.insert_stock_log({
        "product_id": product_id,
        "old_stock": old_stock,
        "new_stock": new_stock,
        "reason": reason
    })
    cache.delete(f"product:{product_id}")
    return {"success": True, "stock": new_stock}
```

## 3. 中文代码流程图

输入：管理员 ID、商品 ID、新库存、原因

↓

查询：检查权限，查询商品

↓

判断：是否有权限、库存是否合法、商品是否存在

↓

处理：更新库存，写入库存日志，清理商品缓存

↓

数据变化：商品库存变化，新增库存操作日志

↓

输出：调整后的库存

## 4. 代码扫描分析

输入是什么？管理员 ID、商品 ID、新库存、原因。

数据来自哪里？后台库存管理。

核心判断在哪里？权限和 new_stock 是否小于 0。

修改了什么数据？商品库存、库存日志、商品缓存。

返回什么结果？新库存或失败原因。

## 5. 对应母模式

- 修改模式
- 权限控制模式
- 日志监控模式

## 6. 对应组合模式

- P005 查询-修改-更新
- P026 权限检查-拒绝或继续
- P048 修改字段-记录操作日志
- P060 缓存失效-重新加载

## 7. 中文动作画面

像仓库主管改库存牌，先确认自己有权限，再记录旧库存、新库存和调整原因，最后刷新商品展示卡。

## 8. 反向设计

如果需求是：“我要实现后台调整库存”

需要：

- 数据：管理员 ID、商品 ID、新库存、原因
- 判断：权限、新库存是否合法、商品是否存在
- 组合模式：权限控制、查询修改更新、操作日志、缓存失效
- 核心代码：`check_permission`, `if`, `db.find`, `db.update`, `db.insert_log`

