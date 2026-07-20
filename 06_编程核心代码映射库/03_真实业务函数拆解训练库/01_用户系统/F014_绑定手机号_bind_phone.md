---
aliases:
  - "F014 绑定手机号"
  - "bind_phone"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/用户系统"
keywords:
  - "绑定手机"
  - "验证码"
  - "唯一性检查"
---

# 案例编号：F014

# 函数名称：bind_phone()

---

## 1. 业务需求

用户通过短信验证码绑定手机号。

---

## 2. 示例代码

```python
def bind_phone(user_id, phone, code):
    phone = phone.strip().replace(" ", "")
    saved_code = cache.get(f"sms:{phone}")
    if saved_code != code:
        return {"success": False, "message": "验证码错误"}

    exists = db.find_user_by_phone(phone)
    if exists and exists["id"] != user_id:
        return {"success": False, "message": "手机号已被绑定"}

    user = db.find_user(user_id)
    if not user:
        return {"success": False, "message": "用户不存在"}

    user["phone"] = phone
    db.update_user(user)
    cache.delete(f"sms:{phone}")
    return {"success": True, "message": "绑定成功"}
```

## 3. 中文代码流程图

输入：用户 ID、手机号、验证码

↓

查询：读取短信验证码，查询手机号是否被占用，查询用户

↓

判断：验证码是否正确、手机号是否被别人绑定、用户是否存在

↓

处理：清洗手机号，写入用户资料，删除验证码缓存

↓

数据变化：用户手机号变化，短信验证码缓存失效

↓

输出：绑定成功或失败原因

## 4. 代码扫描分析

输入是什么？用户 ID、手机号、验证码。

数据来自哪里？手机号绑定接口。

核心判断在哪里？验证码和手机号唯一性。

修改了什么数据？用户 phone 字段和短信验证码缓存。

返回什么结果？绑定结果。

## 5. 对应母模式

- 验证模式
- 创建模式
- 修改模式

## 6. 对应组合模式

- P037 数据标准化-统一格式
- P041 唯一性检查-创建对象
- P005 查询-修改-更新
- P060 缓存失效-重新加载

## 7. 中文动作画面

像把手机号写进会员档案前，先核对短信小票，再查这个号码有没有被别人登记。

## 8. 反向设计

如果需求是：“我要实现手机号绑定”

需要：

- 数据：用户 ID、手机号、验证码
- 判断：验证码是否正确、手机号是否重复、用户是否存在
- 组合模式：数据清洗、唯一性检查、查询修改更新、缓存失效
- 核心代码：`strip`, `cache.get`, `if`, `db.find`, `db.update`

