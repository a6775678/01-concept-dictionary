---
aliases:
  - "F097 计算用户风控分"
  - "calculate_risk_score"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/综合业务"
keywords:
  - "风控"
  - "评分"
  - "规则判断"
---

# 案例编号：F097

# 函数名称：calculate_risk_score()

---

## 1. 业务需求

根据用户行为、退款比例和黑名单信息计算风控分。

---

## 2. 示例代码

```python
def calculate_risk_score(user_id):
    user = db.get_user(user_id)
    if not user:
        return fail("用户不存在")

    orders = db.list_user_orders(user_id, days=30)
    refunds = db.list_user_refunds(user_id, days=30)
    score = 0
    if user["created_days"] < 7:
        score += 20
    if len(orders) > 0 and len(refunds) / len(orders) > 0.3:
        score += 40
    if db.is_blacklisted(user["phone"]):
        score += 50
    if user["failed_login_count"] >= 5:
        score += 10

    level = "high" if score >= 60 else "normal"
    db.update_user_risk(user_id, {"score": score, "level": level})
    return success({"score": score, "level": level})
```

## 3. 中文代码流程图

输入：用户 ID

↓

查询：读取用户、订单、退款、黑名单信息

↓

判断：是否新用户、退款比例是否高、是否黑名单、登录失败是否多

↓

处理：按规则累计风险分，计算风险等级

↓

数据变化：用户风控分和风控等级更新

↓

输出：score 和 level

## 4. 代码扫描分析

输入是什么？user_id。

数据来自哪里？用户表、订单表、退款表、黑名单表。

核心判断在哪里？多条 `if` 风控规则。

修改了什么数据？用户风险记录。

返回什么结果？风险分和等级。

## 5. 对应母模式

- 数据统计模式
- 验证模式
- 业务判断模式
- 修改模式

## 6. 对应组合模式

- P053 多条件组合-通过执行
- P038 数值累计-输出总和
- P051 黑名单判断-拒绝执行
- P005 查询-修改-更新

## 7. 中文动作画面

像风控员拿着打分表：新用户加一点分，退款多再加分，黑名单再加分，最后看总分贴“正常”或“高风险”标签。

## 8. 反向设计

如果需求是：“我要判断用户风险高不高”

需要：

- 数据：用户信息、订单、退款、黑名单、登录失败次数
- 判断：每条风险规则是否命中
- 组合模式：多条件判断、数值累计、状态更新
- 核心代码：`if`, `len`, `/`, `+=`, `update`, `return`

