---
aliases:
  - "F018 创建订单"
  - "create_order"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/电商系统"
keywords:
  - "创建订单"
  - "库存检查"
  - "事务"
---

# 案例编号：F018

# 函数名称：create_order()

---

## 1. 业务需求

用户购买商品时，系统检查库存并创建订单和订单明细。

---

## 2. 示例代码

```python
def create_order(user_id, items):
    if not items:
        return {"success": False, "message": "商品不能为空"}

    total_amount = 0
    for item in items:
        product = db.find_product(item["product_id"])
        if not product or product["stock"] < item["count"]:
            return {"success": False, "message": "库存不足"}
        total_amount += product["price"] * item["count"]

    with db.transaction():
        order = {"user_id": user_id, "amount": total_amount, "status": "created"}
        order_id = db.insert_order(order)
        for item in items:
            item["order_id"] = order_id
            db.insert_order_item(item)
            db.reduce_stock(item["product_id"], item["count"])

    return {"success": True, "order_id": order_id}
```

## 3. 中文代码流程图

输入：用户 ID、商品列表

↓

查询：逐个查询商品和库存

↓

判断：商品列表是否为空、库存是否足够

↓

处理：计算总价，事务内创建订单、明细、扣库存

↓

数据变化：新增订单和明细，商品库存减少

↓

输出：订单 ID 或失败原因

## 4. 代码扫描分析

输入是什么？用户 ID 和商品项列表。

数据来自哪里？购物车或立即购买请求。

核心判断在哪里？商品存在和库存是否足够。

修改了什么数据？订单表、订单明细表、库存。

返回什么结果？订单 ID 或错误提示。

## 5. 对应母模式

- 创建模式
- 数据库存储模式
- 验证模式

## 6. 对应组合模式

- P047 创建主表-创建明细-事务
- P054 额度检查-扣减额度
- P038 数值累计-输出总和
- P019 数据库新增-返回ID

## 7. 中文动作画面

像仓库管理员收到购物清单，先逐个检查库存，算总价，然后建订单档案、登记明细、从仓库扣货。

## 8. 反向设计

如果需求是：“我要实现创建订单”

需要：

- 数据：用户 ID、商品 ID、购买数量、价格、库存
- 判断：商品是否存在、库存是否足够
- 组合模式：主表明细事务、库存扣减、总价累计、新增返回 ID
- 核心代码：`for`, `if`, `total +=`, `transaction`, `insert`, `reduce_stock`

