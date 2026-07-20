---
aliases:
  - "F091 创建支付会话"
  - "create_payment_session"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/综合业务"
keywords:
  - "支付"
  - "第三方接口"
  - "订单状态"
---

# 案例编号：F091

# 函数名称：create_payment_session()

---

## 1. 业务需求

用户提交支付时，为待支付订单创建第三方支付会话。

---

## 2. 示例代码

```python
def create_payment_session(user_id, order_id, channel):
    order = db.get_order(order_id)
    if not order:
        return fail("订单不存在")
    if order["user_id"] != user_id:
        return fail("无权支付该订单")
    if order["status"] != "pending_pay":
        return fail("订单不能支付")

    old_payment = db.find_pending_payment(order_id)
    if old_payment:
        return success({"pay_url": old_payment["pay_url"]})

    session = pay_client.create_session({
        "order_no": order["order_no"],
        "amount": order["pay_amount"],
        "channel": channel
    })
    db.insert_payment({"order_id": order_id, "channel": channel, "pay_url": session["pay_url"]})
    return success({"pay_url": session["pay_url"]})
```

## 3. 中文代码流程图

输入：用户 ID、订单 ID、支付渠道

↓

查询：读取订单和已有待支付记录

↓

判断：订单是否存在、是否属于当前用户、是否可支付、是否已有支付会话

↓

处理：调用第三方支付创建会话，保存支付记录

↓

数据变化：新增支付记录，可能复用旧支付链接

↓

输出：支付链接

## 4. 代码扫描分析

输入是什么？user_id、order_id、channel。

数据来自哪里？订单表、支付表、第三方支付接口。

核心判断在哪里？订单归属、订单状态、是否已有待支付记录。

修改了什么数据？支付记录表。

返回什么结果？pay_url。

## 5. 对应母模式

- 查询模式
- 验证模式
- 外部接口模式
- 创建模式

## 6. 对应组合模式

- P002 查询-判断-返回
- P055 幂等检查-防重复提交
- P010 请求-响应处理
- P019 数据库新增-返回ID

## 7. 中文动作画面

像收银台先核对购物单是不是你的、是否还没付款；如果之前已经开过付款二维码，就直接把旧二维码递给你。

## 8. 反向设计

如果需求是：“我要给订单创建支付链接”

需要：

- 数据：用户、订单、支付渠道、支付金额
- 判断：订单是否能支付、是否重复创建
- 组合模式：查询判断、幂等检查、第三方请求、保存结果
- 核心代码：`get`, `if`, `find`, `pay_client`, `insert`, `return`

