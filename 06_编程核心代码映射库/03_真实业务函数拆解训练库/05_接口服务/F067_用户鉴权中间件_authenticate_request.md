---
aliases:
  - "F067 用户鉴权中间件"
  - "authenticate_request"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/接口服务"
keywords:
  - "鉴权"
  - "Token"
  - "中间件"
---

# 案例编号：F067

# 函数名称：authenticate_request()

---

## 1. 业务需求

接口请求进入业务前，先校验 Token 并把用户信息挂到 request 上。

---

## 2. 示例代码

```python
def authenticate_request(request):
    token = request.headers.get("Authorization")
    if not token:
        return fail("未登录")

    payload = token_service.verify(token.replace("Bearer ", ""))
    if not payload:
        return fail("登录已过期")

    user = cache.get(f"user:{payload['user_id']}")
    if not user:
        user = db.find_user(payload["user_id"])
        cache.set(f"user:{payload['user_id']}", user)

    if not user or user["status"] != "active":
        return fail("账号不可用")

    request.user = user
    return None
```

## 3. 中文代码流程图

输入：HTTP 请求

↓

查询：读取 Header Token，解析 Token，查询用户缓存或数据库

↓

判断：Token 是否存在、是否有效、用户是否可用

↓

处理：把用户信息挂到 request

↓

数据变化：request 增加 user，用户缓存可能被写入

↓

输出：None 表示通过，或失败响应

## 4. 代码扫描分析

输入是什么？request。

数据来自哪里？接口请求 Header。

核心判断在哪里？token 校验和用户状态判断。

修改了什么数据？request.user 和用户缓存。

返回什么结果？失败响应或 None。

## 5. 对应母模式

- 权限控制模式
- 缓存模式
- 验证模式

## 6. 对应组合模式

- P058 请求Header带Token
- P009 缓存查询-数据库查询
- P026 权限检查-拒绝或继续

## 7. 中文动作画面

像进办公楼前先刷门禁卡，保安核对通行证和员工状态，通过后才让你进入业务大厅。

## 8. 反向设计

如果需求是：“我要给接口加登录校验”

需要：

- 数据：Authorization Header、Token payload、用户状态
- 判断：Token 是否存在、是否过期、用户是否 active
- 组合模式：Header Token、缓存查询、权限守门
- 核心代码：`headers.get`, `verify`, `cache.get`, `if`, `request.user`

