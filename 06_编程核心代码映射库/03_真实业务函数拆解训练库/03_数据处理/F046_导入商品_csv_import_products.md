---
aliases:
  - "F046 导入商品"
  - "csv_import_products"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/数据处理"
keywords:
  - "商品导入"
  - "文件读取"
  - "批量入库"
---

# 案例编号：F046

# 函数名称：csv_import_products()

---

## 1. 业务需求

后台上传商品 CSV 文件，系统解析后批量导入商品。

---

## 2. 示例代码

```python
def csv_import_products(file_path):
    rows = read_csv(file_path)
    products = []
    errors = []
    for index, row in enumerate(rows):
        if not row.get("name") or not row.get("price"):
            errors.append({"row": index + 1, "message": "名称和价格不能为空"})
            continue

        products.append({
            "name": row["name"].strip(),
            "price": float(row["price"]),
            "stock": int(row.get("stock", 0)),
            "status": "draft"
        })

    if errors:
        return {"success": False, "errors": errors}

    db.bulk_insert_products(products)
    return {"success": True, "count": len(products)}
```

## 3. 中文代码流程图

输入：CSV 文件路径

↓

查询：读取文件行

↓

判断：商品名称和价格是否为空、是否有错误

↓

处理：字段清洗、类型转换、批量入库

↓

数据变化：文件行变成商品记录，数据库新增商品

↓

输出：导入数量或错误列表

## 4. 代码扫描分析

输入是什么？file_path。

数据来自哪里？后台上传的 CSV。

核心判断在哪里？必填字段检查和 errors 是否为空。

修改了什么数据？商品表新增多条记录。

返回什么结果？导入成功数量或错误列表。

## 5. 对应母模式

- 数据库存储模式
- 数据转换模式
- 验证模式

## 6. 对应组合模式

- P097 导入文件-逐行解析-批量入库
- P092 批量校验-收集错误
- P037 数据标准化-统一格式

## 7. 中文动作画面

像管理员交来一叠商品表，工作人员逐行检查，格式没问题才整批放进商品档案柜。

## 8. 反向设计

如果需求是：“我要导入商品 CSV”

需要：

- 数据：文件路径、商品名称、价格、库存
- 判断：必填字段、错误列表是否为空
- 组合模式：文件导入、批量校验、批量入库
- 核心代码：`read_csv`, `for`, `if`, `append`, `bulk_insert`, `len`

