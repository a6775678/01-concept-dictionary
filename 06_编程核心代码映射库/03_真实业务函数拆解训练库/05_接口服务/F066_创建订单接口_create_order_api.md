---
aliases:
  - "F066 创建订单接口"
  - "create_order_api"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/接口服务"
keywords:
  - "API"
  - "创建订单"
  - "参数验证"
---

# 案例编号：F066

# 函数名称：create_order_api()

---

## 1. 业务需求

接口接收前端下单请求，校验参数后调用订单服务创建订单。

---

## 2. 示例代码

```python
def create_order_api(request):
    user_id = request.user["id"]
    data = request.json()
    items = data.get("items", [])
    address_id = data.get("address_id")

    if not items:
        return fail("商品不能为空")
    if not address_id:
        return fail("收货地址不能为空")

    result = order_service.create_order(
        user_id=user_id,
        items=items,
        address_id=address_id,
        coupon_id=data.get("coupon_id")
    )
    if not result["success"]:
        return fail(result["message"])
    return success({"order_id": result["order_id"]})
```

## 3. 中文代码流程图

输入：HTTP 请求、当前用户、下单参数

↓

查询：读取 request.user 和 request.json

↓

判断：商品列表和地址是否为空、订单服务是否成功

↓

处理：调用订单服务创建订单

↓

数据变化：接口层不直接改数据库，业务变化交给 service

↓

输出：统一成功或失败响应

## 4. 代码扫描分析

输入是什么？request。

数据来自哪里？前端下单接口。

核心判断在哪里？items、address_id、result 成功状态。

修改了什么数据？接口函数本身不直接修改数据。

返回什么结果？统一 API 响应。

## 5. 对应母模式

- 输入-处理-输出模式
- 验证模式
- 外部接口模式

## 6. 对应组合模式

- P088 控制器-调用服务-返回响应
- P007 验证-通过-执行
- P091 统一响应-成功失败包装

## 7. 中文动作画面

像前台窗口收下下单表，先检查商品和地址是否填好，再交给订单柜台办理，最后递回标准回执。

## 8. 反向设计

如果需求是：“我要写创建订单接口”

需要：

- 数据：当前用户、商品列表、地址、优惠券
- 判断：必填参数、服务执行结果
- 组合模式：参数校验、控制器调用服务、统一响应
- 核心代码：`request.json`, `get`, `if`, `service.call`, `success/fail`

