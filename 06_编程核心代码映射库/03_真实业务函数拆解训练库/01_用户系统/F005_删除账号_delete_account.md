---
aliases:
  - "F005 删除账号"
  - "delete_account"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/用户系统"
keywords:
  - "删除账号"
  - "软删除"
  - "状态变更"
---

# 案例编号：F005

# 函数名称：delete_account()

---

## 1. 业务需求

用户注销账号时，系统不物理删除数据，而是标记为已删除。

---

## 2. 示例代码

```python
def delete_account(user_id, reason):
    user = db.find_user(user_id)
    if not user:
        return {"success": False, "message": "用户不存在"}

    if user["status"] == "deleted":
        return {"success": True, "message": "账号已注销"}

    user["status"] = "deleted"
    user["delete_reason"] = reason or "用户主动注销"
    user["deleted_at"] = now()
    db.update_user(user)
    cache.delete(f"user:{user_id}")
    cache.delete(f"login:{user_id}")
    return {"success": True, "message": "账号已注销"}
```

## 3. 中文代码流程图

输入：用户 ID、注销原因

↓

查询：查询用户记录

↓

判断：用户是否存在、是否已经注销

↓

处理：状态改为 deleted，记录原因和时间

↓

数据变化：用户状态变化，用户缓存和登录缓存被清理

↓

输出：注销结果

## 4. 代码扫描分析

输入是什么？用户 ID 和注销原因。

数据来自哪里？注销账号接口。

核心判断在哪里？用户不存在、状态已经是 deleted。

修改了什么数据？用户状态、注销原因、注销时间、缓存。

返回什么结果？注销成功或用户不存在。

## 5. 对应母模式

- 删除模式
- 状态迁移模式
- 缓存模式

## 6. 对应组合模式

- P049 删除改状态-软删除
- P008 状态读取-状态判断-状态改变
- P060 缓存失效-重新加载

## 7. 中文动作画面

像注销会员卡：档案不扔掉，只盖上“已注销”章，同时把前台通行证和复印件收回。

## 8. 反向设计

如果需求是：“我要实现账号注销”

需要：

- 数据：用户 ID、注销原因
- 判断：用户是否存在、是否已注销
- 组合模式：软删除、状态迁移、缓存失效
- 核心代码：`if`, `status`, `db.update`, `cache.delete`, `return`

