---
aliases:
  - "F074 刷新第三方Token"
  - "refresh_partner_token"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/接口服务"
keywords:
  - "第三方Token"
  - "缓存"
  - "刷新"
---

# 案例编号：F074

# 函数名称：refresh_partner_token()

---

## 1. 业务需求

第三方接口 Token 过期前，系统主动刷新并缓存新 Token。

---

## 2. 示例代码

```python
def refresh_partner_token(partner_id):
    partner = db.find_partner(partner_id)
    if not partner:
        return {"success": False, "message": "合作方不存在"}

    response = partner_client.post("/token/refresh", {
        "client_id": partner["client_id"],
        "secret": partner["secret"]
    })
    if response["status"] != 200:
        return {"success": False, "message": "刷新 Token 失败"}

    token = response["data"]["access_token"]
    cache.set(f"partner_token:{partner_id}", token, ttl=7000)
    partner["token_updated_at"] = now()
    db.update_partner(partner)
    return {"success": True, "token": token}
```

## 3. 中文代码流程图

输入：合作方 ID

↓

查询：查询合作方配置，调用第三方刷新接口

↓

判断：合作方是否存在、接口响应是否成功

↓

处理：缓存新 Token，更新合作方 Token 更新时间

↓

数据变化：第三方 Token 缓存更新，合作方记录更新时间变化

↓

输出：新 Token 或失败原因

## 4. 代码扫描分析

输入是什么？partner_id。

数据来自哪里？系统任务或接口调用前检查。

核心判断在哪里？合作方存在和 response status。

修改了什么数据？Token 缓存和 partner 更新时间。

返回什么结果？新 Token 或错误消息。

## 5. 对应母模式

- 外部接口模式
- 缓存模式
- 修改模式

## 6. 对应组合模式

- P010 请求-响应处理
- P067 缓存更新-数据库同步
- P057 API状态码判断-解析数据

## 7. 中文动作画面

像外部合作方通行证快过期了，系统拿着合作方资料去换新证，再把新证放进抽屉。

## 8. 反向设计

如果需求是：“我要刷新第三方 Token”

需要：

- 数据：合作方配置、client_id、secret、access_token
- 判断：合作方是否存在、刷新是否成功
- 组合模式：API 请求、缓存更新、数据库更新
- 核心代码：`db.find`, `client.post`, `if`, `cache.set`, `db.update`

