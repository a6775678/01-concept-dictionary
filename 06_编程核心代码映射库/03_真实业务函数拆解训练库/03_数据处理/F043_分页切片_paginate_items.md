---
aliases:
  - "F043 分页切片"
  - "paginate_items"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/数据处理"
keywords:
  - "分页"
  - "切片"
  - "列表"
---

# 案例编号：F043

# 函数名称：paginate_items()

---

## 1. 业务需求

把内存中的列表按页码和每页数量切成分页结果。

---

## 2. 示例代码

```python
def paginate_items(items, page, page_size):
    page = int(page or 1)
    page_size = int(page_size or 20)
    if page < 1:
        page = 1

    total = len(items)
    start = (page - 1) * page_size
    end = start + page_size
    page_items = items[start:end]

    return {
        "items": page_items,
        "total": total,
        "page": page,
        "page_size": page_size
    }
```

## 3. 中文代码流程图

输入：列表、页码、每页数量

↓

查询：不查外部数据，只读取列表长度

↓

判断：页码是否小于 1

↓

处理：计算起止位置，切出当前页数据

↓

数据变化：完整列表变成当前页列表

↓

输出：分页结构

## 4. 代码扫描分析

输入是什么？items、page、page_size。

数据来自哪里？内存列表、接口参数。

核心判断在哪里？页码修正。

修改了什么数据？只生成 page_items。

返回什么结果？分页数据。

## 5. 对应母模式

- 查询模式
- 数据转换模式

## 6. 对应组合模式

- P022 分页参数-查询列表-返回总数
- P033 数据拆分-分批处理
- P011 参数读取-默认值-执行

## 7. 中文动作画面

像一叠资料太厚，按页码和每页数量裁出当前这一页递给用户。

## 8. 反向设计

如果需求是：“我要给列表分页”

需要：

- 数据：完整列表、页码、每页数量
- 判断：页码是否合法
- 组合模式：分页参数、列表切片、默认值
- 核心代码：`int`, `len`, `if`, `[]`, `return`

