---
aliases:
  - "F050 生成用户画像"
  - "build_user_profile"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/数据处理"
keywords:
  - "用户画像"
  - "标签统计"
  - "行为数据"
---

# 案例编号：F050

# 函数名称：build_user_profile()

---

## 1. 业务需求

根据用户浏览和购买行为生成用户画像标签。

---

## 2. 示例代码

```python
def build_user_profile(user_id):
    events = db.list_user_events(user_id)
    tag_score = {}
    for event in events:
        tags = event.get("tags", [])
        weight = 3 if event["type"] == "buy" else 1
        for tag in tags:
            tag_score[tag] = tag_score.get(tag, 0) + weight

    top_tags = sorted(
        tag_score.items(),
        key=lambda item: item[1],
        reverse=True
    )[:5]
    profile = {"user_id": user_id, "tags": [tag for tag, score in top_tags]}
    db.save_user_profile(profile)
    return profile
```

## 3. 中文代码流程图

输入：用户 ID

↓

查询：查询用户行为事件

↓

判断：行为类型是否为购买，决定权重

↓

处理：按标签累计分数，排序取前 5，保存画像

↓

数据变化：行为明细变成用户画像标签

↓

输出：用户画像

## 4. 代码扫描分析

输入是什么？用户 ID。

数据来自哪里？用户行为记录。

核心判断在哪里？行为类型是否为 buy。

修改了什么数据？用户画像表。

返回什么结果？画像字典。

## 5. 对应母模式

- 数据统计模式
- 数据转换模式
- 数据库存储模式

## 6. 对应组合模式

- P024 分组-聚合-输出统计
- P023 排序-取前N个
- P038 数值累计-输出总和
- P020 数据库更新-检查影响行

## 7. 中文动作画面

像观察用户逛店和购买记录，买过的标签加更多分，最后挑出最能代表他的几个兴趣标签。

## 8. 反向设计

如果需求是：“我要生成用户画像”

需要：

- 数据：用户行为、行为类型、标签、权重
- 判断：购买行为和普通浏览的权重不同
- 组合模式：分组聚合、排序取前 N、累计求和、保存结果
- 核心代码：`for`, `get`, `if`, `+=`, `sorted`, `db.save`

