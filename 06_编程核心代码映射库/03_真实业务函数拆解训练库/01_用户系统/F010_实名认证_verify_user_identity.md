---
aliases:
  - "F010 实名认证"
  - "verify_user_identity"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/用户系统"
keywords:
  - "实名认证"
  - "第三方接口"
  - "状态更新"
---

# 案例编号：F010

# 函数名称：verify_user_identity()

---

## 1. 业务需求

用户提交姓名和身份证号，系统调用第三方接口完成实名认证。

---

## 2. 示例代码

```python
def verify_user_identity(user_id, real_name, id_card):
    if not real_name or not id_card:
        return {"success": False, "message": "实名信息不能为空"}

    user = db.find_user(user_id)
    if not user:
        return {"success": False, "message": "用户不存在"}

    response = identity_api.verify(real_name, id_card)
    if response["status"] != "passed":
        return {"success": False, "message": response.get("message", "认证失败")}

    user["real_name"] = real_name
    user["id_card"] = mask_id_card(id_card)
    user["verified"] = True
    db.update_user(user)
    return {"success": True, "message": "认证成功"}
```

## 3. 中文代码流程图

输入：用户 ID、姓名、身份证号

↓

查询：查询用户，调用第三方认证接口

↓

判断：实名信息是否完整、用户是否存在、认证是否通过

↓

处理：保存实名状态和脱敏身份证号

↓

数据变化：用户认证状态变为已认证

↓

输出：认证成功或失败原因

## 4. 代码扫描分析

输入是什么？用户 ID、真实姓名、身份证号。

数据来自哪里？实名认证表单。

核心判断在哪里？第三方认证结果 `response["status"]`。

修改了什么数据？用户实名字段和 verified 状态。

返回什么结果？认证结果。

## 5. 对应母模式

- 外部接口模式
- 验证模式
- 修改模式

## 6. 对应组合模式

- P010 请求-响应处理
- P057 API状态码判断-解析数据
- P005 查询-修改-更新
- P091 统一响应-成功失败包装

## 7. 中文动作画面

像柜台收到身份证信息，先交给公安窗口核验，核验通过后才在用户档案上盖“已实名”章。

## 8. 反向设计

如果需求是：“我要实现实名认证”

需要：

- 数据：用户 ID、姓名、身份证号
- 判断：字段是否完整、用户是否存在、第三方是否通过
- 组合模式：API 请求、响应判断、查询修改更新
- 核心代码：`if`, `db.find`, `identity_api.verify`, `response`, `db.update`

