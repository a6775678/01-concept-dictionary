---
aliases:
  - "F063 生成发票文件"
  - "generate_invoice_files"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/系统任务"
keywords:
  - "发票"
  - "文件生成"
  - "批量任务"
---

# 案例编号：F063

# 函数名称：generate_invoice_files()

---

## 1. 业务需求

系统批量为待开票订单生成发票文件，并保存文件路径。

---

## 2. 示例代码

```python
def generate_invoice_files():
    invoices = db.list_invoices({"status": "pending"})
    generated = 0
    for invoice in invoices:
        order = db.find_order(invoice["order_id"])
        if not order:
            continue

        content = render_invoice(order, invoice)
        file_path = write_file(f"invoice_{invoice['id']}.pdf", content)
        invoice["file_path"] = file_path
        invoice["status"] = "generated"
        db.update_invoice(invoice)
        generated += 1

    return {"success": True, "generated": generated}
```

## 3. 中文代码流程图

输入：任务触发

↓

查询：查询待生成发票和订单

↓

判断：订单是否存在

↓

处理：渲染发票内容，写入文件，更新发票状态

↓

数据变化：生成发票文件，发票状态变为 generated

↓

输出：生成数量

## 4. 代码扫描分析

输入是什么？任务触发信号。

数据来自哪里？发票表和订单表。

核心判断在哪里？订单是否存在。

修改了什么数据？发票文件、发票记录状态和路径。

返回什么结果？生成数量。

## 5. 对应母模式

- 生命周期管理模式
- 数据转换模式
- 数据库存储模式

## 6. 对应组合模式

- P098 导出数据-查询-生成文件
- P008 状态读取-状态判断-状态改变
- P030 定时任务-批量扫描-处理

## 7. 中文动作画面

像财务拿着待开发票清单，逐张生成发票 PDF，再把文件路径登记回发票档案。

## 8. 反向设计

如果需求是：“我要批量生成发票文件”

需要：

- 数据：发票记录、订单记录、文件路径
- 判断：订单是否存在
- 组合模式：查询数据、生成文件、状态更新
- 核心代码：`db.list`, `for`, `render`, `write_file`, `db.update`

