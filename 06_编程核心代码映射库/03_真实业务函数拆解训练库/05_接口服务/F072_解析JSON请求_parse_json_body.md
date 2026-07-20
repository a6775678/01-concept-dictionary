---
aliases:
  - "F072 解析JSON请求"
  - "parse_json_body"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/接口服务"
keywords:
  - "JSON"
  - "请求解析"
  - "参数校验"
---

# 案例编号：F072

# 函数名称：parse_json_body()

---

## 1. 业务需求

接口接收 JSON 请求体，解析失败时返回明确错误。

---

## 2. 示例代码

```python
def parse_json_body(request):
    body = request.body
    if not body:
        return {"success": False, "message": "请求体不能为空"}

    try:
        data = json.loads(body)
    except ValueError:
        return {"success": False, "message": "JSON 格式错误"}

    if not isinstance(data, dict):
        return {"success": False, "message": "请求体必须是对象"}

    return {"success": True, "data": data}
```

## 3. 中文代码流程图

输入：HTTP 请求体

↓

查询：读取 request.body

↓

判断：请求体是否为空、JSON 是否有效、解析结果是否为对象

↓

处理：把 JSON 字符串解析成字典

↓

数据变化：字符串请求体变成 dict

↓

输出：解析结果或错误提示

## 4. 代码扫描分析

输入是什么？request.body。

数据来自哪里？前端请求体。

核心判断在哪里？JSON 解析异常和 dict 类型判断。

修改了什么数据？不改持久数据，只生成 data。

返回什么结果？解析成功或失败响应。

## 5. 对应母模式

- 数据转换模式
- 验证模式
- 异常恢复模式

## 6. 对应组合模式

- P017 文件读取-JSON解析-使用配置
- P015 输入校验-失败抛错
- P016 try请求-except日志-return失败
- P091 统一响应-成功失败包装

## 7. 中文动作画面

像收到一张标准格式表单，先看是不是空白，再检查格式能不能读，读出来必须是一张资料卡。

## 8. 反向设计

如果需求是：“我要解析 JSON 请求体”

需要：

- 数据：请求体字符串
- 判断：是否为空、格式是否正确、类型是否符合
- 组合模式：JSON 转换、输入校验、异常处理、统一响应
- 核心代码：`request.body`, `if`, `json.loads`, `try/except`, `isinstance`

