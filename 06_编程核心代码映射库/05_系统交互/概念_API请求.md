---
aliases:
  - "API请求"
  - "API request"
  - "HTTP请求"
tags:
  - "概念字典/编程核心代码"
  - "代码原子/系统交互"
keywords:
  - "接口"
  - "请求"
  - "响应"
---

# API请求

## 1. 一句话解释

API 请求是程序向另一个系统发送请求并拿回结果。

## 2. 代码形状

```python
response = requests.get("https://api.example.com/users")
data = response.json()
```

## 3. 中文动作画面

像给另一个系统发消息，请它把查询结果回复回来。

## 4. 程序行为

程序通过网络调用外部或内部接口。

## 5. 业务用途

常用于登录、支付、短信、第三方数据、前后端通信。

## 6. 常见组合

`try`, `except`, `JSON转换`, `logging`, `超时`

## 7. 出现位置

- 调用支付、短信、登录、第三方服务
- 前后端通信处

## 8. 反向预测

需求：需求里出现“向另一个系统要数据或提交数据”

想到：requests + json + try
