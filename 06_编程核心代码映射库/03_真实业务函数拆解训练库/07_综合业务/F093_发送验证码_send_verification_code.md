---
aliases:
  - "F093 发送验证码"
  - "send_verification_code"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/综合业务"
keywords:
  - "验证码"
  - "短信"
  - "缓存"
---

# 案例编号：F093

# 函数名称：send_verification_code()

---

## 1. 业务需求

用户请求短信验证码时，限制频率、生成验证码并发送短信。

---

## 2. 示例代码

```python
def send_verification_code(phone, scene):
    if not phone_validator.is_valid(phone):
        return fail("手机号格式错误")

    rate_key = f"sms:rate:{scene}:{phone}"
    send_count = cache.get(rate_key) or 0
    if send_count >= 3:
        return fail("发送过于频繁")

    code = random_code(6)
    cache.set(f"sms:code:{scene}:{phone}", code, ttl=300)
    cache.set(rate_key, send_count + 1, ttl=3600)

    result = sms_client.send(phone, f"验证码是 {code}")
    db.insert_sms_log({"phone": phone, "scene": scene, "success": result["success"]})
    if not result["success"]:
        return fail("短信发送失败")
    return success({"expire_seconds": 300})
```

## 3. 中文代码流程图

输入：手机号、业务场景

↓

查询：读取发送次数缓存

↓

判断：手机号是否合法、是否超过发送频率、短信是否发送成功

↓

处理：生成验证码，写入缓存，调用短信接口，记录发送日志

↓

数据变化：新增验证码缓存、频率缓存、短信日志

↓

输出：验证码有效期或失败原因

## 4. 代码扫描分析

输入是什么？phone 和 scene。

数据来自哪里？用户请求、缓存、短信服务。

核心判断在哪里？手机号校验、发送次数限制、短信发送结果。

修改了什么数据？缓存和短信日志。

返回什么结果？验证码有效时间或失败提示。

## 5. 对应母模式

- 验证模式
- 缓存模式
- 外部接口模式
- 日志监控模式

## 6. 对应组合模式

- P007 验证-通过-执行
- P067 缓存更新-数据库同步
- P010 请求-响应处理
- P061 日志上下文-关键节点记录

## 7. 中文动作画面

像服务台发号码牌：先看手机号写得对不对，再看这个人今天领了几次，没超次数才发新号码牌。

## 8. 反向设计

如果需求是：“我要发送短信验证码”

需要：

- 数据：手机号、场景、验证码、发送次数
- 判断：手机号格式、频率限制、短信结果
- 组合模式：参数校验、缓存计数、外部接口、日志记录
- 核心代码：`if`, `cache.get`, `cache.set`, `sms_client.send`, `insert`, `return`

