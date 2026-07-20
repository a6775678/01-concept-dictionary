---
aliases:
  - "F021 支付订单"
  - "pay_order"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/电商系统"
keywords:
  - "支付"
  - "订单状态"
  - "第三方接口"
---

# 案例编号：F021

# 函数名称：pay_order()

---

## 1. 业务需求

用户对待支付订单发起支付，系统调用支付平台并保存支付单号。

---

## 2. 示例代码

```python
def pay_order(user_id, order_id, pay_method):
    order = db.find_order(order_id)
    if not order or order["user_id"] != user_id:
        return {"success": False, "message": "订单不存在"}

    if order["status"] != "created":
        return {"success": False, "message": "订单状态不能支付"}

    pay_request = {
        "order_id": order_id,
        "amount": order["amount"],
        "method": pay_method
    }
    response = payment_api.create_payment(pay_request)
    if response["status"] != "ok":
        return {"success": False, "message": response.get("message", "支付失败")}

    order["pay_no"] = response["pay_no"]
    order["status"] = "paying"
    db.update_order(order)
    return {"success": True, "pay_url": response["pay_url"]}
```

## 3. 中文代码流程图

输入：用户 ID、订单 ID、支付方式

↓

查询：查询订单

↓

判断：订单是否属于用户、状态是否可支付、支付接口是否成功

↓

处理：组装支付请求，调用支付平台，保存支付单号

↓

数据变化：订单状态变为 paying，并记录 pay_no

↓

输出：支付链接或失败原因

## 4. 代码扫描分析

输入是什么？用户 ID、订单 ID、支付方式。

数据来自哪里？订单支付按钮。

核心判断在哪里？订单状态和支付接口响应状态。

修改了什么数据？订单 pay_no 和 status。

返回什么结果？支付链接或错误提示。

## 5. 对应母模式

- 外部接口模式
- 状态迁移模式
- 修改模式

## 6. 对应组合模式

- P010 请求-响应处理
- P057 API状态码判断-解析数据
- P008 状态读取-状态判断-状态改变
- P005 查询-修改-更新

## 7. 中文动作画面

像收银员先确认订单是你的、还没付款，再把付款单递给支付窗口，拿到支付链接后把订单挂上“支付中”牌。

## 8. 反向设计

如果需求是：“我要发起订单支付”

需要：

- 数据：用户 ID、订单 ID、金额、支付方式
- 判断：订单归属、订单状态、支付接口结果
- 组合模式：查询判断、API 请求、状态迁移、更新订单
- 核心代码：`db.find`, `if`, `dict`, `payment_api`, `db.update`, `return`

