## 项目接口

### 新增图标至新项目

    POST /user/projects

**Parameters**

名称        |类型    |描述
:-----------|:-------|:--
`projectName`|`string` |项目名称
`icons`     |`array` |图标 id 组成的数组

**Input Example**

```json
{
    "projectName": "奇怪的项目",
    "icons": [1,2,3]
}
```

**Response**

```json
{
    "ret": true,
    "data": "成功添加项目图标"
}
```

### 获取全部项目

本接口只能获取项目基本信息（只有名称），其中字段名称叫 `Organization`。

    GET /user/projects

**Response**

```json
{
    "ret": true,
    "data": {
        "id": 2,
        "name": "shaonan.zhang",
        "actor": 1,
        "Organization": [
            {
                "id": 1,
                "name": "奇怪的项目",
                "owner": 1,
                "userProject": {
                    "user_id": 2,
                    "project_id": 1
                }
            },
            {
                "id": 4,
                "name": "呵呵呵呵呵",
                "owner": 2,
                "userProject": {
                    "user_id": 2,
                    "project_id": 4
                }
            }
        ]
    }
}
```

### 获取单个项目信息

获取单个项目的全部信息，包含其 `owner`（详细数据在 `user` 中） `Member` `projectVersions`（只有 `0.0.0`）版本。

    GET /user/projects/:projectId

**Response**

```json
{
    "ret": true,
    "data": {
        "id": 1,
        "name": "奇怪的项目",
        "owner": 1,
        "projectVersions": [
            {
                "id": 1,
                "version": "0.0.0",
                "project_id": 1,
                "icons": [
                    {
                        "id": 1,
                        "name": "h呵呵",
                        "font_class": "www-hehe1",
                        "tags": "嗯嗯",
                        "code": 61440,
                        "file_name": "hehe.svg",
                        "create_time": "2015-07-16T13:06:23.000Z",
                        "apply_time": null,
                        "status": 20,
                        "uploader": 1,
                        "repository_id": 1,
                        "iconProject": {
                            "project_version_id": 1,
                            "icon_id": 1
                        }
                    },
                    {
                        "id": 2,
                        "name": "shit",
                        "font_class": "www-hehe10",
                        "tags": "shit",
                        "code": 61441,
                        "file_name": "hehe.svg",
                        "create_time": "2015-07-16T13:06:23.000Z",
                        "apply_time": null,
                        "status": 20,
                        "uploader": 1,
                        "repository_id": 1,
                        "iconProject": {
                            "project_version_id": 1,
                            "icon_id": 2
                        }
                    },
                    {
                        "id": 3,
                        "name": "duang",
                        "font_class": "www-hehe15",
                        "tags": "duang",
                        "code": 61442,
                        "file_name": "hehe.svg",
                        "create_time": "2015-07-16T13:06:23.000Z",
                        "apply_time": null,
                        "status": 20,
                        "uploader": 1,
                        "repository_id": 1,
                        "iconProject": {
                            "project_version_id": 1,
                            "icon_id": 3
                        }
                    }
                ]
            }
        ],
        "Member": [
            {
                "id": 1,
                "name": "minghao.yu",
                "actor": 2,
                "userProject": {
                    "user_id": 1,
                    "project_id": 1
                }
            },
            {
                "id": 2,
                "name": "shaonan.zhang",
                "actor": 1,
                "userProject": {
                    "user_id": 2,
                    "project_id": 1
                }
            },
            {
                "id": 3,
                "name": "missy.liu",
                "actor": 2,
                "userProject": {
                    "user_id": 3,
                    "project_id": 1
                }
            }
        ],
        "user": {
            "id": 1,
            "name": "minghao.yu",
            "actor": 2
        }
    }
}
```

### 为项目添加图标

    POST /user/projects/:projectId/icons

**Parameters**

名称        |类型    |描述
:-----------|:-------|:--
`icons`     |`array` |图标 id 组成的数组

**Input Example**

```json
{
    "icons": [4]
}
```

**Response**

```json
{
  "ret": true,
  "data": "成功添加项目图标"
}
```

### 删除项目图标

    DELETE /user/projects/:projectId/icons

**Parameters**

名称        |类型    |描述
:-----------|:-------|:--
`icons`     |`array` |图标 id 组成的数组

**Input Example**

```json
{
    "icons": [4]
}
```

**Response**

```json
{
  "ret": true,
  "data": "成功删除项目图标"
}
```