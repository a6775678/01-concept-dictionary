---
aliases:
  - "F006 用户详情"
  - "get_user_detail"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/用户系统"
keywords:
  - "用户查询"
  - "详情组装"
  - "缓存读取"
---

# 案例编号：F006

# 函数名称：get_user_detail()

---

## 1. 业务需求

查询用户详情，优先读缓存，缓存没有再查询数据库并组装角色信息。

---

## 2. 示例代码

```python
def get_user_detail(user_id):
    cached = cache.get(f"user:{user_id}")
    if cached:
        return cached

    user = db.find_user(user_id)
    if not user or user["status"] == "deleted":
        return None

    roles = db.find_roles_by_user(user_id)
    result = {
        "id": user["id"],
        "nickname": user["nickname"],
        "status": user["status"],
        "roles": roles
    }
    cache.set(f"user:{user_id}", result)
    return result
```

## 3. 中文代码流程图

输入：用户 ID

↓

查询：先查缓存，再查用户和角色

↓

判断：缓存是否命中、用户是否存在、是否已删除

↓

处理：组装用户详情字段

↓

数据变化：缓存写入用户详情

↓

输出：用户详情或空结果

## 4. 代码扫描分析

输入是什么？用户 ID。

数据来自哪里？用户详情接口或内部服务调用。

核心判断在哪里？缓存命中、用户不存在或已删除。

修改了什么数据？写入用户详情缓存。

返回什么结果？详情字典或 None。

## 5. 对应母模式

- 查询模式
- 缓存模式
- 数据转换模式

## 6. 对应组合模式

- P009 缓存查询-数据库查询
- P046 详情查询-关联数据组装
- P031 字段映射-生成新字典

## 7. 中文动作画面

像查会员资料：先翻手边抽屉，有就直接给；没有就去档案室拿主档案和角色卡，再整理成一张详情表。

## 8. 反向设计

如果需求是：“我要查询用户详情”

需要：

- 数据：用户 ID、用户记录、角色列表
- 判断：缓存是否命中、用户是否有效
- 组合模式：缓存查询、详情组装、字段映射
- 核心代码：`cache.get`, `db.find`, `if`, `dict`, `cache.set`

