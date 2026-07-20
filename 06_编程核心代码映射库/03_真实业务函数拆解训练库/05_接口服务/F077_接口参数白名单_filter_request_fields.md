---
aliases:
  - "F077 接口参数白名单"
  - "filter_request_fields"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/接口服务"
keywords:
  - "参数过滤"
  - "白名单"
  - "安全"
---

# 案例编号：F077

# 函数名称：filter_request_fields()

---

## 1. 业务需求

更新资料接口只允许修改白名单字段，忽略其他字段。

---

## 2. 示例代码

```python
def filter_request_fields(data):
    allowed_fields = {"nickname", "avatar", "gender"}
    filtered = {}
    ignored = []

    for key, value in data.items():
        if key in allowed_fields:
            filtered[key] = value
        else:
            ignored.append(key)

    return {
        "fields": filtered,
        "ignored": ignored
    }
```

## 3. 中文代码流程图

输入：请求参数字典

↓

查询：读取每个参数 key 和 value

↓

判断：key 是否在允许字段集合中

↓

处理：允许字段放入 filtered，其他字段放入 ignored

↓

数据变化：原始请求参数被拆成可用字段和忽略字段

↓

输出：过滤后的字段和忽略列表

## 4. 代码扫描分析

输入是什么？data 字典。

数据来自哪里？接口请求体。

核心判断在哪里？`key in allowed_fields`。

修改了什么数据？临时 filtered 和 ignored。

返回什么结果？可更新字段和忽略字段。

## 5. 对应母模式

- 权限控制模式
- 数据过滤模式
- 验证模式

## 6. 对应组合模式

- P052 白名单判断-允许执行
- P003 遍历-筛选-收集
- P031 字段映射-生成新字典

## 7. 中文动作画面

像前台只收允许修改的几栏资料，用户多塞进来的无关纸条单独放到忽略篮。

## 8. 反向设计

如果需求是：“我要限制接口只能改指定字段”

需要：

- 数据：请求字段、允许字段集合
- 判断：字段名是否在白名单
- 组合模式：白名单判断、遍历筛选、字段映射
- 核心代码：`set`, `for`, `items`, `if`, `in`, `dict`

