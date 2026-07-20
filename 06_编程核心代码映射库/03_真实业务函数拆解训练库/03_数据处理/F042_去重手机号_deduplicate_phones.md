---
aliases:
  - "F042 去重手机号"
  - "deduplicate_phones"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/数据处理"
keywords:
  - "去重"
  - "手机号"
  - "清洗"
---

# 案例编号：F042

# 函数名称：deduplicate_phones()

---

## 1. 业务需求

导入手机号名单时，清洗格式并去掉重复号码。

---

## 2. 示例代码

```python
def deduplicate_phones(raw_phones):
    seen = set()
    result = []
    for phone in raw_phones:
        clean_phone = phone.strip().replace(" ", "")
        if not clean_phone:
            continue
        if clean_phone in seen:
            continue

        seen.add(clean_phone)
        result.append(clean_phone)

    return result
```

## 3. 中文代码流程图

输入：原始手机号列表

↓

查询：检查手机号是否已在 seen 集合中

↓

判断：手机号是否为空、是否重复

↓

处理：清洗手机号，加入去重集合和结果列表

↓

数据变化：原始列表变成干净且不重复的列表

↓

输出：去重后的手机号列表

## 4. 代码扫描分析

输入是什么？raw_phones。

数据来自哪里？导入文件或批量输入框。

核心判断在哪里？空值和重复判断。

修改了什么数据？临时 seen 集合和 result 列表。

返回什么结果？去重手机号列表。

## 5. 对应母模式

- 数据过滤模式
- 数据转换模式

## 6. 对应组合模式

- P025 去重-转换-保存
- P037 数据标准化-统一格式
- P003 遍历-筛选-收集

## 7. 中文动作画面

像整理电话名单，先擦掉号码里的空格，再把重复号码丢掉，只留一份干净名单。

## 8. 反向设计

如果需求是：“我要手机号去重”

需要：

- 数据：手机号列表
- 判断：是否为空、是否已经出现
- 组合模式：标准化、去重、筛选收集
- 核心代码：`set`, `for`, `strip`, `in`, `continue`, `append`

