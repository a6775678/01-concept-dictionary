---
aliases:
  - "F079 健康检查接口"
  - "health_check"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/接口服务"
keywords:
  - "健康检查"
  - "数据库"
  - "缓存"
---

# 案例编号：F079

# 函数名称：health_check()

---

## 1. 业务需求

系统提供健康检查接口，检测数据库和缓存是否可用。

---

## 2. 示例代码

```python
def health_check():
    result = {
        "database": "ok",
        "cache": "ok"
    }

    try:
        db.ping()
    except Exception:
        result["database"] = "error"

    try:
        cache.set("health_check", "ok", ttl=10)
        cache.get("health_check")
    except Exception:
        result["cache"] = "error"

    status = "ok" if result["database"] == "ok" and result["cache"] == "ok" else "error"
    return {"status": status, "detail": result}
```

## 3. 中文代码流程图

输入：健康检查请求

↓

查询：测试数据库连接和缓存读写

↓

判断：数据库是否异常、缓存是否异常

↓

处理：把检查结果写入 result

↓

数据变化：缓存短暂写入 health_check，返回健康状态

↓

输出：系统状态和详细检查结果

## 4. 代码扫描分析

输入是什么？无业务参数。

数据来自哪里？监控系统或负载均衡器请求。

核心判断在哪里？两个 try/except 和最终 status 判断。

修改了什么数据？临时缓存 key。

返回什么结果？系统健康状态。

## 5. 对应母模式

- 异常恢复模式
- 缓存模式
- 数据库存储模式

## 6. 对应组合模式

- P016 try请求-except日志-return失败
- P077 资源打开-使用-关闭
- P067 缓存更新-数据库同步

## 7. 中文动作画面

像值班员巡检系统，敲一下数据库门，再试一下缓存抽屉，哪个没反应就标红。

## 8. 反向设计

如果需求是：“我要实现健康检查接口”

需要：

- 数据：数据库连接、缓存连接
- 判断：连接是否异常
- 组合模式：异常捕获、资源检查、统一状态返回
- 核心代码：`try/except`, `db.ping`, `cache.set`, `if`, `return`

