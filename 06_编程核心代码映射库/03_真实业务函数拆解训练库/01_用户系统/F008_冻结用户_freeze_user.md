---
aliases:
  - "F008 冻结用户"
  - "freeze_user"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/用户系统"
keywords:
  - "冻结"
  - "用户状态"
  - "后台管理"
---

# 案例编号：F008

# 函数名称：freeze_user()

---

## 1. 业务需求

管理员因风险原因冻结用户账号，并记录操作日志。

---

## 2. 示例代码

```python
def freeze_user(admin_id, user_id, reason):
    if not check_user_permission(admin_id, "user.freeze"):
        return {"success": False, "message": "无权限"}

    user = db.find_user(user_id)
    if not user:
        return {"success": False, "message": "用户不存在"}

    if user["status"] == "frozen":
        return {"success": True, "message": "用户已冻结"}

    old_status = user["status"]
    user["status"] = "frozen"
    user["freeze_reason"] = reason
    db.update_user(user)
    logging.info(f"管理员 {admin_id} 冻结用户 {user_id} {old_status}->frozen")
    return {"success": True, "message": "冻结成功"}
```

## 3. 中文代码流程图

输入：管理员 ID、用户 ID、冻结原因

↓

查询：检查管理员权限，查询目标用户

↓

判断：是否有权限、用户是否存在、是否已冻结

↓

处理：修改用户状态，记录冻结原因

↓

数据变化：用户状态从原状态变为 frozen

↓

输出：冻结成功或失败原因

## 4. 代码扫描分析

输入是什么？管理员 ID、目标用户 ID、冻结原因。

数据来自哪里？后台管理操作。

核心判断在哪里？权限检查和用户状态判断。

修改了什么数据？用户状态和冻结原因。

返回什么结果？统一响应。

## 5. 对应母模式

- 权限控制模式
- 状态迁移模式
- 日志监控模式

## 6. 对应组合模式

- P026 权限检查-拒绝或继续
- P008 状态读取-状态判断-状态改变
- P048 修改字段-记录操作日志

## 7. 中文动作画面

像管理员先出示管理权限，再找到会员档案，把状态章从正常改成冻结，并在值班本上记录原因。

## 8. 反向设计

如果需求是：“我要冻结风险用户”

需要：

- 数据：管理员 ID、用户 ID、冻结原因
- 判断：管理员权限、用户是否存在、状态是否已冻结
- 组合模式：权限控制、状态迁移、操作日志
- 核心代码：`check_permission`, `if`, `status`, `db.update`, `logging`

