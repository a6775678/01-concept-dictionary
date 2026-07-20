---
aliases:
  - "F055 清理临时文件"
  - "clean_temp_files"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/系统任务"
keywords:
  - "临时文件"
  - "清理"
  - "定时任务"
---

# 案例编号：F055

# 函数名称：clean_temp_files()

---

## 1. 业务需求

系统定时删除超过保留时间的临时文件，并记录清理数量。

---

## 2. 示例代码

```python
def clean_temp_files(retention_days=7):
    files = file_storage.list_temp_files()
    removed = 0
    for file in files:
        if file["created_at"] >= days_ago(retention_days):
            continue

        try:
            file_storage.delete(file["path"])
            db.delete_temp_file(file["id"])
            removed += 1
        except Exception as error:
            logging.error(f"临时文件清理失败 path={file['path']} error={error}")

    logging.info(f"临时文件清理完成 removed={removed}")
    return {"success": True, "removed": removed}
```

## 3. 中文代码流程图

输入：保留天数

↓

查询：查询临时文件列表

↓

判断：文件是否超过保留时间

↓

处理：删除文件和数据库记录，失败时记录日志

↓

数据变化：过期临时文件被移除

↓

输出：清理数量

## 4. 代码扫描分析

输入是什么？retention_days。

数据来自哪里？文件存储和临时文件表。

核心判断在哪里？文件创建时间是否早于保留期限。

修改了什么数据？文件存储和临时文件记录。

返回什么结果？清理数量。

## 5. 对应母模式

- 删除模式
- 定时任务模式
- 异常恢复模式

## 6. 对应组合模式

- P030 定时任务-批量扫描-处理
- P021 删除前查询-确认存在-删除
- P016 try请求-except日志-return失败

## 7. 中文动作画面

像仓库管理员定期巡查临时货架，超过保留期的物品就清走，清不掉的写进值班记录。

## 8. 反向设计

如果需求是：“我要定时清理临时文件”

需要：

- 数据：文件路径、创建时间、保留天数
- 判断：是否过期
- 组合模式：定时扫描、删除、异常日志
- 核心代码：`for`, `if`, `continue`, `try/except`, `delete`, `logging`

