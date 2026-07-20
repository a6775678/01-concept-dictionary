---
aliases:
  - "F053 消费短信队列"
  - "consume_sms_queue"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/系统任务"
keywords:
  - "队列消费"
  - "短信"
  - "失败重试"
---

# 案例编号：F053

# 函数名称：consume_sms_queue()

---

## 1. 业务需求

后台消费短信队列，发送失败的短信重新入队等待重试。

---

## 2. 示例代码

```python
def consume_sms_queue():
    task = queue.pop("sms")
    if not task:
        return {"success": True, "message": "暂无任务"}

    try:
        sms_api.send(task["phone"], task["content"])
        task["status"] = "success"
        db.update_sms_task(task)
    except Exception as error:
        task["retry"] = task.get("retry", 0) + 1
        task["status"] = "failed"
        db.update_sms_task(task)
        if task["retry"] < 3:
            queue.push("sms", task)
        logging.error(f"短信发送失败 phone={task['phone']} error={error}")

    return {"success": True}
```

## 3. 中文代码流程图

输入：短信队列任务

↓

查询：从队列取任务

↓

判断：任务是否存在、失败次数是否小于 3

↓

处理：调用短信接口，成功更新状态，失败记录并可能重入队

↓

数据变化：短信任务状态变化，失败任务可能重新进入队列

↓

输出：消费结果

## 4. 代码扫描分析

输入是什么？队列中的短信任务。

数据来自哪里？消息队列。

核心判断在哪里？任务是否存在和 retry 次数。

修改了什么数据？短信任务状态、retry 次数、队列内容。

返回什么结果？消费成功标记。

## 5. 对应母模式

- 队列异步模式
- 异常恢复模式
- 外部接口模式

## 6. 对应组合模式

- P029 队列入队-异步消费
- P072 队列任务-失败重入队
- P010 请求-响应处理
- P016 try请求-except日志-return失败

## 7. 中文动作画面

像后台工作人员从短信工单箱里取一张工单，发送成功就盖完成章，失败就写上重试次数再放回箱子。

## 8. 反向设计

如果需求是：“我要消费短信队列”

需要：

- 数据：手机号、短信内容、重试次数
- 判断：是否有任务、是否还能重试
- 组合模式：队列消费、失败重入队、接口调用、异常日志
- 核心代码：`queue.pop`, `try/except`, `task["retry"]`, `queue.push`, `logging`

