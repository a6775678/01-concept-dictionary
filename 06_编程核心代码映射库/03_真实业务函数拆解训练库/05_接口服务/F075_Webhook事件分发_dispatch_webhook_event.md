---
aliases:
  - "F075 Webhook事件分发"
  - "dispatch_webhook_event"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/接口服务"
keywords:
  - "Webhook"
  - "事件分发"
  - "策略选择"
---

# 案例编号：F075

# 函数名称：dispatch_webhook_event()

---

## 1. 业务需求

系统接收第三方 Webhook，根据事件类型分发给不同处理函数。

---

## 2. 示例代码

```python
def dispatch_webhook_event(request):
    data = request.json()
    if not verify_webhook_signature(request.headers, data):
        return "signature error"

    event_type = data.get("event_type")
    handlers = {
        "payment.success": handle_payment_success,
        "refund.success": handle_refund_success,
        "order.closed": handle_order_closed
    }
    handler = handlers.get(event_type)
    if not handler:
        logging.info(f"忽略未知 webhook event_type={event_type}")
        return "ignored"

    handler(data)
    return "success"
```

## 3. 中文代码流程图

输入：Webhook 请求

↓

查询：读取 JSON 和 Header

↓

判断：签名是否正确、事件类型是否有处理器

↓

处理：按事件类型调用对应处理函数

↓

数据变化：由具体 handler 决定

↓

输出：success、ignored 或签名错误

## 4. 代码扫描分析

输入是什么？Webhook request。

数据来自哪里？第三方平台事件通知。

核心判断在哪里？验签和 handler 是否存在。

修改了什么数据？当前函数不直接修改，交给 handler。

返回什么结果？Webhook 处理结果字符串。

## 5. 对应母模式

- 外部接口模式
- 输入-处理-输出模式
- 验证模式

## 6. 对应组合模式

- P095 支付回调-验签-更新订单
- P086 策略选择-调用不同处理器
- P062 API错误码映射-业务提示

## 7. 中文动作画面

像外部平台送来一张事件通知，前台先验章，再按事件类型交给支付、退款或订单柜台。

## 8. 反向设计

如果需求是：“我要处理多种 Webhook 事件”

需要：

- 数据：请求头、请求体、事件类型
- 判断：签名、事件是否支持
- 组合模式：验签、策略分发、统一返回
- 核心代码：`request.json`, `verify`, `dict handlers`, `get`, `handler(data)`

