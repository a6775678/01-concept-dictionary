---
aliases:
  - "F088 修改系统配置"
  - "update_system_config"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/后台管理"
keywords:
  - "系统配置"
  - "缓存失效"
  - "操作日志"
---

# 案例编号：F088

# 函数名称：update_system_config()

---

## 1. 业务需求

后台修改系统配置，保存新值并让缓存失效。

---

## 2. 示例代码

```python
def update_system_config(admin_id, key, value):
    config = db.get_system_config(key)
    if not config:
        return fail("配置不存在")
    if config["locked"]:
        return fail("配置已锁定")

    old_value = config["value"]
    db.update_system_config(key, {"value": value, "updated_by": admin_id})
    cache.delete(f"config:{key}")
    db.insert_operation_log(admin_id, "update_config", key, {
        "old_value": old_value,
        "new_value": value
    })

    if key in ["payment_enabled", "sms_enabled"]:
        queue.publish("config_changed", {"key": key, "value": value})
    return success({"key": key, "value": value})
```

## 3. 中文代码流程图

输入：管理员 ID、配置 key、新值

↓

查询：读取当前配置

↓

判断：配置是否存在、是否锁定、是否需要通知其他系统

↓

处理：更新配置、删除缓存、记录日志、必要时发消息

↓

数据变化：配置值改变，缓存失效，新增操作日志，可能新增队列消息

↓

输出：更新后的配置 key 和 value

## 4. 代码扫描分析

输入是什么？admin_id、key、value。

数据来自哪里？后台系统配置页面和配置表。

核心判断在哪里？配置是否存在、是否 locked、key 是否属于需要通知的配置。

修改了什么数据？配置表、缓存、操作日志、消息队列。

返回什么结果？更新后的配置。

## 5. 对应母模式

- 修改模式
- 缓存模式
- 日志监控模式
- 队列异步模式

## 6. 对应组合模式

- P005 查询-修改-更新
- P067 缓存更新-数据库同步
- P061 日志上下文-关键节点记录
- P029 队列入队-异步消费

## 7. 中文动作画面

像管理员更换公告栏规则：先确认这张规则卡能改，换上新内容，再通知各个窗口按新规则执行。

## 8. 反向设计

如果需求是：“我要后台修改系统配置”

需要：

- 数据：配置 key、新值、管理员
- 判断：配置是否存在、是否允许修改、是否要通知其他服务
- 组合模式：查询修改、缓存失效、操作日志、消息通知
- 核心代码：`get`, `if`, `update`, `cache.delete`, `queue.publish`, `return`

