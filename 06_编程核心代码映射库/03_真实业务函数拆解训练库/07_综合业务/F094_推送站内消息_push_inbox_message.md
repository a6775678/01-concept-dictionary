---
aliases:
  - "F094 推送站内消息"
  - "push_inbox_message"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/综合业务"
keywords:
  - "站内信"
  - "消息通知"
  - "批量创建"
---

# 案例编号：F094

# 函数名称：push_inbox_message()

---

## 1. 业务需求

系统向一批目标用户发送站内消息，并异步触发推送提醒。

---

## 2. 示例代码

```python
def push_inbox_message(title, content, user_segment):
    users = db.list_users_by_segment(user_segment)
    if not users:
        return success({"sent": 0})

    message_id = db.insert_message({"title": title, "content": content})
    sent = 0
    for user in users:
        if user["status"] != "active":
            continue
        db.insert_user_message({
            "message_id": message_id,
            "user_id": user["id"],
            "read": False
        })
        queue.publish("push_notification", {"user_id": user["id"], "message_id": message_id})
        sent += 1

    return success({"message_id": message_id, "sent": sent})
```

## 3. 中文代码流程图

输入：标题、内容、用户分组

↓

查询：按分组查询用户

↓

判断：是否有用户、用户是否 active

↓

处理：创建消息，逐个生成用户消息，并发送推送队列

↓

数据变化：新增消息、用户消息、队列任务

↓

输出：消息 ID 和发送人数

## 4. 代码扫描分析

输入是什么？title、content、user_segment。

数据来自哪里？消息发布后台和用户表。

核心判断在哪里？用户列表是否为空，用户状态是否 active。

修改了什么数据？消息表、用户消息表、消息队列。

返回什么结果？message_id 和 sent。

## 5. 对应母模式

- 创建模式
- 数据过滤模式
- 队列异步模式
- 外部接口模式

## 6. 对应组合模式

- P042 批量创建-逐条保存
- P003 遍历-筛选-收集
- P029 队列入队-异步消费
- P012 查询为空-返回空结果

## 7. 中文动作画面

像办公室发通知：先找出目标部门的人，离职或停用的人跳过，给每个人信箱放一封信，再叫广播系统提醒。

## 8. 反向设计

如果需求是：“我要给一批用户发站内信”

需要：

- 数据：消息内容、目标用户、用户状态
- 判断：是否有收件人、用户是否有效
- 组合模式：查询列表、批量创建、条件跳过、队列推送
- 核心代码：`list`, `if`, `for`, `continue`, `insert`, `queue.publish`

