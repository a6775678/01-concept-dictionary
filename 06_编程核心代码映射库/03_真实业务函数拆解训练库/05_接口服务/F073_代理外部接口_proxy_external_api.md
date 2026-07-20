---
aliases:
  - "F073 代理外部接口"
  - "proxy_external_api"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/接口服务"
keywords:
  - "API代理"
  - "外部接口"
  - "错误处理"
---

# 案例编号：F073

# 函数名称：proxy_external_api()

---

## 1. 业务需求

后端代理请求外部接口，隐藏真实接口地址并统一错误响应。

---

## 2. 示例代码

```python
def proxy_external_api(request):
    params = request.json()
    if not params.get("resource_id"):
        return fail("resource_id 不能为空")

    headers = {
        "Authorization": f"Bearer {config['api_token']}"
    }
    try:
        response = http_client.get(
            config["external_url"],
            params=params,
            headers=headers,
            timeout=3
        )
    except TimeoutError:
        return fail("外部服务超时")

    if response["status_code"] != 200:
        return fail("外部服务异常")
    return success(response["data"])
```

## 3. 中文代码流程图

输入：HTTP 请求参数

↓

查询：读取请求参数和配置 Token

↓

判断：参数是否完整、外部接口是否超时、状态码是否成功

↓

处理：带 Header 调用外部接口，并包装响应

↓

数据变化：外部响应变成内部统一响应

↓

输出：success 或 fail 响应

## 4. 代码扫描分析

输入是什么？request。

数据来自哪里？前端接口请求。

核心判断在哪里？resource_id、TimeoutError、status_code。

修改了什么数据？不改数据库，只代理数据。

返回什么结果？统一响应。

## 5. 对应母模式

- 外部接口模式
- 验证模式
- 异常恢复模式

## 6. 对应组合模式

- P058 请求Header带Token
- P057 API状态码判断-解析数据
- P028 API超时-重试-失败兜底
- P091 统一响应-成功失败包装

## 7. 中文动作画面

像内部窗口替用户去外部窗口办事，自己带通行证，外部窗口失败时统一给用户解释。

## 8. 反向设计

如果需求是：“我要代理外部接口”

需要：

- 数据：请求参数、外部地址、Token
- 判断：参数、超时、状态码
- 组合模式：Header Token、API 请求、异常兜底、统一响应
- 核心代码：`params`, `headers`, `try/except`, `http_client.get`, `status_code`

