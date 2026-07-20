---
aliases:
  - "F030 更新购物车"
  - "update_cart_item"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/电商系统"
keywords:
  - "购物车"
  - "更新数量"
  - "删除"
---

# 案例编号：F030

# 函数名称：update_cart_item()

---

## 1. 业务需求

用户修改购物车商品数量，数量为 0 时移除该商品。

---

## 2. 示例代码

```python
def update_cart_item(user_id, item_id, count):
    item = db.find_cart_item_by_id(item_id)
    if not item or item["user_id"] != user_id:
        return {"success": False, "message": "购物车项不存在"}

    if count < 0:
        return {"success": False, "message": "数量不合法"}

    if count == 0:
        db.delete_cart_item(item_id)
        return {"success": True, "message": "已移除"}

    item["count"] = count
    db.update_cart_item(item)
    return {"success": True, "data": item}
```

## 3. 中文代码流程图

输入：用户 ID、购物车项 ID、新数量

↓

查询：查询购物车项

↓

判断：是否属于用户、数量是否合法、是否为 0

↓

处理：数量为 0 删除，否则更新数量

↓

数据变化：购物车项被删除或数量变化

↓

输出：移除提示或更新后的购物车项

## 4. 代码扫描分析

输入是什么？用户 ID、购物车项 ID、数量。

数据来自哪里？购物车页面数量调整。

核心判断在哪里？`count == 0` 分支。

修改了什么数据？购物车项删除或 count 更新。

返回什么结果？更新结果。

## 5. 对应母模式

- 修改模式
- 删除模式
- 验证模式

## 6. 对应组合模式

- P005 查询-修改-更新
- P021 删除前查询-确认存在-删除
- P015 输入校验-失败抛错

## 7. 中文动作画面

像顾客改购物篮数量，数量改成 0 就把商品拿出篮子，不是 0 就换数量牌。

## 8. 反向设计

如果需求是：“我要修改购物车数量”

需要：

- 数据：用户 ID、购物车项 ID、新数量
- 判断：归属、数量是否合法、是否删除
- 组合模式：查询修改、确认删除、输入校验
- 核心代码：`db.find`, `if`, `count == 0`, `delete`, `update`

