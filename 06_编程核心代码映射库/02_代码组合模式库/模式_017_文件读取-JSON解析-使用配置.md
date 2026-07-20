---
aliases:
  - "文件读取-JSON解析-使用配置"
tags:
  - "概念字典/代码组合模式"
  - "代码组合模式/第一批"
keywords:
  - "业务代码模式"
  - "文件读取-JSON解析-使用配置"
---

# 文件读取-JSON解析-使用配置

## 1. 代码组合

```python
with open("config.json", "r", encoding="utf-8") as file:
    config = json.loads(file.read())
return config
```

## 2. 中文流程画面

像打开配置说明书，把纸上的规则整理成程序能直接使用的资料夹。

## 3. 程序行为

读取本地 JSON 文件，并解析成程序中的结构化数据。

## 4. 数据变化

输入数据：配置文件路径。

中间变化：文件文本被读出，并从 JSON 字符串变成字典。

输出结果：配置字典。

## 5. 业务用途

用于读取系统配置、导入规则、任务配置、模型参数。

## 6. 常见出现位置

- task
- service
- system

## 7. 反向预测

看到需求：程序启动或任务执行前要从文件加载配置。

会想到：文件读取 + JSON转换 + return

## 8. 关联原子代码

- 文件读取
- JSON转换
- dict
- return
