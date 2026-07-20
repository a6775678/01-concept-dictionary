---
aliases:
  - "F082 审核商品内容"
  - "review_product_content"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/后台管理"
keywords:
  - "商品审核"
  - "敏感词"
  - "内容管理"
---

# 案例编号：F082

# 函数名称：review_product_content()

---

## 1. 业务需求

后台审核商品标题和描述，发现违规内容则驳回商品。

---

## 2. 示例代码

```python
def review_product_content(admin_id, product_id):
    product = db.get_product(product_id)
    if not product:
        return fail("商品不存在")

    sensitive_words = db.list_sensitive_words()
    errors = []
    text = product["title"] + " " + product["description"]
    for word in sensitive_words:
        if word in text:
            errors.append(word)

    if errors:
        db.update_product(product_id, {"status": "rejected", "reject_words": errors})
        db.insert_operation_log(admin_id, "reject_product", product_id)
        return fail("商品包含违规内容")

    db.update_product(product_id, {"status": "approved", "approved_at": now()})
    db.insert_operation_log(admin_id, "approve_product", product_id)
    return success({"product_id": product_id, "status": "approved"})
```

## 3. 中文代码流程图

输入：管理员 ID、商品 ID

↓

查询：读取商品和敏感词列表

↓

判断：标题和描述是否包含敏感词

↓

处理：违规则驳回，合规则通过

↓

数据变化：商品审核状态改变，记录操作日志

↓

输出：审核结果

## 4. 代码扫描分析

输入是什么？admin_id 和 product_id。

数据来自哪里？商品表、敏感词表、后台审核动作。

核心判断在哪里？`if word in text` 和 `if errors`。

修改了什么数据？商品状态和操作日志。

返回什么结果？成功通过或失败提示。

## 5. 对应母模式

- 数据过滤模式
- 验证模式
- 状态迁移模式
- 日志监控模式

## 6. 对应组合模式

- P003 遍历-筛选-收集
- P015 输入校验-失败抛错
- P008 状态读取-状态判断-状态改变
- P061 日志上下文-关键节点记录

## 7. 中文动作画面

像质检员拿着违禁词清单检查商品说明书，发现问题就贴“退回”标签，没问题就盖“通过”章。

## 8. 反向设计

如果需求是：“我要审核商品内容是否违规”

需要：

- 数据：商品标题、商品描述、敏感词列表
- 判断：文本里是否包含违规词
- 组合模式：遍历筛选、状态改变、操作日志
- 核心代码：`for`, `in`, `append`, `if`, `update`, `return`

