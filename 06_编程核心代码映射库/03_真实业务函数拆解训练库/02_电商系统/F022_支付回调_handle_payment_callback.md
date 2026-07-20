---
aliases:
  - "F022 支付回调"
  - "handle_payment_callback"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/电商系统"
keywords:
  - "支付回调"
  - "验签"
  - "订单支付"
---

# 案例编号：F022

# 函数名称：handle_payment_callback()

---

## 1. 业务需求

支付平台通知支付成功后，系统验签并把订单改为已支付。

---

## 2. 示例代码

```python
def handle_payment_callback(callback_data):
    if not payment_api.verify_signature(callback_data):
        return "signature error"

    order = db.find_order(callback_data["order_id"])
    if not order:
        return "order not found"

    if order["status"] == "paid":
        return "success"

    if callback_data["pay_status"] != "success":
        return "ignore"

    order["status"] = "paid"
    order["paid_at"] = now()
    order["pay_no"] = callback_data["pay_no"]
    db.update_order(order)
    logging.info(f"支付回调成功 order_id={order['id']}")
    return "success"
```

## 3. 中文代码流程图

输入：支付平台回调数据

↓

查询：按订单 ID 查询订单

↓

判断：签名是否正确、订单是否存在、是否已处理、支付是否成功

↓

处理：更新订单支付状态和支付时间

↓

数据变化：订单状态变为 paid

↓

输出：success 或错误标记

## 4. 代码扫描分析

输入是什么？第三方支付回调数据。

数据来自哪里？支付平台服务器通知。

核心判断在哪里？验签和订单是否已经 paid。

修改了什么数据？订单状态、支付时间、支付流水号。

返回什么结果？给支付平台的处理结果字符串。

## 5. 对应母模式

- 外部接口模式
- 状态迁移模式
- 验证模式

## 6. 对应组合模式

- P095 支付回调-验签-更新订单
- P055 幂等检查-防重复提交
- P008 状态读取-状态判断-状态改变
- P061 日志上下文-关键节点记录

## 7. 中文动作画面

像支付平台寄来一张付款通知，财务先验公章真假，再看订单是否已经入账，没入账才盖“已支付”章。

## 8. 反向设计

如果需求是：“我要处理支付成功回调”

需要：

- 数据：回调参数、订单 ID、支付流水号
- 判断：签名是否正确、订单是否存在、是否重复回调
- 组合模式：支付回调、幂等检查、状态迁移、日志记录
- 核心代码：`verify_signature`, `db.find`, `if`, `status`, `db.update`

