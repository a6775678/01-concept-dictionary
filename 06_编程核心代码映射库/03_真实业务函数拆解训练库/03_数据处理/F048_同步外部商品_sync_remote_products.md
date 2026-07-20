---
aliases:
  - "F048 同步外部商品"
  - "sync_remote_products"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/数据处理"
keywords:
  - "数据同步"
  - "外部商品"
  - "对比更新"
---

# 案例编号：F048

# 函数名称：sync_remote_products()

---

## 1. 业务需求

从第三方平台拉取商品数据，只保存新增或变更的商品。

---

## 2. 示例代码

```python
def sync_remote_products():
    remote_products = product_api.fetch_products()
    local_products = db.list_products()
    local_map = {}
    for product in local_products:
        local_map[product["external_id"]] = product

    saved_count = 0
    for remote in remote_products:
        local = local_map.get(remote["id"])
        if local and local["updated_at"] == remote["updated_at"]:
            continue

        product = map_remote_product(remote)
        db.save_product(product)
        saved_count += 1

    logging.info(f"同步外部商品 saved_count={saved_count}")
    return saved_count
```

## 3. 中文代码流程图

输入：无显式输入，由任务触发

↓

查询：调用第三方商品接口，查询本地商品

↓

判断：本地是否存在、更新时间是否一致

↓

处理：转换外部商品字段，保存新增或变化商品

↓

数据变化：本地商品库被补充或更新

↓

输出：保存数量

## 4. 代码扫描分析

输入是什么？任务触发信号。

数据来自哪里？第三方商品接口和本地数据库。

核心判断在哪里？本地记录更新时间是否和远程一致。

修改了什么数据？本地商品表。

返回什么结果？同步保存数量。

## 5. 对应母模式

- 外部接口模式
- 数据转换模式
- 数据库存储模式

## 6. 对应组合模式

- P099 数据同步-拉取-对比-更新
- P034 两组数据合并-生成映射
- P061 日志上下文-关键节点记录

## 7. 中文动作画面

像每天从外部供应商拿一份最新商品册，和本地商品册逐项对照，有变化的才重新入档。

## 8. 反向设计

如果需求是：“我要同步外部商品”

需要：

- 数据：远程商品、本地商品、更新时间
- 判断：是否存在、是否有变化
- 组合模式：API 拉取、映射对比、保存更新、日志记录
- 核心代码：`api.fetch`, `db.list`, `dict map`, `for`, `if`, `db.save`

