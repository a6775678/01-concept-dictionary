---
aliases:
  - "F065 更新用户等级"
  - "update_user_levels"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/系统任务"
keywords:
  - "用户等级"
  - "批量更新"
  - "消费金额"
---

# 案例编号：F065

# 函数名称：update_user_levels()

---

## 1. 业务需求

系统根据用户累计消费金额定期更新会员等级。

---

## 2. 示例代码

```python
def update_user_levels():
    users = db.list_active_users()
    updated = 0
    for user in users:
        amount = db.sum_paid_amount(user["id"])
        if amount >= 10000:
            new_level = "vip"
        elif amount >= 1000:
            new_level = "gold"
        else:
            new_level = "normal"

        if user.get("level") == new_level:
            continue

        user["level"] = new_level
        db.update_user(user)
        updated += 1

    return {"success": True, "updated": updated}
```

## 3. 中文代码流程图

输入：定时任务触发

↓

查询：查询活跃用户和累计支付金额

↓

判断：金额属于哪个等级、等级是否已变化

↓

处理：更新用户等级

↓

数据变化：部分用户 level 字段变化

↓

输出：更新人数

## 4. 代码扫描分析

输入是什么？任务触发信号。

数据来自哪里？用户表和订单支付数据。

核心判断在哪里？金额区间和当前等级比较。

修改了什么数据？用户 level 字段。

返回什么结果？更新人数。

## 5. 对应母模式

- 数据统计模式
- 状态迁移模式
- 定时任务模式

## 6. 对应组合模式

- P024 分组-聚合-输出统计
- P008 状态读取-状态判断-状态改变
- P030 定时任务-批量扫描-处理

## 7. 中文动作画面

像会员中心定期查每个人的消费账本，消费达到标准就把会员卡换成更高等级。

## 8. 反向设计

如果需求是：“我要按消费金额更新用户等级”

需要：

- 数据：用户列表、累计消费金额、等级规则
- 判断：金额区间、等级是否变化
- 组合模式：定时扫描、数据统计、状态迁移
- 核心代码：`for`, `if/elif/else`, `db.sum`, `continue`, `db.update`

