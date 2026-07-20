---
aliases:
  - "F023 扣减库存"
  - "reduce_product_stock"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/电商系统"
keywords:
  - "库存"
  - "扣减"
  - "库存不足"
---

# 案例编号：F023

# 函数名称：reduce_product_stock()

---

## 1. 业务需求

订单占用商品库存时，需要先检查库存是否足够，再扣减库存。

---

## 2. 示例代码

```python
def reduce_product_stock(product_id, count):
    product = db.find_product(product_id)
    if not product:
        return {"success": False, "message": "商品不存在"}

    if product["stock"] < count:
        return {"success": False, "message": "库存不足"}

    old_stock = product["stock"]
    product["stock"] = product["stock"] - count
    db.update_product(product)
    logging.info(f"库存扣减 product_id={product_id} {old_stock}->{product['stock']}")
    return {"success": True, "stock": product["stock"]}
```

## 3. 中文代码流程图

输入：商品 ID、扣减数量

↓

查询：查询商品

↓

判断：商品是否存在、库存是否足够

↓

处理：计算新库存并更新商品

↓

数据变化：商品库存减少

↓

输出：扣减成功和剩余库存，或失败原因

## 4. 代码扫描分析

输入是什么？商品 ID 和扣减数量。

数据来自哪里？创建订单、支付占库存或后台调整。

核心判断在哪里？`product["stock"] < count`。

修改了什么数据？商品 stock 字段。

返回什么结果？剩余库存或错误提示。

## 5. 对应母模式

- 修改模式
- 验证模式
- 日志监控模式

## 6. 对应组合模式

- P054 额度检查-扣减额度
- P005 查询-修改-更新
- P048 修改字段-记录操作日志

## 7. 中文动作画面

像仓库管理员先看货架数量够不够，够了才从货架上拿走指定数量，并记录前后库存。

## 8. 反向设计

如果需求是：“我要扣减商品库存”

需要：

- 数据：商品 ID、扣减数量、当前库存
- 判断：商品是否存在、库存是否足够
- 组合模式：额度检查、查询修改更新、日志记录
- 核心代码：`db.find`, `if`, `比较`, `stock = stock - count`, `db.update`

