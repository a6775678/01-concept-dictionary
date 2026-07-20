---
aliases:
  - "F064 监控接口错误"
  - "monitor_api_errors"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/系统任务"
keywords:
  - "接口监控"
  - "错误统计"
  - "告警"
---

# 案例编号：F064

# 函数名称：monitor_api_errors()

---

## 1. 业务需求

系统统计最近接口错误日志，错误数量超过阈值时发送告警。

---

## 2. 示例代码

```python
def monitor_api_errors(minutes=5, threshold=20):
    logs = db.list_api_logs({
        "level": "error",
        "after": minutes_ago(minutes)
    })
    count_by_api = {}
    for log in logs:
        api_name = log["api"]
        count_by_api[api_name] = count_by_api.get(api_name, 0) + 1

    for api_name, count in count_by_api.items():
        if count >= threshold:
            alert_service.send(f"接口错误过多 {api_name}: {count}")

    return {"success": True, "stats": count_by_api}
```

## 3. 中文代码流程图

输入：时间窗口、告警阈值

↓

查询：查询最近错误日志

↓

判断：每个接口错误数量是否超过阈值

↓

处理：按接口统计错误数，超过阈值发送告警

↓

数据变化：不改日志，可能产生告警消息

↓

输出：接口错误统计

## 4. 代码扫描分析

输入是什么？minutes 和 threshold。

数据来自哪里？接口日志表。

核心判断在哪里？`if count >= threshold`。

修改了什么数据？发送告警，不修改日志。

返回什么结果？错误统计字典。

## 5. 对应母模式

- 日志监控模式
- 数据统计模式
- 外部接口模式

## 6. 对应组合模式

- P024 分组-聚合-输出统计
- P061 日志上下文-关键节点记录
- P100 主流程编排-多个步骤串联

## 7. 中文动作画面

像值班员翻最近五分钟的故障记录，按接口名分堆计数，某堆太高就拉响警报。

## 8. 反向设计

如果需求是：“我要监控接口错误并告警”

需要：

- 数据：错误日志、接口名、阈值
- 判断：错误数是否超过阈值
- 组合模式：日志统计、分组聚合、告警发送
- 核心代码：`db.list`, `for`, `get`, `if`, `alert_service.send`

