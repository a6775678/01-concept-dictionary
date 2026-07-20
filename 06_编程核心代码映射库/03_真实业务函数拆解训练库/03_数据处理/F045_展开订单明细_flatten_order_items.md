---
aliases:
  - "F045 展开订单明细"
  - "flatten_order_items"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/数据处理"
keywords:
  - "嵌套展开"
  - "订单明细"
  - "平铺列表"
---

# 案例编号：F045

# 函数名称：flatten_order_items()

---

## 1. 业务需求

把订单列表中的商品明细展开成一张商品销售明细表。

---

## 2. 示例代码

```python
def flatten_order_items(orders):
    rows = []
    for order in orders:
        for item in order.get("items", []):
            rows.append({
                "order_id": order["id"],
                "user_id": order["user_id"],
                "product_id": item["product_id"],
                "count": item["count"],
                "amount": item["price"] * item["count"]
            })
    return rows
```

## 3. 中文代码流程图

输入：带 items 的订单列表

↓

查询：读取订单字段和订单内商品字段

↓

判断：items 不存在时用空列表

↓

处理：双层遍历，把每个商品明细变成一行

↓

数据变化：嵌套订单数据变成平铺明细表

↓

输出：销售明细列表

## 4. 代码扫描分析

输入是什么？orders。

数据来自哪里？订单详情查询或导出任务。

核心判断在哪里？`order.get("items", [])` 的空值兜底。

修改了什么数据？临时 rows 列表。

返回什么结果？平铺商品明细。

## 5. 对应母模式

- 数据转换模式
- 数据统计模式

## 6. 对应组合模式

- P035 嵌套数据展开-生成平铺列表
- P031 字段映射-生成新字典
- P038 数值累计-输出总和

## 7. 中文动作画面

像把每个订单盒子打开，把里面的商品小票一张张抽出来，重新排成一张总明细表。

## 8. 反向设计

如果需求是：“我要把订单商品明细展开”

需要：

- 数据：订单 ID、用户 ID、商品列表、数量、价格
- 判断：订单是否有 items
- 组合模式：嵌套展开、字段映射、金额计算
- 核心代码：`for`, `for`, `get`, `dict`, `append`

