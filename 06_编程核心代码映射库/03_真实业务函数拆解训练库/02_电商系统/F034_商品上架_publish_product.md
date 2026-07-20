---
aliases:
  - "F034 商品上架"
  - "publish_product"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/电商系统"
keywords:
  - "商品上架"
  - "状态流转"
  - "后台权限"
---

# 案例编号：F034

# 函数名称：publish_product()

---

## 1. 业务需求

后台管理员审核商品信息后，将商品状态改为上架。

---

## 2. 示例代码

```python
def publish_product(admin_id, product_id):
    if not check_user_permission(admin_id, "product.publish"):
        return {"success": False, "message": "无权限"}

    product = db.find_product(product_id)
    if not product:
        return {"success": False, "message": "商品不存在"}

    if product["stock"] <= 0:
        return {"success": False, "message": "库存不足，不能上架"}

    if product["status"] == "on_sale":
        return {"success": True, "message": "商品已上架"}

    product["status"] = "on_sale"
    product["published_at"] = now()
    db.update_product(product)
    cache.delete(f"product:{product_id}")
    return {"success": True, "message": "上架成功"}
```

## 3. 中文代码流程图

输入：管理员 ID、商品 ID

↓

查询：检查权限，查询商品

↓

判断：是否有权限、商品是否存在、库存是否充足、是否已上架

↓

处理：状态改为 on_sale，写入上架时间，清理缓存

↓

数据变化：商品状态变化，商品缓存失效

↓

输出：上架结果

## 4. 代码扫描分析

输入是什么？管理员 ID 和商品 ID。

数据来自哪里？后台商品管理。

核心判断在哪里？权限、库存、当前状态。

修改了什么数据？商品 status、published_at、缓存。

返回什么结果？上架成功或失败原因。

## 5. 对应母模式

- 权限控制模式
- 状态迁移模式
- 缓存模式

## 6. 对应组合模式

- P026 权限检查-拒绝或继续
- P008 状态读取-状态判断-状态改变
- P060 缓存失效-重新加载

## 7. 中文动作画面

像管理员先确认自己有上架权限，再检查商品有库存，最后把商品从仓库牌改成“正在销售”。

## 8. 反向设计

如果需求是：“我要实现商品上架”

需要：

- 数据：管理员 ID、商品 ID、库存、商品状态
- 判断：权限、商品存在、库存、状态
- 组合模式：权限控制、状态迁移、缓存失效
- 核心代码：`check_permission`, `if`, `status`, `db.update`, `cache.delete`

