---
aliases:
  - "F090 处理用户申诉"
  - "handle_user_appeal"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/后台管理"
keywords:
  - "申诉"
  - "审核流程"
  - "用户状态"
---

# 案例编号：F090

# 函数名称：handle_user_appeal()

---

## 1. 业务需求

后台处理用户申诉，通过时解除限制，拒绝时记录拒绝原因。

---

## 2. 示例代码

```python
def handle_user_appeal(admin_id, appeal_id, decision, reason):
    appeal = db.get_user_appeal(appeal_id)
    if not appeal:
        return fail("申诉不存在")
    if appeal["status"] != "pending":
        return fail("申诉已处理")

    user = db.get_user(appeal["user_id"])
    if not user:
        return fail("用户不存在")

    new_status = "approved" if decision == "approved" else "rejected"
    db.update_user_appeal(appeal_id, {"status": new_status, "reason": reason})
    if decision == "approved":
        db.update_user(user["id"], {"restricted": False, "restriction_reason": None})

    notification.send(user["id"], "appeal_result", {"status": new_status})
    db.insert_operation_log(admin_id, "handle_appeal", appeal_id)
    return success({"appeal_id": appeal_id, "status": new_status})
```

## 3. 中文代码流程图

输入：管理员 ID、申诉 ID、处理结果、原因

↓

查询：读取申诉和用户

↓

判断：申诉是否存在、是否待处理、用户是否存在、是否通过

↓

处理：更新申诉状态，通过时解除用户限制，并发送通知

↓

数据变化：申诉状态改变，用户限制可能解除，新增通知和操作日志

↓

输出：申诉处理状态

## 4. 代码扫描分析

输入是什么？admin_id、appeal_id、decision、reason。

数据来自哪里？后台申诉处理页面、申诉表、用户表。

核心判断在哪里？申诉状态是否 pending，以及 decision 是否 approved。

修改了什么数据？申诉表、用户表、通知记录、操作日志。

返回什么结果？appeal_id 和新状态。

## 5. 对应母模式

- 查询模式
- 状态迁移模式
- 修改模式
- 外部接口模式

## 6. 对应组合模式

- P002 查询-判断-返回
- P008 状态读取-状态判断-状态改变
- P005 查询-修改-更新
- P100 主流程编排-多个步骤串联

## 7. 中文动作画面

像客服主管处理申诉单：先拿出申诉档案和用户档案，判断是否能恢复，最后通知用户处理结果。

## 8. 反向设计

如果需求是：“我要后台处理用户申诉”

需要：

- 数据：申诉 ID、用户、处理结果、原因
- 判断：申诉是否待处理、用户是否存在、是否通过
- 组合模式：查询判断、状态迁移、修改用户、发送通知
- 核心代码：`get`, `if`, `update`, `notification.send`, `log`, `return`

