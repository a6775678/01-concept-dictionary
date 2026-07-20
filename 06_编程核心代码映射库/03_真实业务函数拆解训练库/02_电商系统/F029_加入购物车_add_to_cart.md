---
aliases:
  - "F029 加入购物车"
  - "add_to_cart"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/电商系统"
keywords:
  - "购物车"
  - "商品"
  - "数量合并"
---

# 案例编号：F029

# 函数名称：add_to_cart()

---

## 1. 业务需求

用户把商品加入购物车，如果购物车已有该商品则增加数量。

---

## 2. 示例代码

```python
def add_to_cart(user_id, product_id, count):
    if count <= 0:
        return {"success": False, "message": "数量不合法"}

    product = db.find_product(product_id)
    if not product or product["status"] != "on_sale":
        return {"success": False, "message": "商品不可购买"}

    item = db.find_cart_item(user_id, product_id)
    if item:
        item["count"] = item["count"] + count
        db.update_cart_item(item)
    else:
        item = {"user_id": user_id, "product_id": product_id, "count": count}
        db.insert_cart_item(item)

    return {"success": True, "data": item}
```

## 3. 中文代码流程图

输入：用户 ID、商品 ID、数量

↓

查询：查询商品和购物车已有项

↓

判断：数量是否合法、商品是否可买、购物车是否已有

↓

处理：已有则累加数量，没有则新增购物车项

↓

数据变化：购物车项新增或数量增加

↓

输出：购物车项数据

## 4. 代码扫描分析

输入是什么？用户 ID、商品 ID、数量。

数据来自哪里？商品详情页加入购物车按钮。

核心判断在哪里？商品状态和购物车项是否已存在。

修改了什么数据？购物车记录。

返回什么结果？购物车项。

## 5. 对应母模式

- 创建模式
- 修改模式
- 验证模式

## 6. 对应组合模式

- P041 唯一性检查-创建对象
- P005 查询-修改-更新
- P054 额度检查-扣减额度

## 7. 中文动作画面

像把商品放进购物篮，如果篮子里已经有同款，就把数量牌加上去；没有就新放一件。

## 8. 反向设计

如果需求是：“我要加入购物车”

需要：

- 数据：用户 ID、商品 ID、数量
- 判断：数量、商品状态、购物车是否已有
- 组合模式：查询判断、创建或修改、数量累加
- 核心代码：`if`, `db.find`, `item["count"] + count`, `insert`, `update`

