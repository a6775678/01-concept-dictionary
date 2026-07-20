---
aliases:
  - "F011 重置密码"
  - "reset_password"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/用户系统"
keywords:
  - "重置密码"
  - "验证码"
  - "缓存"
---

# 案例编号：F011

# 函数名称：reset_password()

---

## 1. 业务需求

用户忘记密码时，通过邮箱验证码重置新密码。

---

## 2. 示例代码

```python
def reset_password(email, code, new_password):
    if not email or not code or not new_password:
        return {"success": False, "message": "参数不能为空"}

    saved_code = cache.get(f"reset:{email}")
    if saved_code != code:
        return {"success": False, "message": "验证码错误"}

    user = db.find_user_by_email(email)
    if not user:
        return {"success": False, "message": "用户不存在"}

    user["password_hash"] = hash_password(new_password)
    db.update_user(user)
    cache.delete(f"reset:{email}")
    cache.delete(f"login:{user['id']}")
    return {"success": True, "message": "密码已重置"}
```

## 3. 中文代码流程图

输入：邮箱、验证码、新密码

↓

查询：读取验证码缓存，查询用户

↓

判断：参数是否完整、验证码是否正确、用户是否存在

↓

处理：更新密码，删除验证码缓存和登录缓存

↓

数据变化：密码更新，相关缓存失效

↓

输出：重置结果

## 4. 代码扫描分析

输入是什么？邮箱、验证码、新密码。

数据来自哪里？忘记密码页面。

核心判断在哪里？验证码比较。

修改了什么数据？用户密码哈希、验证码缓存、登录缓存。

返回什么结果？重置成功或错误提示。

## 5. 对应母模式

- 验证模式
- 修改模式
- 缓存模式

## 6. 对应组合模式

- P007 验证-通过-执行
- P005 查询-修改-更新
- P060 缓存失效-重新加载

## 7. 中文动作画面

像忘带钥匙时，先核对短信验证码，确认是本人后换新锁，并清掉旧通行证。

## 8. 反向设计

如果需求是：“我要实现忘记密码”

需要：

- 数据：邮箱、验证码、新密码
- 判断：验证码是否正确、用户是否存在
- 组合模式：验证通过执行、查询修改更新、缓存失效
- 核心代码：`cache.get`, `if`, `db.find`, `hash_password`, `cache.delete`

