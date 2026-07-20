---
aliases:
  - "F089 恢复误删数据"
  - "restore_deleted_record"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/后台管理"
keywords:
  - "数据恢复"
  - "软删除"
  - "事务"
---

# 案例编号：F089

# 函数名称：restore_deleted_record()

---

## 1. 业务需求

后台把误删的数据从软删除状态恢复为正常状态。

---

## 2. 示例代码

```python
def restore_deleted_record(admin_id, table_name, record_id):
    record = db.get_record(table_name, record_id)
    if not record:
        return fail("数据不存在")
    if record["deleted_at"] is None:
        return fail("数据未删除")

    with db.transaction():
        db.update_record(table_name, record_id, {
            "deleted_at": None,
            "restored_at": now(),
            "restored_by": admin_id
        })
        db.insert_operation_log(admin_id, "restore_record", record_id)

    cache.delete(f"{table_name}:{record_id}")
    return success({"record_id": record_id, "status": "restored"})
```

## 3. 中文代码流程图

输入：管理员 ID、表名、记录 ID

↓

查询：读取目标记录

↓

判断：记录是否存在、是否确实被删除

↓

处理：事务内恢复数据并记录日志

↓

数据变化：deleted_at 清空，新增恢复信息，缓存失效

↓

输出：恢复成功状态

## 4. 代码扫描分析

输入是什么？admin_id、table_name、record_id。

数据来自哪里？后台数据管理页面和数据库记录。

核心判断在哪里？记录是否存在、deleted_at 是否为空。

修改了什么数据？目标业务表、操作日志、缓存。

返回什么结果？record_id 和 restored 状态。

## 5. 对应母模式

- 修改模式
- 删除模式
- 数据库存储模式
- 缓存模式

## 6. 对应组合模式

- P049 删除改状态-软删除
- P059 数据库事务-失败回滚
- P067 缓存更新-数据库同步
- P048 修改字段-记录操作日志

## 7. 中文动作画面

像档案室把误放进“作废箱”的档案拿回来：先确认档案真的在作废箱，再登记恢复记录，最后放回正常柜子。

## 8. 反向设计

如果需求是：“我要恢复一条误删数据”

需要：

- 数据：表名、记录 ID、管理员
- 判断：数据是否存在、是否处于删除状态
- 组合模式：查询判断、事务更新、软删除恢复、缓存失效
- 核心代码：`get`, `if`, `transaction`, `update`, `cache.delete`, `return`

