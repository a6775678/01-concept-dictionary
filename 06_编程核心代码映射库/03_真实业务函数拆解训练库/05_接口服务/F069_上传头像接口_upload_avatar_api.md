---
aliases:
  - "F069 上传头像接口"
  - "upload_avatar_api"
tags:
  - "概念字典/真实业务函数"
  - "业务函数/接口服务"
keywords:
  - "文件上传"
  - "头像"
  - "类型校验"
---

# 案例编号：F069

# 函数名称：upload_avatar_api()

---

## 1. 业务需求

用户上传头像，接口校验文件类型后保存文件并更新用户头像。

---

## 2. 示例代码

```python
def upload_avatar_api(request):
    user_id = request.user["id"]
    file = request.files.get("avatar")
    if not file:
        return fail("请选择头像文件")

    allowed_types = ["image/png", "image/jpeg"]
    if file.type not in allowed_types:
        return fail("头像格式不支持")

    file_path = file_storage.save(file)
    user = db.find_user(user_id)
    user["avatar"] = file_path
    db.update_user(user)
    cache.delete(f"user:{user_id}")
    return success({"avatar": file_path})
```

## 3. 中文代码流程图

输入：HTTP 请求、头像文件

↓

查询：读取 request.files，查询用户

↓

判断：文件是否存在、类型是否允许

↓

处理：保存文件，更新用户头像，清理用户缓存

↓

数据变化：新增头像文件，用户 avatar 字段变化

↓

输出：头像路径

## 4. 代码扫描分析

输入是什么？request 和上传文件。

数据来自哪里？头像上传接口。

核心判断在哪里？文件存在和类型检查。

修改了什么数据？文件存储、用户头像字段、用户缓存。

返回什么结果？头像路径或失败提示。

## 5. 对应母模式

- 生命周期管理模式
- 验证模式
- 修改模式

## 6. 对应组合模式

- P096 上传文件-校验类型-保存
- P065 文件上传-保存路径-入库
- P060 缓存失效-重新加载

## 7. 中文动作画面

像用户交头像照片，前台先检查是不是允许的照片格式，再存进相册并把用户档案里的头像地址换掉。

## 8. 反向设计

如果需求是：“我要实现头像上传接口”

需要：

- 数据：用户 ID、上传文件、文件类型
- 判断：文件是否存在、类型是否允许
- 组合模式：文件上传、类型校验、查询修改、缓存失效
- 核心代码：`request.files`, `if`, `in`, `save`, `db.update`, `cache.delete`

