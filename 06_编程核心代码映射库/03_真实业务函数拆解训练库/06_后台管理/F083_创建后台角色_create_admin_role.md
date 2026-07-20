---
aliases:
  - "F083 创建后台角色"
  - "create_admin_role"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/后台管理"
keywords:
  - "角色"
  - "权限"
  - "后台管理"
---

# 案例编号：F083

# 函数名称：create_admin_role()

---

## 1. 业务需求

管理员创建一个后台角色，并给角色绑定一组权限。

---

## 2. 示例代码

```python
def create_admin_role(admin_id, name, permission_ids):
    if not name:
        return fail("角色名称不能为空")
    exists = db.find_role_by_name(name)
    if exists:
        return fail("角色已存在")

    permissions = db.list_permissions_by_ids(permission_ids)
    if len(permissions) != len(permission_ids):
        return fail("存在无效权限")

    role_id = db.insert_role({"name": name, "created_by": admin_id})
    for permission_id in permission_ids:
        db.insert_role_permission(role_id, permission_id)

    cache.delete("admin:permissions")
    db.insert_operation_log(admin_id, "create_role", role_id)
    return success({"role_id": role_id})
```

## 3. 中文代码流程图

输入：管理员 ID、角色名称、权限 ID 列表

↓

查询：检查角色名是否重复，检查权限是否存在

↓

判断：名称是否为空、角色是否已存在、权限是否有效

↓

处理：创建角色，逐个绑定权限

↓

数据变化：新增角色、角色权限关系、操作日志，清理权限缓存

↓

输出：新角色 ID

## 4. 代码扫描分析

输入是什么？admin_id、name、permission_ids。

数据来自哪里？后台角色创建表单和权限表。

核心判断在哪里？名称为空、角色重复、权限数量不一致。

修改了什么数据？角色表、角色权限关系表、缓存、操作日志。

返回什么结果？创建成功后的 role_id。

## 5. 对应母模式

- 创建模式
- 验证模式
- 权限控制模式
- 缓存模式

## 6. 对应组合模式

- P041 唯一性检查-创建对象
- P042 批量创建-逐条保存
- P067 缓存更新-数据库同步
- P061 日志上下文-关键节点记录

## 7. 中文动作画面

像人事部门创建一个新岗位：先确认岗位名没重复，再把一串钥匙挂到这个岗位牌上。

## 8. 反向设计

如果需求是：“我要新增后台角色并配置权限”

需要：

- 数据：角色名、权限 ID 列表、操作管理员
- 判断：名称是否重复、权限是否真实存在
- 组合模式：唯一性检查、批量绑定、缓存失效、操作日志
- 核心代码：`if`, `find`, `len`, `insert`, `for`, `cache.delete`

