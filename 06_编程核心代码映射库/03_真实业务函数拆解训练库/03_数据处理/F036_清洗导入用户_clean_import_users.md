---
aliases:
  - "F036 清洗导入用户"
  - "clean_import_users"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/数据处理"
keywords:
  - "数据清洗"
  - "用户导入"
  - "批量校验"
---

# 案例编号：F036

# 函数名称：clean_import_users()

---

## 1. 业务需求

导入用户表格前，先清洗手机号和邮箱，并收集错误行。

---

## 2. 示例代码

```python
def clean_import_users(rows):
    cleaned = []
    errors = []
    for index, row in enumerate(rows):
        email = row.get("email", "").strip().lower()
        phone = row.get("phone", "").replace(" ", "")

        if not email or "@" not in email:
            errors.append({"row": index + 1, "message": "邮箱格式错误"})
            continue
        if not phone:
            errors.append({"row": index + 1, "message": "手机号不能为空"})
            continue

        cleaned.append({
            "email": email,
            "phone": phone,
            "name": row.get("name", "").strip()
        })
    return {"data": cleaned, "errors": errors}
```

## 3. 中文代码流程图

输入：表格行数据

↓

查询：不查询外部数据

↓

判断：邮箱格式、手机号是否为空

↓

处理：清洗邮箱、手机号、姓名，错误行单独收集

↓

数据变化：原始行变成干净数据和错误列表

↓

输出：cleaned 数据和 errors

## 4. 代码扫描分析

输入是什么？导入文件解析后的 rows。

数据来自哪里？Excel、CSV 或上传文件。

核心判断在哪里？邮箱格式和手机号必填。

修改了什么数据？不改数据库，只生成清洗结果。

返回什么结果？干净数据和错误列表。

## 5. 对应母模式

- 数据转换模式
- 验证模式
- 数据过滤模式

## 6. 对应组合模式

- P037 数据标准化-统一格式
- P092 批量校验-收集错误
- P003 遍历-筛选-收集

## 7. 中文动作画面

像检查一叠登记表，把格式正确的抄进正式名单，把有问题的贴到错误清单上。

## 8. 反向设计

如果需求是：“我要清洗导入用户数据”

需要：

- 数据：表格行、邮箱、手机号、姓名
- 判断：必填字段、格式是否合法
- 组合模式：标准化、批量校验、筛选收集
- 核心代码：`for`, `get`, `strip`, `if`, `continue`, `append`

