---
aliases:
  - "F076 批量查询接口"
  - "batch_get_users_api"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/接口服务"
keywords:
  - "批量查询"
  - "用户接口"
  - "ID映射"
---

# 案例编号：F076

# 函数名称：batch_get_users_api()

---

## 1. 业务需求

接口接收一批用户 ID，返回对应用户信息。

---

## 2. 示例代码

```python
def batch_get_users_api(request):
    data = request.json()
    user_ids = data.get("user_ids", [])
    if not user_ids:
        return fail("user_ids 不能为空")

    if len(user_ids) > 100:
        return fail("一次最多查询 100 个用户")

    users = db.find_users(user_ids)
    user_map = {}
    for user in users:
        user_map[user["id"]] = {
            "id": user["id"],
            "nickname": user["nickname"],
            "avatar": user.get("avatar")
        }

    return success({"users": user_map})
```

## 3. 中文代码流程图

输入：HTTP 请求中的 user_ids

↓

查询：批量查询用户

↓

判断：user_ids 是否为空、数量是否超过限制

↓

处理：把用户列表转换成 id 到用户信息的映射

↓

数据变化：用户列表变成 user_map

↓

输出：统一响应中的用户映射

## 4. 代码扫描分析

输入是什么？user_ids。

数据来自哪里？前端或内部服务批量查询请求。

核心判断在哪里？空列表和数量上限。

修改了什么数据？不改数据库，只生成 user_map。

返回什么结果？用户映射字典。

## 5. 对应母模式

- 查询模式
- 数据转换模式
- 验证模式

## 6. 对应组合模式

- P043 批量查询-按ID映射
- P031 字段映射-生成新字典
- P007 验证-通过-执行

## 7. 中文动作画面

像拿一批会员编号去档案室，批量取回资料后按编号排成索引册。

## 8. 反向设计

如果需求是：“我要批量查询用户信息”

需要：

- 数据：用户 ID 列表、用户字段
- 判断：列表是否为空、数量是否超限
- 组合模式：批量查询、ID 映射、字段映射
- 核心代码：`json`, `get`, `len`, `db.find_users`, `for`, `dict`

