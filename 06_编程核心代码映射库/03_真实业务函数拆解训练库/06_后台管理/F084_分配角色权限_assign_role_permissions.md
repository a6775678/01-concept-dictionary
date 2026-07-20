---
aliases:
  - "F084 分配角色权限"
  - "assign_role_permissions"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/后台管理"
keywords:
  - "权限分配"
  - "角色权限"
  - "差异更新"
---

# 案例编号：F084

# 函数名称：assign_role_permissions()

---

## 1. 业务需求

后台重新设置某个角色的权限，只新增缺少的权限，删除不再需要的权限。

---

## 2. 示例代码

```python
def assign_role_permissions(admin_id, role_id, permission_ids):
    role = db.get_role(role_id)
    if not role:
        return fail("角色不存在")

    old_ids = set(db.list_role_permission_ids(role_id))
    new_ids = set(permission_ids)
    add_ids = new_ids - old_ids
    remove_ids = old_ids - new_ids

    for permission_id in add_ids:
        db.insert_role_permission(role_id, permission_id)
    for permission_id in remove_ids:
        db.delete_role_permission(role_id, permission_id)

    db.update_role(role_id, {"updated_at": now()})
    cache.delete(f"role:permissions:{role_id}")
    db.insert_operation_log(admin_id, "assign_role_permissions", role_id)
    return success({"added": len(add_ids), "removed": len(remove_ids)})
```

## 3. 中文代码流程图

输入：管理员 ID、角色 ID、新权限列表

↓

查询：读取角色和旧权限列表

↓

判断：角色是否存在

↓

处理：算出新增权限和删除权限，分别写入或删除

↓

数据变化：角色权限关系变化，权限缓存失效，记录操作日志

↓

输出：新增和删除数量

## 4. 代码扫描分析

输入是什么？admin_id、role_id、permission_ids。

数据来自哪里？后台权限配置页面和数据库旧权限。

核心判断在哪里？角色是否存在，以及新旧权限集合的差异。

修改了什么数据？角色权限关系、角色更新时间、权限缓存、操作日志。

返回什么结果？新增权限数量和删除权限数量。

## 5. 对应母模式

- 修改模式
- 权限控制模式
- 数据转换模式
- 缓存模式

## 6. 对应组合模式

- P005 查询-修改-更新
- P025 去重-转换-保存
- P044 批量修改-收集成功失败
- P067 缓存更新-数据库同步

## 7. 中文动作画面

像给岗位换钥匙：原来有的钥匙先摊开，新清单也摊开，缺的补上，多余的收回。

## 8. 反向设计

如果需求是：“我要修改角色拥有的权限”

需要：

- 数据：角色 ID、旧权限列表、新权限列表
- 判断：角色是否存在、新旧权限有什么差异
- 组合模式：查询修改、集合对比、批量新增删除、缓存失效
- 核心代码：`set`, `-`, `for`, `insert`, `delete`, `cache.delete`

