---
aliases:
  - "F026 计算优惠"
  - "calculate_discount"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/电商系统"
keywords:
  - "优惠券"
  - "折扣"
  - "金额计算"
---

# 案例编号：F026

# 函数名称：calculate_discount()

---

## 1. 业务需求

结算时根据优惠券规则计算订单优惠金额。

---

## 2. 示例代码

```python
def calculate_discount(user_id, amount, coupon_id):
    if not coupon_id:
        return {"discount": 0, "pay_amount": amount}

    coupon = db.find_coupon(coupon_id)
    if not coupon or coupon["user_id"] != user_id:
        return {"discount": 0, "pay_amount": amount}

    if coupon["status"] != "unused" or amount < coupon["min_amount"]:
        return {"discount": 0, "pay_amount": amount}

    discount = min(coupon["discount_amount"], amount)
    pay_amount = amount - discount
    return {
        "discount": discount,
        "pay_amount": pay_amount
    }
```

## 3. 中文代码流程图

输入：用户 ID、订单金额、优惠券 ID

↓

查询：查询优惠券

↓

判断：是否传券、券是否属于用户、是否未使用、是否满足门槛

↓

处理：计算优惠金额和应付金额

↓

数据变化：不修改数据库，只生成金额结果

↓

输出：优惠金额和应付金额

## 4. 代码扫描分析

输入是什么？用户 ID、订单金额、优惠券 ID。

数据来自哪里？结算页。

核心判断在哪里？优惠券状态和满减门槛。

修改了什么数据？没有修改持久数据。

返回什么结果？discount 和 pay_amount。

## 5. 对应母模式

- 数据统计模式
- 验证模式
- 查询模式

## 6. 对应组合模式

- P038 数值累计-输出总和
- P007 验证-通过-执行
- P002 查询-判断-返回

## 7. 中文动作画面

像收银员结账时先看优惠券是不是你的、有没有过期、金额够不够，符合条件才从总价里减掉优惠。

## 8. 反向设计

如果需求是：“我要计算优惠金额”

需要：

- 数据：用户 ID、订单金额、优惠券规则
- 判断：券归属、状态、门槛
- 组合模式：查询判断、验证通过、金额计算
- 核心代码：`if`, `db.find`, `比较`, `min`, `return`

