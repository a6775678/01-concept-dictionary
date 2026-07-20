---
aliases:
  - "F060 重建搜索索引"
  - "rebuild_search_index"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/系统任务"
keywords:
  - "搜索索引"
  - "批量处理"
  - "分批"
---

# 案例编号：F060

# 函数名称：rebuild_search_index()

---

## 1. 业务需求

系统批量读取商品数据，重新生成搜索索引。

---

## 2. 示例代码

```python
def rebuild_search_index():
    page = 1
    total_saved = 0
    while True:
        products = db.list_products({"status": "on_sale"}, page, 200)
        if not products:
            break

        documents = []
        for product in products:
            documents.append(build_product_document(product))

        search_client.bulk_save(documents)
        total_saved += len(documents)
        page += 1

    logging.info(f"重建搜索索引 total={total_saved}")
    return {"success": True, "total": total_saved}
```

## 3. 中文代码流程图

输入：任务触发

↓

查询：分页查询上架商品

↓

判断：当前页是否还有商品

↓

处理：转换商品文档，批量写入搜索服务

↓

数据变化：搜索索引被重建

↓

输出：写入索引数量

## 4. 代码扫描分析

输入是什么？任务触发信号。

数据来自哪里？商品数据库。

核心判断在哪里？`if not products: break`。

修改了什么数据？搜索索引。

返回什么结果？索引写入总数。

## 5. 对应母模式

- 定时任务模式
- 数据转换模式
- 外部接口模式

## 6. 对应组合模式

- P063 API分页拉取-合并结果
- P049 构建搜索索引
- P033 数据拆分-分批处理

## 7. 中文动作画面

像把商品目录一页页取出来，重新做成搜索目录卡，再批量放进搜索柜。

## 8. 反向设计

如果需求是：“我要重建搜索索引”

需要：

- 数据：商品列表、分页参数、搜索文档
- 判断：分页是否结束
- 组合模式：分页拉取、数据转换、批量写入
- 核心代码：`while`, `db.list`, `break`, `for`, `bulk_save`, `len`

