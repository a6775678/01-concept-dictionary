---
aliases:
  - "F007 权限判断"
  - "check_user_permission"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/用户系统"
keywords:
  - "权限"
  - "角色"
  - "访问控制"
---

# 案例编号：F007

# 函数名称：check_user_permission()

---

## 1. 业务需求

判断用户是否可以访问某个后台功能。

---

## 2. 示例代码

```python
def check_user_permission(user_id, permission_code):
    user = db.find_user(user_id)
    if not user or user["status"] != "active":
        return False

    if user.get("is_admin"):
        return True

    permissions = cache.get(f"permissions:{user_id}")
    if not permissions:
        permissions = db.find_permissions(user_id)
        cache.set(f"permissions:{user_id}", permissions)

    return permission_code in permissions
```

## 3. 中文代码流程图

输入：用户 ID、权限编码

↓

查询：查询用户、缓存权限、必要时查询数据库权限

↓

判断：用户是否有效、是否管理员、权限是否包含目标权限

↓

处理：缓存权限列表

↓

数据变化：权限缓存可能被写入

↓

输出：True 或 False

## 4. 代码扫描分析

输入是什么？用户 ID 和权限编码。

数据来自哪里？后台接口或权限中间层。

核心判断在哪里？用户状态、管理员标记、`permission_code in permissions`。

修改了什么数据？权限缓存。

返回什么结果？是否有权限。

## 5. 对应母模式

- 权限控制模式
- 缓存模式
- 查询模式

## 6. 对应组合模式

- P026 权限检查-拒绝或继续
- P009 缓存查询-数据库查询
- P052 白名单判断-允许执行

## 7. 中文动作画面

像门卫查通行证：先确认这个人还在职，管理员直接放行，普通人要查权限名单。

## 8. 反向设计

如果需求是：“我要判断用户能不能访问功能”

需要：

- 数据：用户 ID、权限编码、用户状态、权限列表
- 判断：用户是否有效、是否管理员、权限是否包含
- 组合模式：权限控制、缓存查询、名单判断
- 核心代码：`if`, `get`, `cache`, `in`, `return`

