---
aliases:
  - "F099 触发营销优惠券"
  - "trigger_campaign_coupon"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/综合业务"
keywords:
  - "营销"
  - "优惠券"
  - "活动"
---

# 案例编号：F099

# 函数名称：trigger_campaign_coupon()

---

## 1. 业务需求

营销活动开始后，给符合条件且未领取过的用户发放优惠券。

---

## 2. 示例代码

```python
def trigger_campaign_coupon(campaign_id):
    campaign = db.get_campaign(campaign_id)
    if not campaign:
        return fail("活动不存在")
    if campaign["status"] != "active":
        return fail("活动未开始")

    users = db.query_users_by_rule(campaign["target_rule"])
    sent = 0
    skipped = 0
    for user in users:
        if db.has_coupon(user["id"], campaign_id):
            skipped += 1
            continue
        db.create_coupon(user["id"], campaign["coupon_template_id"], campaign_id)
        notification.send(user["id"], "coupon_received", {"campaign_id": campaign_id})
        sent += 1

    db.update_campaign(campaign_id, {"sent_count": campaign["sent_count"] + sent})
    return success({"sent": sent, "skipped": skipped})
```

## 3. 中文代码流程图

输入：活动 ID

↓

查询：读取活动和目标用户

↓

判断：活动是否存在、是否进行中、用户是否已领券

↓

处理：给未领取用户创建优惠券并发送通知

↓

数据变化：新增优惠券，更新活动发放数量，新增通知

↓

输出：发放数量和跳过数量

## 4. 代码扫描分析

输入是什么？campaign_id。

数据来自哪里？活动表、用户表、优惠券表。

核心判断在哪里？活动状态和用户是否已有券。

修改了什么数据？优惠券记录、活动统计、通知记录。

返回什么结果？sent 和 skipped。

## 5. 对应母模式

- 创建模式
- 数据过滤模式
- 状态迁移模式
- 外部接口模式

## 6. 对应组合模式

- P042 批量创建-逐条保存
- P055 幂等检查-防重复提交
- P003 遍历-筛选-收集
- P005 查询-修改-更新

## 7. 中文动作画面

像活动管理员拿着名单发券：先确认活动已经开场，再逐个看谁没领过，没领过就发一张并记数。

## 8. 反向设计

如果需求是：“我要给活动目标用户发券”

需要：

- 数据：活动、目标规则、用户、领券记录
- 判断：活动是否 active、用户是否已领取
- 组合模式：查询目标、幂等检查、批量创建、统计更新
- 核心代码：`get`, `if`, `for`, `continue`, `create`, `update`

