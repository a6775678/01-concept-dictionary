---
aliases:
  - "F059 重试失败任务"
  - "retry_failed_jobs"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/系统任务"
keywords:
  - "失败重试"
  - "任务队列"
  - "批量处理"
---

# 案例编号：F059

# 函数名称：retry_failed_jobs()

---

## 1. 业务需求

系统定时扫描失败任务，把未超过重试次数的任务重新放回队列。

---

## 2. 示例代码

```python
def retry_failed_jobs():
    jobs = db.list_jobs({"status": "failed"})
    pushed = 0
    for job in jobs:
        if job["retry"] >= 3:
            continue

        job["status"] = "pending"
        job["retry"] = job["retry"] + 1
        db.update_job(job)
        queue.push(job["type"], {
            "job_id": job["id"],
            "payload": job["payload"]
        })
        pushed += 1

    logging.info(f"失败任务重试 pushed={pushed}")
    return {"success": True, "pushed": pushed}
```

## 3. 中文代码流程图

输入：定时任务触发

↓

查询：查询 failed 任务

↓

判断：重试次数是否小于 3

↓

处理：状态改 pending，retry 加一，重新入队

↓

数据变化：失败任务变为待处理，队列新增任务消息

↓

输出：重新入队数量

## 4. 代码扫描分析

输入是什么？任务触发信号。

数据来自哪里？任务表和队列系统。

核心判断在哪里？`job["retry"] >= 3`。

修改了什么数据？任务状态、retry 次数、队列消息。

返回什么结果？重新入队数量。

## 5. 对应母模式

- 异常恢复模式
- 队列异步模式
- 定时任务模式

## 6. 对应组合模式

- P071 重试机制-递增等待
- P072 队列任务-失败重入队
- P030 定时任务-批量扫描-处理

## 7. 中文动作画面

像主管定期检查失败工单，没超过重试次数的重新放回工单箱，超过的先留档不再派发。

## 8. 反向设计

如果需求是：“我要重试失败任务”

需要：

- 数据：任务状态、retry 次数、任务类型、payload
- 判断：是否还能重试
- 组合模式：失败重试、队列重入队、定时扫描
- 核心代码：`db.list`, `for`, `if`, `retry += 1`, `queue.push`

