---
aliases:
  - "F086 批量下架违规商品"
  - "batch_unpublish_products"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/后台管理"
keywords:
  - "批量处理"
  - "商品下架"
  - "违规处理"
---

# 案例编号：F086

# 函数名称：batch_unpublish_products()

---

## 1. 业务需求

后台批量下架违规商品，并统计哪些处理成功、哪些失败。

---

## 2. 示例代码

```python
def batch_unpublish_products(admin_id, product_ids, reason):
    if not product_ids:
        return fail("请选择商品")

    success_ids = []
    failed_items = []
    for product_id in product_ids:
        product = db.get_product(product_id)
        if not product:
            failed_items.append({"id": product_id, "reason": "商品不存在"})
            continue
        if product["status"] != "published":
            failed_items.append({"id": product_id, "reason": "不是上架状态"})
            continue

        db.update_product(product_id, {"status": "unpublished", "offline_reason": reason})
        db.insert_operation_log(admin_id, "unpublish_product", product_id)
        success_ids.append(product_id)

    return success({"success_ids": success_ids, "failed_items": failed_items})
```

## 3. 中文代码流程图

输入：管理员 ID、商品 ID 列表、下架原因

↓

查询：逐个读取商品

↓

判断：商品是否存在、是否处于上架状态

↓

处理：符合条件的商品改为下架，不符合的记录失败原因

↓

数据变化：部分商品状态变为 unpublished，新增操作日志

↓

输出：成功列表和失败列表

## 4. 代码扫描分析

输入是什么？admin_id、product_ids、reason。

数据来自哪里？后台批量选择的商品和商品表。

核心判断在哪里？商品不存在和状态不是 published 时跳过。

修改了什么数据？商品状态和操作日志。

返回什么结果？success_ids 和 failed_items。

## 5. 对应母模式

- 数据过滤模式
- 修改模式
- 状态迁移模式
- 日志监控模式

## 6. 对应组合模式

- P044 批量修改-收集成功失败
- P008 状态读取-状态判断-状态改变
- P048 修改字段-记录操作日志
- P003 遍历-筛选-收集

## 7. 中文动作画面

像仓库主管拿着一批货号逐个检查：能下架的贴下架标签，不能处理的写在异常清单里。

## 8. 反向设计

如果需求是：“我要批量处理一批违规商品”

需要：

- 数据：商品 ID 列表、处理原因、管理员
- 判断：商品是否存在、当前状态是否允许处理
- 组合模式：遍历、状态判断、批量修改、失败收集
- 核心代码：`for`, `if`, `continue`, `update`, `append`, `return`

