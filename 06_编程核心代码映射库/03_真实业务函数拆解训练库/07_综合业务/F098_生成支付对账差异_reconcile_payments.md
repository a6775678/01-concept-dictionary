---
aliases:
  - "F098 生成支付对账差异"
  - "reconcile_payments"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/综合业务"
keywords:
  - "对账"
  - "支付"
  - "差异比对"
---

# 案例编号：F098

# 函数名称：reconcile_payments()

---

## 1. 业务需求

系统对比本地支付记录和支付平台账单，生成差异清单。

---

## 2. 示例代码

```python
def reconcile_payments(bill_date):
    local_payments = db.list_payments_by_date(bill_date)
    remote_payments = pay_client.list_bill(bill_date)
    remote_map = {item["payment_no"]: item for item in remote_payments}

    differences = []
    for payment in local_payments:
        remote = remote_map.get(payment["payment_no"])
        if not remote:
            differences.append({"payment_no": payment["payment_no"], "reason": "平台缺失"})
            continue
        if payment["amount"] != remote["amount"]:
            differences.append({"payment_no": payment["payment_no"], "reason": "金额不一致"})
            continue
        if payment["status"] != remote["status"]:
            differences.append({"payment_no": payment["payment_no"], "reason": "状态不一致"})

    task_id = db.insert_reconcile_task({"bill_date": bill_date, "diff_count": len(differences)})
    db.batch_insert_reconcile_differences(task_id, differences)
    return success({"task_id": task_id, "diff_count": len(differences)})
```

## 3. 中文代码流程图

输入：账单日期

↓

查询：读取本地支付记录和平台账单

↓

判断：平台是否有对应流水、金额是否一致、状态是否一致

↓

处理：把异常记录收集成差异清单并保存

↓

数据变化：新增对账任务和对账差异明细

↓

输出：任务 ID 和差异数量

## 4. 代码扫描分析

输入是什么？bill_date。

数据来自哪里？本地支付表和第三方支付平台账单。

核心判断在哪里？remote 是否存在、amount 和 status 是否一致。

修改了什么数据？对账任务表和差异明细表。

返回什么结果？task_id 和 diff_count。

## 5. 对应母模式

- 查询模式
- 数据转换模式
- 数据过滤模式
- 外部接口模式

## 6. 对应组合模式

- P034 两组数据合并-生成映射
- P003 遍历-筛选-收集
- P042 批量创建-逐条保存
- P010 请求-响应处理

## 7. 中文动作画面

像会计拿两本账本逐笔核对：一边是公司账，一边是银行账，少一笔、金额不同、状态不同都圈出来。

## 8. 反向设计

如果需求是：“我要做支付对账”

需要：

- 数据：本地流水、平台流水、金额、状态
- 判断：是否缺失、金额是否相等、状态是否一致
- 组合模式：两组数据映射、遍历对比、差异收集、批量保存
- 核心代码：`dict`, `get`, `for`, `if`, `append`, `batch_insert`

