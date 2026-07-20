---
aliases:
  - "F040 分组用户标签"
  - "group_users_by_tag"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/数据处理"
keywords:
  - "分组"
  - "用户标签"
  - "聚合"
---

# 案例编号：F040

# 函数名称：group_users_by_tag()

---

## 1. 业务需求

按用户标签把用户分组，供营销活动选择人群。

---

## 2. 示例代码

```python
def group_users_by_tag(users):
    groups = {}
    for user in users:
        tags = user.get("tags", [])
        if not tags:
            groups.setdefault("未分组", []).append(user["id"])
            continue

        for tag in tags:
            if tag not in groups:
                groups[tag] = []
            groups[tag].append(user["id"])

    return groups
```

## 3. 中文代码流程图

输入：用户列表

↓

查询：读取每个用户的 tags 字段

↓

判断：用户是否有标签、标签分组是否存在

↓

处理：按标签把用户 ID 放进对应分组

↓

数据变化：用户列表变成标签到用户 ID 的映射

↓

输出：标签分组字典

## 4. 代码扫描分析

输入是什么？用户列表。

数据来自哪里？用户查询结果或营销任务。

核心判断在哪里？是否有 tags、tag 是否已在 groups 中。

修改了什么数据？临时 groups 字典。

返回什么结果？按标签分组的用户 ID。

## 5. 对应母模式

- 数据统计模式
- 数据转换模式

## 6. 对应组合模式

- P024 分组-聚合-输出统计
- P035 嵌套数据展开-生成平铺列表
- P040 空值过滤-默认填充

## 7. 中文动作画面

像把用户卡片按标签放进不同抽屉，没有标签的统一放进“未分组”抽屉。

## 8. 反向设计

如果需求是：“我要按标签分组用户”

需要：

- 数据：用户 ID、用户标签列表
- 判断：是否有标签、分组是否已存在
- 组合模式：分组聚合、嵌套展开、空值兜底
- 核心代码：`dict`, `for`, `get`, `if`, `append`

