---
aliases:
  - "F100 提交结算主流程"
  - "complete_checkout_flow"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/综合业务"
keywords:
  - "主流程编排"
  - "下单"
  - "库存"
  - "支付"
---

# 案例编号：F100

# 函数名称：complete_checkout_flow()

---

## 1. 业务需求

用户提交购物车结算，系统创建订单、扣减库存、清理购物车并生成支付单。

---

## 2. 示例代码

```python
def complete_checkout_flow(user_id, cart_item_ids, address_id, coupon_id=None):
    cart_items = cart.get_items(user_id, cart_item_ids)
    if not cart_items:
        return fail("购物车为空")

    address = db.get_user_address(user_id, address_id)
    if not address:
        return fail("收货地址不存在")

    total_amount = sum(item["price"] * item["quantity"] for item in cart_items)
    discount = coupon_service.calculate(user_id, coupon_id, total_amount)
    pay_amount = total_amount - discount

    with db.transaction():
        order_id = db.insert_order({"user_id": user_id, "address_id": address_id, "pay_amount": pay_amount})
        for item in cart_items:
            product = db.get_product(item["product_id"])
            if product["stock"] < item["quantity"]:
                raise BusinessError("库存不足")
            db.insert_order_item(order_id, item)
            db.reduce_stock(item["product_id"], item["quantity"])
        payment_id = db.insert_payment({"order_id": order_id, "amount": pay_amount})
        cart.remove_items(user_id, cart_item_ids)

    db.insert_operation_log(user_id, "complete_checkout", order_id)
    return success({"order_id": order_id, "payment_id": payment_id})
```

## 3. 中文代码流程图

输入：用户 ID、购物车项、地址 ID、优惠券 ID

↓

查询：读取购物车、地址、商品库存

↓

判断：购物车是否为空、地址是否存在、库存是否足够

↓

处理：计算金额，事务内创建订单、写明细、扣库存、创建支付单、清理购物车

↓

数据变化：新增订单和支付单，库存减少，购物车被清理，新增操作日志

↓

输出：订单 ID 和支付单 ID

## 4. 代码扫描分析

输入是什么？user_id、cart_item_ids、address_id、coupon_id。

数据来自哪里？购物车、地址表、商品表、优惠券服务。

核心判断在哪里？购物车、地址、库存。

修改了什么数据？订单、订单明细、库存、支付单、购物车、日志。

返回什么结果？order_id 和 payment_id。

## 5. 对应母模式

- 输入-处理-输出模式
- 创建模式
- 数据库存储模式
- 状态迁移模式

## 6. 对应组合模式

- P100 主流程编排-多个步骤串联
- P047 创建主表-创建明细-事务
- P094 库存检查-扣减-失败恢复
- P091 统一响应-成功失败包装

## 7. 中文动作画面

像收银员处理一车商品：先看购物车和收货地址，再算总价和优惠，确认货架库存够，最后开订单、扣库存、清空购物车并给付款单。

## 8. 反向设计

如果需求是：“我要实现购物车结算”

需要：

- 数据：购物车项、地址、商品库存、优惠券、支付金额
- 判断：购物车是否为空、地址是否有效、库存是否足够
- 组合模式：主流程编排、事务创建、库存扣减、支付单创建
- 核心代码：`get`, `if`, `sum`, `transaction`, `for`, `raise`, `insert`, `return`

