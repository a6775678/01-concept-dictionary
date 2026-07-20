---
aliases:
  - "except"
  - "捕获错误"
tags:
  - "概念字典/编程核心代码"
  - "代码原子/程序稳定"
keywords:
  - "异常处理"
  - "错误兜底"
  - "失败处理"
---

# except

## 1. 一句话解释

except 是代码出错时负责接住错误的地方。

## 2. 代码形状

```python
try:
    price = int(price_text)
except ValueError:
    price = 0
```

## 3. 中文动作画面

像人快摔倒时有人扶住，不让整个流程直接停掉。

## 4. 程序行为

程序捕获 try 中发生的异常，并执行补救代码。

## 5. 业务用途

常用于参数格式错误、网络失败、数据库异常、文件不存在。

## 6. 常见组合

`try`, `logging`, `return`, `raise`

## 7. 出现位置

- 错误兜底
- 失败返回
- 日志记录
- 异常转换处

## 8. 反向预测

需求：需求里出现“失败后要接住并处理”

想到：try + except + logging
