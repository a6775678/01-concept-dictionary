---
aliases:
  - "F003 修改资料"
  - "update_profile"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/用户系统"
keywords:
  - "用户资料"
  - "更新"
  - "缓存失效"
---

# 案例编号：F003

# 函数名称：update_profile()

---

## 1. 业务需求

用户修改昵称和头像，系统保存新资料并刷新缓存。

---

## 2. 示例代码

```python
def update_profile(user_id, nickname, avatar):
    user = db.find_user(user_id)
    if not user:
        return {"success": False, "message": "用户不存在"}

    changes = {}
    if nickname:
        changes["nickname"] = nickname.strip()
    if avatar:
        changes["avatar"] = avatar

    if not changes:
        return {"success": False, "message": "没有需要修改的内容"}

    user.update(changes)
    db.update_user(user)
    cache.delete(f"user:{user_id}")
    logging.info(f"用户资料已更新 user_id={user_id}")
    return {"success": True, "data": user}
```

## 3. 中文代码流程图

输入：用户 ID、昵称、头像

↓

查询：按用户 ID 查询用户

↓

判断：用户是否存在、是否有修改内容

↓

处理：清洗昵称、合并修改字段、更新数据库

↓

数据变化：用户资料变化，用户缓存失效

↓

输出：更新后的用户资料

## 4. 代码扫描分析

输入是什么？用户 ID、新昵称、新头像。

数据来自哪里？个人资料编辑接口。

核心判断在哪里？用户不存在、changes 为空。

修改了什么数据？用户表字段和用户缓存。

返回什么结果？更新后的用户数据或错误提示。

## 5. 对应母模式

- 修改模式
- 查询模式
- 缓存模式

## 6. 对应组合模式

- P005 查询-修改-更新
- P037 数据标准化-统一格式
- P060 缓存失效-重新加载
- P048 修改字段-记录操作日志

## 7. 中文动作画面

像用户拿着资料卡来改信息，工作人员先找到旧档案，只改用户填了的新内容，最后把旧复印件扔掉。

## 8. 反向设计

如果需求是：“我要实现修改个人资料”

需要：

- 数据：用户 ID、可修改字段
- 判断：用户是否存在、是否真的有改动
- 组合模式：查询修改更新、数据清洗、缓存失效、日志记录
- 核心代码：`db.find`, `if`, `dict`, `update`, `cache.delete`

