---
aliases:
  - "F080 接口访问日志"
  - "log_api_access"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/接口服务"
keywords:
  - "访问日志"
  - "接口监控"
  - "耗时"
---

# 案例编号：F080

# 函数名称：log_api_access()

---

## 1. 业务需求

记录每次接口访问的路径、用户、耗时和响应状态。

---

## 2. 示例代码

```python
def log_api_access(request, response, start_time):
    cost_ms = int((now() - start_time) * 1000)
    user_id = None
    if getattr(request, "user", None):
        user_id = request.user["id"]

    log = {
        "path": request.path,
        "method": request.method,
        "user_id": user_id,
        "status_code": response.status_code,
        "cost_ms": cost_ms
    }
    db.insert_api_log(log)
    if cost_ms > 1000:
        logging.info(f"慢接口 path={request.path} cost={cost_ms}")
    return response
```

## 3. 中文代码流程图

输入：请求对象、响应对象、开始时间

↓

查询：读取请求路径、方法、用户、响应状态

↓

判断：是否有用户、接口是否慢

↓

处理：组装访问日志并写入数据库

↓

数据变化：新增接口访问日志

↓

输出：原响应对象

## 4. 代码扫描分析

输入是什么？request、response、start_time。

数据来自哪里？接口中间件。

核心判断在哪里？是否有 request.user 和 cost 是否超过阈值。

修改了什么数据？接口日志表。

返回什么结果？response。

## 5. 对应母模式

- 日志监控模式
- 数据库存储模式
- 输入-处理-输出模式

## 6. 对应组合模式

- P061 日志上下文-关键节点记录
- P019 数据库新增-返回ID
- P038 数值累计-输出总和

## 7. 中文动作画面

像每个办事窗口结束后都填一张访问记录，写清谁来过、办了多久、结果是什么。

## 8. 反向设计

如果需求是：“我要记录接口访问日志”

需要：

- 数据：请求路径、用户 ID、响应码、耗时
- 判断：是否登录、是否慢接口
- 组合模式：日志记录、数据库新增、耗时计算
- 核心代码：`request`, `response`, `if`, `dict`, `db.insert`, `logging`

