---
aliases:
  - "F054 处理导入任务"
  - "process_import_task"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/系统任务"
keywords:
  - "导入任务"
  - "任务状态"
  - "文件处理"
---

# 案例编号：F054

# 函数名称：process_import_task()

---

## 1. 业务需求

后台处理用户上传的数据导入任务，并记录任务成功或失败状态。

---

## 2. 示例代码

```python
def process_import_task(task_id):
    task = db.find_import_task(task_id)
    if not task or task["status"] != "pending":
        return {"success": False, "message": "任务不可处理"}

    task["status"] = "running"
    db.update_import_task(task)
    try:
        rows = read_csv(task["file_path"])
        result = import_rows(rows)
        task["status"] = "success"
        task["success_count"] = result["success_count"]
        task["error_count"] = result["error_count"]
    except Exception as error:
        task["status"] = "failed"
        task["error_message"] = str(error)
        logging.error(f"导入任务失败 task_id={task_id} error={error}")

    db.update_import_task(task)
    return {"success": True, "status": task["status"]}
```

## 3. 中文代码流程图

输入：导入任务 ID

↓

查询：查询导入任务和读取文件

↓

判断：任务是否存在、是否 pending

↓

处理：状态改 running，执行导入，成功或失败后更新任务状态

↓

数据变化：导入任务状态和统计数字变化

↓

输出：任务最终状态

## 4. 代码扫描分析

输入是什么？task_id。

数据来自哪里？后台队列或任务调度。

核心判断在哪里？任务状态是否 pending。

修改了什么数据？导入任务状态、成功数量、错误数量、错误消息。

返回什么结果？任务处理状态。

## 5. 对应母模式

- 生命周期管理模式
- 异常恢复模式
- 数据库存储模式

## 6. 对应组合模式

- P079 任务状态-失败标记
- P097 导入文件-逐行解析-批量入库
- P070 异常恢复-默认结果

## 7. 中文动作画面

像导入工单先挂“处理中”牌，处理成功就写成功数量，失败就写失败原因。

## 8. 反向设计

如果需求是：“我要后台处理导入任务”

需要：

- 数据：任务 ID、文件路径、导入结果
- 判断：任务是否可处理
- 组合模式：任务状态、文件导入、异常恢复
- 核心代码：`db.find`, `status`, `try/except`, `read_csv`, `db.update`

