---
aliases:
  - "F002 用户登录"
  - "login_user"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/用户系统"
keywords:
  - "登录"
  - "Token"
  - "密码校验"
---

# 案例编号：F002

# 函数名称：login_user()

---

## 1. 业务需求

用户输入邮箱和密码，系统验证后返回登录 Token。

---

## 2. 示例代码

```python
def login_user(email, password):
    if not email or not password:
        return {"success": False, "message": "账号或密码不能为空"}

    user = db.find_user_by_email(email)
    if not user:
        return {"success": False, "message": "账号不存在"}

    if user["status"] == "frozen":
        return {"success": False, "message": "账号已被冻结"}

    if not check_password(password, user["password_hash"]):
        return {"success": False, "message": "密码错误"}

    token = token_service.create_token(user["id"])
    cache.set(f"login:{user['id']}", token)
    return {"success": True, "token": token}
```

## 3. 中文代码流程图

输入：邮箱、密码

↓

查询：按邮箱查询用户

↓

判断：用户是否存在、是否冻结、密码是否正确

↓

处理：生成 Token，并写入缓存

↓

数据变化：缓存新增登录 Token

↓

输出：Token 或失败原因

## 4. 代码扫描分析

输入是什么？邮箱和密码。

数据来自哪里？登录请求。

核心判断在哪里？用户存在、状态冻结、密码校验。

修改了什么数据？缓存中保存登录 Token。

返回什么结果？登录成功返回 Token，失败返回原因。

## 5. 对应母模式

- 查询模式
- 验证模式
- 缓存模式

## 6. 对应组合模式

- P002 查询-判断-返回
- P015 输入校验-失败抛错
- P067 缓存更新-数据库同步
- P091 统一响应-成功失败包装

## 7. 中文动作画面

像进公司门禁：先查有没有这个员工，再看是否被停用，再核对密码，全部通过才发通行证。

## 8. 反向设计

如果需求是：“我要实现用户登录”

需要：

- 数据：邮箱、密码、用户状态、密码哈希
- 判断：账号是否存在、是否冻结、密码是否正确
- 组合模式：查询判断、输入校验、缓存写入、统一响应
- 核心代码：`if`, `not`, `db.find`, `cache.set`, `return`

