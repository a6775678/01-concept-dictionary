---
aliases:
  - "F070 统一错误处理"
  - "handle_api_error"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/接口服务"
keywords:
  - "错误处理"
  - "统一响应"
  - "日志"
---

# 案例编号：F070

# 函数名称：handle_api_error()

---

## 1. 业务需求

接口执行出错时，统一记录日志并返回标准错误响应。

---

## 2. 示例代码

```python
def handle_api_error(error, request):
    error_code = "SYSTEM_ERROR"
    message = "系统繁忙，请稍后重试"

    if isinstance(error, ValueError):
        error_code = "BAD_REQUEST"
        message = str(error)
    elif isinstance(error, PermissionError):
        error_code = "FORBIDDEN"
        message = "无访问权限"

    logging.error(
        f"接口错误 path={request.path} code={error_code} error={error}"
    )
    return {
        "success": False,
        "code": error_code,
        "message": message
    }
```

## 3. 中文代码流程图

输入：异常对象、请求对象

↓

查询：读取请求路径和异常类型

↓

判断：异常属于参数错误、权限错误还是系统错误

↓

处理：转换错误码和提示文案，记录日志

↓

数据变化：不改业务数据，只生成错误响应和日志

↓

输出：统一错误响应

## 4. 代码扫描分析

输入是什么？error 和 request。

数据来自哪里？接口异常捕获层。

核心判断在哪里？异常类型判断。

修改了什么数据？写入错误日志。

返回什么结果？标准错误字典。

## 5. 对应母模式

- 异常恢复模式
- 日志监控模式
- 输入-处理-输出模式

## 6. 对应组合模式

- P016 try请求-except日志-return失败
- P062 API错误码映射-业务提示
- P091 统一响应-成功失败包装

## 7. 中文动作画面

像客服把不同类型的问题先分类，再写进值班记录本，最后用统一格式回复用户。

## 8. 反向设计

如果需求是：“我要统一处理接口错误”

需要：

- 数据：异常对象、请求路径、错误类型
- 判断：异常属于哪一类
- 组合模式：异常捕获、错误码映射、统一响应、日志记录
- 核心代码：`if/elif`, `isinstance`, `logging.error`, `dict return`

