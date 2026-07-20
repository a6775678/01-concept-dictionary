---
aliases:
  - "dict"
  - "dictionary"
  - "字典"
tags:
  - "概念字典/编程核心代码"
  - "代码原子/数据基础"
keywords:
  - "键值对"
  - "字段"
  - "配置"
---

# dict

## 1. 一句话解释

dict 用 key 找 value，像按字段名读取资料。

## 2. 代码形状

```python
user = {"id": 1, "name": "Alice", "role": "admin"}
```

## 3. 中文动作画面

像通讯录，知道“姓名”这个标签，就能直接找到对应内容。

## 4. 程序行为

程序用键值对保存数据，并通过 key 快速取值。

## 5. 业务用途

常用于用户信息、接口数据、配置项、数据库一行记录。

## 6. 常见组合

`get`, `update`, `json`, `for key, value in`

## 7. 出现位置

- 接口 JSON 数据中
- 数据库单条记录中
- 配置和参数对象中

## 8. 反向预测

需求：需求里出现“按字段保存信息”

想到：dict + get/update/json
