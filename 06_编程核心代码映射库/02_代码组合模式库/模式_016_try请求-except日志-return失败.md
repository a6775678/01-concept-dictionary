---
aliases:
  - "try请求-except日志-return失败"
tags:
  - "概念字典/代码组合模式"
  - "代码组合模式/第一批"
keywords:
  - "业务代码模式"
  - "try请求-except日志-return失败"
---

# try请求-except日志-return失败

## 1. 代码组合

```python
try:
    result = call_payment(order)
except Exception as error:
    logging.error(error)
    return {"success": False}
return result
```

## 2. 中文流程画面

像打电话给支付平台，电话断了就记在值班本上，并告诉用户暂时失败。

## 3. 程序行为

保护可能失败的外部调用，失败时记录日志并返回兜底结果。

## 4. 数据变化

输入数据：订单、请求参数或外部调用所需数据。

中间变化：代码尝试执行外部动作，异常被捕获并写入日志。

输出结果：成功结果，或统一失败结果。

## 5. 业务用途

用于支付、短信、物流、第三方接口、数据库连接。

## 6. 常见出现位置

- service
- interface
- task

## 7. 反向预测

看到需求：外部系统可能失败，但本系统不能直接崩。

会想到：try + except + logging + return

## 8. 关联原子代码

- try
- except
- logging
- return
- dict
