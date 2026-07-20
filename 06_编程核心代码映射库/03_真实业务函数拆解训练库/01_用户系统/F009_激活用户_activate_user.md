---
aliases:
  - "F009 激活用户"
  - "activate_user"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/用户系统"
keywords:
  - "激活"
  - "状态迁移"
  - "Token校验"
---

# 案例编号：F009

# 函数名称：activate_user()

---

## 1. 业务需求

用户点击邮件中的激活链接，系统校验激活码后激活账号。

---

## 2. 示例代码

```python
def activate_user(email, activate_code):
    user = db.find_user_by_email(email)
    if not user:
        return {"success": False, "message": "用户不存在"}

    saved_code = cache.get(f"activate:{email}")
    if saved_code != activate_code:
        return {"success": False, "message": "激活码无效"}

    if user["status"] == "active":
        return {"success": True, "message": "账号已激活"}

    user["status"] = "active"
    user["activated_at"] = now()
    db.update_user(user)
    cache.delete(f"activate:{email}")
    return {"success": True, "message": "激活成功"}
```

## 3. 中文代码流程图

输入：邮箱、激活码

↓

查询：查询用户、读取缓存中的激活码

↓

判断：用户是否存在、激活码是否一致、是否已激活

↓

处理：更新用户状态，删除激活码缓存

↓

数据变化：用户变为 active，激活码缓存被删除

↓

输出：激活成功或失败原因

## 4. 代码扫描分析

输入是什么？邮箱和激活码。

数据来自哪里？邮件激活链接。

核心判断在哪里？缓存激活码和传入激活码是否一致。

修改了什么数据？用户状态、激活时间、激活码缓存。

返回什么结果？激活结果。

## 5. 对应母模式

- 状态迁移模式
- 验证模式
- 缓存模式

## 6. 对应组合模式

- P008 状态读取-状态判断-状态改变
- P007 验证-通过-执行
- P060 缓存失效-重新加载

## 7. 中文动作画面

像用户拿着邮件验证码到柜台，柜台核对号码正确后，把账号档案盖上“已激活”章。

## 8. 反向设计

如果需求是：“我要实现邮箱激活”

需要：

- 数据：邮箱、激活码、用户状态
- 判断：用户是否存在、验证码是否正确、是否已激活
- 组合模式：状态迁移、缓存读取、验证通过执行
- 核心代码：`db.find`, `cache.get`, `if`, `status`, `cache.delete`

