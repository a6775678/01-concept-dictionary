---
aliases:
  - "F092 处理退款流程"
  - "process_refund_flow"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/综合业务"
keywords:
  - "退款"
  - "支付接口"
  - "状态流转"
---

# 案例编号：F092

# 函数名称：process_refund_flow()

---

## 1. 业务需求

系统处理已审核通过的退款申请，调用支付平台退款并更新业务状态。

---

## 2. 示例代码

```python
def process_refund_flow(refund_id):
    refund = db.get_refund(refund_id)
    if not refund:
        return fail("退款单不存在")
    if refund["status"] != "approved":
        return fail("退款单状态不允许退款")

    order = db.get_order(refund["order_id"])
    if order["status"] not in ["paid", "shipped"]:
        return fail("订单状态不允许退款")

    db.update_refund(refund_id, {"status": "processing"})
    result = pay_client.refund(order["payment_no"], refund["amount"])
    if result["success"]:
        db.update_refund(refund_id, {"status": "success", "refund_no": result["refund_no"]})
        db.update_order(order["id"], {"status": "refunded"})
        notification.send(order["user_id"], "refund_success", {"amount": refund["amount"]})
        return success({"status": "success"})

    db.update_refund(refund_id, {"status": "failed", "error": result["message"]})
    logging.error("refund failed refund_id=%s message=%s", refund_id, result["message"])
    return fail("退款失败")
```

## 3. 中文代码流程图

输入：退款单 ID

↓

查询：读取退款单和订单

↓

判断：退款单是否已审核、订单是否允许退款、支付平台是否退款成功

↓

处理：调用支付退款，成功则更新订单和通知用户，失败则记录错误

↓

数据变化：退款单状态改变，订单状态可能变为 refunded，新增通知或错误日志

↓

输出：退款成功或失败

## 4. 代码扫描分析

输入是什么？refund_id。

数据来自哪里？退款表、订单表、支付平台。

核心判断在哪里？退款单状态、订单状态、result["success"]。

修改了什么数据？退款单、订单、通知记录、日志。

返回什么结果？退款处理结果。

## 5. 对应母模式

- 状态迁移模式
- 外部接口模式
- 异常恢复模式
- 日志监控模式

## 6. 对应组合模式

- P008 状态读取-状态判断-状态改变
- P010 请求-响应处理
- P057 API状态码判断-解析数据
- P061 日志上下文-关键节点记录

## 7. 中文动作画面

像售后员拿到已批准的退款单：先确认订单能退，再去财务系统打款，成功就通知顾客，失败就把原因写进异常记录。

## 8. 反向设计

如果需求是：“我要处理退款”

需要：

- 数据：退款单、订单、支付流水、退款金额
- 判断：退款单状态、订单状态、支付接口结果
- 组合模式：状态流转、外部接口调用、成功失败分支、日志记录
- 核心代码：`get`, `if`, `update`, `pay_client.refund`, `logging`, `return`

