---
aliases:
  - "F033 订单详情"
  - "get_order_detail"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/电商系统"
keywords:
  - "订单详情"
  - "明细"
  - "关联组装"
---

# 案例编号：F033

# 函数名称：get_order_detail()

---

## 1. 业务需求

用户查看订单详情，系统返回订单、商品明细和物流信息。

---

## 2. 示例代码

```python
def get_order_detail(user_id, order_id):
    order = db.find_order(order_id)
    if not order or order["user_id"] != user_id:
        return None

    items = db.find_order_items(order_id)
    logistics = None
    if order.get("tracking_no"):
        logistics = logistics_api.query(order["tracking_no"])

    return {
        "id": order["id"],
        "amount": order["amount"],
        "status": order["status"],
        "items": items,
        "logistics": logistics
    }
```

## 3. 中文代码流程图

输入：用户 ID、订单 ID

↓

查询：查询订单、订单明细、必要时查询物流

↓

判断：订单是否存在、是否属于当前用户、是否有物流单号

↓

处理：组装订单详情结构

↓

数据变化：不修改数据库，只组装详情

↓

输出：订单详情或空结果

## 4. 代码扫描分析

输入是什么？用户 ID 和订单 ID。

数据来自哪里？订单详情页。

核心判断在哪里？订单归属和 tracking_no 是否存在。

修改了什么数据？不修改持久数据。

返回什么结果？详情字典或 None。

## 5. 对应母模式

- 查询模式
- 外部接口模式
- 数据转换模式

## 6. 对应组合模式

- P046 详情查询-关联数据组装
- P010 请求-响应处理
- P031 字段映射-生成新字典

## 7. 中文动作画面

像查订单档案时，先拿主档案和商品明细，如果有快递单号，再去物流窗口查配送情况。

## 8. 反向设计

如果需求是：“我要实现订单详情”

需要：

- 数据：用户 ID、订单 ID、订单明细、物流单号
- 判断：订单归属、是否有物流信息
- 组合模式：详情组装、API 请求、字段映射
- 核心代码：`db.find`, `if`, `get`, `logistics_api`, `dict return`

