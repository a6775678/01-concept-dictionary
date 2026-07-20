---
aliases:
  - "F049 构建搜索索引"
  - "build_search_index"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/数据处理"
keywords:
  - "搜索索引"
  - "数据转换"
  - "批量处理"
---

# 案例编号：F049

# 函数名称：build_search_index()

---

## 1. 业务需求

把商品数据转换成搜索引擎需要的索引文档。

---

## 2. 示例代码

```python
def build_search_index(products):
    documents = []
    for product in products:
        if product["status"] != "on_sale":
            continue

        document = {
            "id": product["id"],
            "title": product["name"],
            "keywords": " ".join(product.get("tags", [])),
            "price": product["price"],
            "updated_at": product["updated_at"]
        }
        documents.append(document)

    search_client.bulk_save(documents)
    return len(documents)
```

## 3. 中文代码流程图

输入：商品列表

↓

查询：读取商品字段

↓

判断：商品是否上架

↓

处理：转换成搜索文档，批量写入搜索服务

↓

数据变化：商品数据变成搜索索引文档

↓

输出：写入索引数量

## 4. 代码扫描分析

输入是什么？商品列表。

数据来自哪里？数据库商品查询结果。

核心判断在哪里？商品是否 on_sale。

修改了什么数据？搜索索引，不改商品表。

返回什么结果？写入文档数量。

## 5. 对应母模式

- 数据转换模式
- 外部接口模式
- 数据过滤模式

## 6. 对应组合模式

- P031 字段映射-生成新字典
- P003 遍历-筛选-收集
- P010 请求-响应处理

## 7. 中文动作画面

像把商品档案改写成搜索目录卡，只把上架商品放进搜索目录。

## 8. 反向设计

如果需求是：“我要构建搜索索引”

需要：

- 数据：商品字段、标签、价格、更新时间
- 判断：是否上架
- 组合模式：字段映射、筛选收集、外部写入
- 核心代码：`for`, `if`, `dict`, `join`, `append`, `bulk_save`

