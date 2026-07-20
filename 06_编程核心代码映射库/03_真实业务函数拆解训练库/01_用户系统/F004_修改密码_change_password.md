---
aliases:
  - "F004 修改密码"
  - "change_password"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/用户系统"
keywords:
  - "密码"
  - "安全校验"
  - "Token失效"
---

# 案例编号：F004

# 函数名称：change_password()

---

## 1. 业务需求

用户输入旧密码和新密码，校验通过后更新密码并让旧登录失效。

---

## 2. 示例代码

```python
def change_password(user_id, old_password, new_password):
    if not old_password or not new_password:
        return {"success": False, "message": "密码不能为空"}

    user = db.find_user(user_id)
    if not user:
        return {"success": False, "message": "用户不存在"}

    if not check_password(old_password, user["password_hash"]):
        return {"success": False, "message": "旧密码错误"}

    user["password_hash"] = hash_password(new_password)
    db.update_user(user)
    cache.delete(f"login:{user_id}")
    logging.info(f"用户修改密码 user_id={user_id}")
    return {"success": True, "message": "密码已修改"}
```

## 3. 中文代码流程图

输入：用户 ID、旧密码、新密码

↓

查询：查询当前用户

↓

判断：密码是否为空、用户是否存在、旧密码是否正确

↓

处理：新密码加密，更新用户记录，删除登录缓存

↓

数据变化：密码哈希变化，旧 Token 失效

↓

输出：修改成功或失败原因

## 4. 代码扫描分析

输入是什么？用户 ID、旧密码、新密码。

数据来自哪里？修改密码表单。

核心判断在哪里？旧密码校验。

修改了什么数据？用户密码哈希和登录缓存。

返回什么结果？成功提示或错误提示。

## 5. 对应母模式

- 验证模式
- 修改模式
- 缓存模式

## 6. 对应组合模式

- P007 验证-通过-执行
- P005 查询-修改-更新
- P060 缓存失效-重新加载
- P061 日志上下文-关键节点记录

## 7. 中文动作画面

像换门锁：先确认你是屋主，再核对旧钥匙，旧钥匙对了才换新锁，并让旧钥匙失效。

## 8. 反向设计

如果需求是：“我要实现修改密码”

需要：

- 数据：用户 ID、旧密码、新密码
- 判断：用户是否存在、旧密码是否正确
- 组合模式：验证通过执行、查询修改更新、缓存失效
- 核心代码：`if`, `check_password`, `hash_password`, `db.update`, `cache.delete`

