---
aliases:
  - "F001 用户注册"
  - "register_user"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/用户系统"
keywords:
  - "注册"
  - "创建用户"
  - "唯一性检查"
---

# 案例编号：F001

# 函数名称：register_user()

---

## 1. 业务需求

用户提交邮箱、密码和昵称，需要创建一个新账号。

---

## 2. 示例代码

```python
def register_user(email, password, nickname):
    if not email or not password:
        return {"success": False, "message": "邮箱和密码不能为空"}

    exists = db.find_user_by_email(email)
    if exists:
        return {"success": False, "message": "邮箱已注册"}

    user = {
        "email": email,
        "nickname": nickname or "新用户",
        "password_hash": hash_password(password),
        "status": "active"
    }
    user_id = db.insert_user(user)
    logging.info(f"用户注册成功 user_id={user_id}")
    return {"success": True, "user_id": user_id}
```

## 3. 中文代码流程图

输入：邮箱、密码、昵称

↓

查询：按邮箱查询是否已有用户

↓

判断：必填是否为空、邮箱是否重复

↓

处理：组装用户资料、密码加密、设置默认状态

↓

数据变化：数据库新增一条用户记录

↓

输出：注册成功和 user_id，或失败原因

## 4. 代码扫描分析

输入是什么？邮箱、密码、昵称。

数据来自哪里？注册表单或注册接口请求。

核心判断在哪里？`if not email or not password` 和 `if exists`。

修改了什么数据？新增用户记录。

返回什么结果？成功返回 user_id，失败返回错误消息。

## 5. 对应母模式

- 创建模式
- 验证模式
- 日志监控模式

## 6. 对应组合模式

- P041 唯一性检查-创建对象
- P019 数据库新增-返回ID
- P061 日志上下文-关键节点记录
- P091 统一响应-成功失败包装

## 7. 中文动作画面

像办会员卡：先检查表格有没有必填项，再查这个邮箱有没有办过，没办过就建新档案并给一个会员编号。

## 8. 反向设计

如果需求是：“我要实现用户注册”

需要：

- 数据：邮箱、密码、昵称
- 判断：必填是否为空、邮箱是否重复
- 组合模式：唯一性检查、创建对象、统一响应、日志记录
- 核心代码：`if`, `db.find`, `dict`, `db.insert`, `return`

