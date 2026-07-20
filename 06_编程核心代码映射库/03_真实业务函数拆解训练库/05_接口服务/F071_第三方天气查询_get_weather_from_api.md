---
aliases:
  - "F071 第三方天气查询"
  - "get_weather_from_api"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/接口服务"
keywords:
  - "第三方接口"
  - "天气查询"
  - "缓存"
---

# 案例编号：F071

# 函数名称：get_weather_from_api()

---

## 1. 业务需求

系统查询第三方天气接口，并缓存城市天气结果。

---

## 2. 示例代码

```python
def get_weather_from_api(city):
    cache_key = f"weather:{city}"
    cached = cache.get(cache_key)
    if cached:
        return cached

    try:
        response = weather_client.get("/weather", params={"city": city})
    except TimeoutError:
        logging.error(f"天气接口超时 city={city}")
        return {"city": city, "weather": "unknown"}

    if response["status"] != 200:
        return {"city": city, "weather": "unknown"}

    data = response["data"]
    cache.set(cache_key, data, ttl=600)
    return data
```

## 3. 中文代码流程图

输入：城市名称

↓

查询：先查缓存，再请求第三方天气接口

↓

判断：缓存是否命中、接口是否超时、响应是否成功

↓

处理：解析天气数据并写入缓存

↓

数据变化：天气缓存可能新增或更新

↓

输出：天气数据或默认 unknown

## 4. 代码扫描分析

输入是什么？city。

数据来自哪里？业务调用或接口请求。

核心判断在哪里？缓存命中、接口异常、status 状态。

修改了什么数据？天气缓存。

返回什么结果？天气数据或默认结果。

## 5. 对应母模式

- 外部接口模式
- 缓存模式
- 异常恢复模式

## 6. 对应组合模式

- P009 缓存查询-数据库查询
- P010 请求-响应处理
- P070 异常恢复-默认结果
- P057 API状态码判断-解析数据

## 7. 中文动作画面

像先看手边天气便签，没有再打电话问天气服务台，问不到就先写“未知”。

## 8. 反向设计

如果需求是：“我要调用第三方天气接口”

需要：

- 数据：城市、缓存 key、接口响应
- 判断：缓存、超时、状态码
- 组合模式：缓存查询、API 请求、异常兜底、响应判断
- 核心代码：`cache.get`, `try/except`, `client.get`, `if`, `cache.set`

