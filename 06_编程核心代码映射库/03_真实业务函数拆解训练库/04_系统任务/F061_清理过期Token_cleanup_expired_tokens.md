---
aliases:
  - "F061 清理过期Token"
  - "cleanup_expired_tokens"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/系统任务"
keywords:
  - "Token"
  - "缓存清理"
  - "过期"
---

# 案例编号：F061

# 函数名称：cleanup_expired_tokens()

---

## 1. 业务需求

系统定时清理已经过期的登录 Token 记录。

---

## 2. 示例代码

```python
def cleanup_expired_tokens():
    tokens = db.list_tokens({"expired_before": now()})
    removed = 0
    for token in tokens:
        cache.delete(f"login:{token['user_id']}")
        db.delete_token(token["id"])
        removed += 1

    logging.info(f"清理过期 token removed={removed}")
    return {
        "success": True,
        "removed": removed
    }
```

## 3. 中文代码流程图

输入：定时任务触发

↓

查询：查询已过期 Token

↓

判断：查询条件筛选过期记录

↓

处理：删除登录缓存和 Token 记录

↓

数据变化：过期 Token 被清理

↓

输出：清理数量

## 4. 代码扫描分析

输入是什么？任务触发信号。

数据来自哪里？Token 表和登录缓存。

核心判断在哪里？查询条件 `expired_before`。

修改了什么数据？缓存和 Token 表。

返回什么结果？清理数量。

## 5. 对应母模式

- 缓存模式
- 删除模式
- 定时任务模式

## 6. 对应组合模式

- P060 缓存失效-重新加载
- P021 删除前查询-确认存在-删除
- P030 定时任务-批量扫描-处理

## 7. 中文动作画面

像保安定期回收过期通行证，同时把门禁系统里的旧权限清掉。

## 8. 反向设计

如果需求是：“我要清理过期 Token”

需要：

- 数据：Token ID、用户 ID、过期时间
- 判断：哪些 Token 已过期
- 组合模式：定时扫描、缓存失效、删除记录
- 核心代码：`db.list`, `for`, `cache.delete`, `db.delete`, `logging`

