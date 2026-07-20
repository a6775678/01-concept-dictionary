---
aliases:
  - "请求Header带Token"
tags:
  - "概念字典/代码组合模式"
  - "代码组合模式/第二批"
keywords:
  - "Token"
  - "Header"
  - "业务代码模式"
---

# 请求Header带Token

## 1. 代码组合

```python
headers = {
    "Authorization": f"Bearer {token}"
}
response = requests.get(url, headers=headers)
return response.json()
```

## 2. 中文流程画面

像去外部系统办事时，除了申请单，还要递上一张身份通行证。

## 3. 程序行为

把 token 放进请求头，再发送 API 请求。

## 4. 数据变化

输入数据：接口地址和 token。

中间变化：token 被包装成 headers 字典，随请求一起发送。

输出结果：接口返回的数据。

## 5. 业务用途

用于调用需要登录态、访问令牌、第三方授权的接口。

## 6. 常见出现位置

- interface
- service
- controller

## 7. 反向预测

看到需求：调用外部接口时要带身份凭证。

会想到：dict headers + token + API请求

## 8. 关联原子代码

- dict
- string
- API请求
- JSON转换
- return

