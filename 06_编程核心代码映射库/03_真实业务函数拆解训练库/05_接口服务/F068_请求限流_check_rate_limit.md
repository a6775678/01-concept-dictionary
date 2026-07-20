---
aliases:
  - "F068 请求限流"
  - "check_rate_limit"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/接口服务"
keywords:
  - "限流"
  - "缓存计数"
  - "接口保护"
---

# 案例编号：F068

# 函数名称：check_rate_limit()

---

## 1. 业务需求

限制同一用户一分钟内最多调用接口 60 次。

---

## 2. 示例代码

```python
def check_rate_limit(user_id, api_name):
    limit = 60
    ttl_seconds = 60
    minute = now().strftime("%Y%m%d%H%M")
    key = f"rate:{api_name}:{user_id}:{minute}"

    count = cache.get(key) or 0
    if count >= limit:
        logging.warning("rate limit blocked user=%s api=%s", user_id, api_name)
        return fail("请求太频繁")

    next_count = count + 1
    cache.set(key, next_count, ttl=ttl_seconds)
    return None
```

## 3. 中文代码流程图

输入：用户 ID、接口名称

↓

查询：读取缓存中的访问次数

↓

判断：访问次数是否超过 60

↓

处理：次数加一并写回缓存

↓

数据变化：缓存中的接口访问计数增加

↓

输出：通过或限流失败

## 4. 代码扫描分析

输入是什么？user_id 和 api_name。

数据来自哪里？接口请求上下文。

核心判断在哪里？`if count >= 60`。

修改了什么数据？缓存计数。

返回什么结果？None 或失败响应。

## 5. 对应母模式

- 缓存模式
- 验证模式
- 权限控制模式

## 6. 对应组合模式

- P055 幂等检查-防重复提交
- P067 缓存更新-数据库同步
- P007 验证-通过-执行

## 7. 中文动作画面

像门口计数器记录每个人一分钟进出次数，超过次数就先拦下。

## 8. 反向设计

如果需求是：“我要限制接口访问频率”

需要：

- 数据：用户 ID、接口名、访问次数、时间窗口
- 判断：次数是否超过阈值
- 组合模式：缓存计数、验证拦截、统一失败响应
- 核心代码：`cache.get`, `if`, `>=`, `cache.set`, `ttl`
