---
aliases:
  - "F081 审核商家入驻"
  - "review_seller_application"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/后台管理"
keywords:
  - "审核"
  - "商家入驻"
  - "状态流转"
---

# 案例编号：F081

# 函数名称：review_seller_application()

---

## 1. 业务需求

后台管理员审核商家入驻申请，通过后创建商家档案。

---

## 2. 示例代码

```python
def review_seller_application(admin_id, application_id, decision, reason=""):
    application = db.get_seller_application(application_id)
    if not application:
        return fail("申请不存在")
    if application["status"] != "pending":
        return fail("申请已处理")
    if decision not in ["approved", "rejected"]:
        return fail("审核结果无效")

    new_status = "approved" if decision == "approved" else "rejected"
    db.update_seller_application(application_id, {
        "status": new_status,
        "review_reason": reason,
        "reviewer_id": admin_id
    })
    if decision == "approved":
        db.create_seller({"user_id": application["user_id"], "name": application["shop_name"]})
    db.insert_operation_log(admin_id, "review_seller", application_id)
    return success({"status": new_status})
```

## 3. 中文代码流程图

输入：管理员 ID、申请 ID、审核结果、审核原因

↓

查询：读取商家入驻申请

↓

判断：申请是否存在、是否待审核、审核结果是否合法

↓

处理：更新申请状态，通过时创建商家档案

↓

数据变化：申请状态改变，可能新增商家记录，新增操作日志

↓

输出：审核后的状态

## 4. 代码扫描分析

输入是什么？admin_id、application_id、decision、reason。

数据来自哪里？后台审核页面提交的数据和商家申请表。

核心判断在哪里？申请是否存在、状态是否 pending、decision 是否有效。

修改了什么数据？商家申请表、商家表、操作日志表。

返回什么结果？审核成功后的状态。

## 5. 对应母模式

- 查询模式
- 验证模式
- 状态迁移模式
- 创建模式

## 6. 对应组合模式

- P002 查询-判断-返回
- P007 验证-通过-执行
- P008 状态读取-状态判断-状态改变
- P019 数据库新增-返回ID

## 7. 中文动作画面

像办证窗口审核资料：先找档案，确认还没处理，再盖“通过”或“拒绝”的章；通过的人还会被录入正式名单。

## 8. 反向设计

如果需求是：“我要做一个后台审核入驻申请”

需要：

- 数据：申请 ID、管理员 ID、审核结果、原因
- 判断：申请是否存在、是否待审核、结果是否合法
- 组合模式：查询判断、状态迁移、创建档案、操作日志
- 核心代码：`db.get`, `if`, `not`, `update`, `create`, `return`

