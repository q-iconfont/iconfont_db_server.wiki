## 图标接口

主要举出获取全部 icon 列表以及图标的增删改查方法。

### 获取全部已入库图标列表

本接口只能获取已入库的图标，如果需要获取待审核和其他状态的图标需要走审核接口或者获取用户已上传图标接口。

    GET /icons

**Response**

```json
{
    "ret": true,
    "data": {
        "id": 1,
        "name": "minghao.yu",
        "actor": 2,
        "icons": [
            {
                "id": 19,
                "name": "什么鬼",
                "font_class": "-o",
                "tags": "什么鬼",
                "code": null,
                "file_name": "hehe.svg",
                "create_time": "2015-07-13T11:16:41.000Z",
                "apply_time": "2015-07-13T11:16:41.000Z",
                "status": 10,
                "uploader": 1,
                "repository_id": 2
            }
        ]
    }
}
```
### 新增图标

此接口会将图标信息写入 icon 库，将 icon 的 status 置为 10。其中 icons 参数里需要传递图标名称、标签、图标后缀和图标文件名。本次由于图标的名字、后缀都并不确定（可被大库管理员更改），因此并不生成 `font_class` 字段，该字段仅存储图标的后缀。该接口提交后返回对应大库待审核数据。

    POST /icons    

**Parameters**

名称        |类型    |描述
:-----------|:-------|:--
`repoId`    |`number`|大库id
`icons`     |`array` |图标数组
    
**Input Example**

```json
{
    "repoId": 3,
    "icons": [
        {
            "name": "呵呵",
            "tags": "酒杯,酒杯,呵呵",
            "style": "-o",
            "file_name": "hehe.svg"
        }
    ]
}
```

**Response**

```json
{
    "ret": true,
    "data": {
        "id": 3,
        "name": "系统应用",
        "alias": "ops",
        "admin": 1,
        "icons": [
            {
                "id": 13,
                "name": "呵呵",
                "font_class": "-o",
                "tags": "酒杯,酒杯,呵呵",
                "code": null,
                "file_name": "hehe.svg",
                "create_time": "2015-07-15T11:17:19.000Z",
                "apply_time": "2015-07-15T11:17:19.000Z",
                "status": 10,
                "uploader": 1,
                "repository_id": 3,
                "user": {
                    "id": 1,
                    "name": "minghao.yu",
                    "actor": 2
                }
            }
        ]
    }
}
```

### 获取单个图标信息

图标弹窗使用的接口，尽管感觉没什么必要，因为会将所有数据返回给前端。

    GET /icons/:iconId

**Response**

```json
{
    "ret": true,
    "data": {
        "id": 13,
        "name": "呵呵",
        "font_class": "-o",
        "tags": "酒杯,酒杯,呵呵",
        "code": null,
        "file_name": "hehe.svg",
        "create_time": "2015-07-15T11:17:19.000Z",
        "apply_time": "2015-07-15T11:17:19.000Z",
        "status": 10,
        "uploader": 1,
        "repository_id": 3,
        "user": {
            "id": 1,
            "name": "minghao.yu",
            "actor": 2
        }
    }
}
```

### 修改单个图标信息

这一操作依据不同权限进行处理，登录用户只能修改 `tags`，管理员可以修改 `name`。

    PATCH /icons/:iconId

**Parameters**

名称        |类型    |描述
:-----------|:-------|:--
`tags`     |`string`|图标标签
`name`     |`string` |图标名称

**Response**

```json
{
    "ret": true,
    "data": null
}
```

### 删除审核失败的图标

只能删除当前用户上传的，审核失败的图标。

    DELETE /icons/:iconId

**Response**

```json
{
    "ret": true,
    "data": null
}
```