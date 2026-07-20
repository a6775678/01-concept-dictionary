---
aliases:
  - "F058 发送每日报表"
  - "send_daily_report"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/系统任务"
keywords:
  - "每日报表"
  - "邮件"
  - "定时任务"
---

# 案例编号：F058

# 函数名称：send_daily_report()

---

## 1. 业务需求

系统每天统计昨日订单数据，并通过邮件发送给运营人员。

---

## 2. 示例代码

```python
def send_daily_report():
    report_date = yesterday()
    orders = db.list_orders({"date": report_date, "status": "paid"})
    total_amount = 0
    for order in orders:
        total_amount += order["amount"]

    report = {
        "date": report_date,
        "order_count": len(orders),
        "total_amount": total_amount
    }
    content = render_report(report)
    email_service.send("ops@example.com", "每日订单报表", content)
    logging.info(f"发送每日报表 date={report_date}")
    return {"success": True, "report": report}
```

## 3. 中文代码流程图

输入：定时任务触发

↓

查询：查询昨日已支付订单

↓

判断：没有复杂判断，按固定条件统计

↓

处理：累计金额，生成报表内容，发送邮件

↓

数据变化：不改订单，发送一封报表邮件

↓

输出：报表摘要

## 4. 代码扫描分析

输入是什么？定时触发。

数据来自哪里？订单数据库。

核心判断在哪里？查询条件限定日期和 paid 状态。

修改了什么数据？发送邮件和记录日志。

返回什么结果？报表摘要。

## 5. 对应母模式

- 定时任务模式
- 数据统计模式
- 外部接口模式

## 6. 对应组合模式

- P030 定时任务-批量扫描-处理
- P038 数值累计-输出总和
- P100 主流程编排-多个步骤串联

## 7. 中文动作画面

像每天早上财务把昨天的订单账单汇总，做成报表后发给运营同事。

## 8. 反向设计

如果需求是：“我要每天发送订单报表”

需要：

- 数据：日期、订单列表、订单金额、收件人
- 判断：统计哪些订单
- 组合模式：定时任务、数据统计、发送通知
- 核心代码：`db.list`, `for`, `+=`, `len`, `send`, `logging`

