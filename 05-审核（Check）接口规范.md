## 审核接口

主要举出审核相关的数据接口，包含按库获取审核列表以及审核图标入库。

### 获取审核列表

按库获取待审核图标列表，如果不传参数则获取全部图标列表。

    GET /check/icons

**Parameters**

名称        |类型    |描述
:-----------|:-------|:--
`repoId`   |`number`|大库id，如不传则获取全部待审核图标

**Response**

```json
{
    "ret": true,
    "data": {
        "id": 1,
        "name": "3w",
        "alias": "www",
        "admin": 1,
        "icons": [
            {
                "id": 12,
                "name": "最",
                "font_class": "qwe2",
                "tags": "fasfd",
                "code": 0,
                "file_name": "hehe.svg",
                "create_time": "2015-07-15T19:15:45.000Z",
                "apply_time": null,
                "status": 10,
                "uploader": 3,
                "repository_id": 1,
                "user": {
                    "id": 3,
                    "name": "missy.liu",
                    "actor": 2
                }
            }
        ]
    }
}
```

### 审核图标入库

本接口也是集合性接口，提供的操作有：标记审核失败的图标，将审核成功的图标传入大库并生成 `name` `tags` `font_class` 和 `code`。审核入库成功后回返回全部大库已通过审核的图标。

    POST /check/icons

**Parameters**

名称        |类型    |描述
:-----------|:-------|:--
`repoId`    |`number`|审核入库的大库id
`icons`     |`array` |审核图标数组，需要包含大库 id 和是否审核通过

**Input Example**

```json
{
    "repoId": 1,
    "icons": [
        {
            "id": 7,
            "style": "-o",
            "name": "酒杯",
            "tags": "酒杯,酒杯,呵呵",
            "passed": true
        },
        {
            "id": 8,
            "style": "-o",
            "name": "嘿嘿",
            "tags": "酒杯,酒杯,呵呵",
            "passed": false
        }
    ]
}
```

**Response**

```json
{
    "ret": true,
    "data": [
        {
            "id": 1,
            "name": "3w",
            "alias": "www",
            "admin": 1,
            "icons": [
                {
                    "id": 1,
                    "name": "h呵呵",
                    "font_class": "www-hehe1",
                    "tags": "嗯嗯",
                    "code": 61440,
                    "file_name": "hehe.svg",
                    "create_time": "2015-07-15T21:12:30.000Z",
                    "apply_time": null,
                    "status": 20,
                    "uploader": 1,
                    "repository_id": 1
                },
                {
                    "id": 2,
                    "name": "shit",
                    "font_class": "www-hehe10",
                    "tags": "shit",
                    "code": 61441,
                    "file_name": "hehe.svg",
                    "create_time": "2015-07-15T21:12:30.000Z",
                    "apply_time": null,
                    "status": 20,
                    "uploader": 1,
                    "repository_id": 1
                },
                {
                    "id": 3,
                    "name": "duang",
                    "font_class": "www-hehe15",
                    "tags": "duang",
                    "code": 61442,
                    "file_name": "hehe.svg",
                    "create_time": "2015-07-15T21:12:30.000Z",
                    "apply_time": null,
                    "status": 20,
                    "uploader": 1,
                    "repository_id": 1
                },
                {
                    "id": 4,
                    "name": "fff",
                    "font_class": "www-hehe20",
                    "tags": "fff",
                    "code": 61443,
                    "file_name": "hehe.svg",
                    "create_time": "2015-07-15T21:12:30.000Z",
                    "apply_time": null,
                    "status": 20,
                    "uploader": 1,
                    "repository_id": 1
                },
                {
                    "id": 5,
                    "name": "也是醉了",
                    "font_class": "www-hehe90",
                    "tags": "只能呵呵",
                    "code": 61444,
                    "file_name": "hehe.svg",
                    "create_time": "2015-07-15T21:12:30.000Z",
                    "apply_time": null,
                    "status": 20,
                    "uploader": 1,
                    "repository_id": 1
                },
                {
                    "id": 6,
                    "name": "最佳第六人",
                    "font_class": "www-zuiliao",
                    "tags": "f",
                    "code": 61445,
                    "file_name": "hehe.svg",
                    "create_time": "2015-07-15T21:12:30.000Z",
                    "apply_time": null,
                    "status": 20,
                    "uploader": 1,
                    "repository_id": 1
                },
                {
                    "id": 7,
                    "name": "酒杯",
                    "font_class": "www-heihei-o",
                    "tags": "酒杯,酒杯,呵呵",
                    "code": 61446,
                    "file_name": "hehe.svg",
                    "create_time": "2015-07-15T21:12:30.000Z",
                    "apply_time": null,
                    "status": 20,
                    "uploader": 3,
                    "repository_id": 1
                }
            ],
            "user": {
                "id": 1,
                "name": "minghao.yu",
                "actor": 2
            }
        },
        {
            "id": 2,
            "name": "无线",
            "alias": "mob",
            "admin": 1,
            "icons": [],
            "user": {
                "id": 1,
                "name": "minghao.yu",
                "actor": 2
            }
        },
        {
            "id": 3,
            "name": "系统应用",
            "alias": "ops",
            "admin": 1,
            "icons": [],
            "user": {
                "id": 1,
                "name": "minghao.yu",
                "actor": 2
            }
        },
        {
            "id": 4,
            "name": "QUA",
            "alias": "qua",
            "admin": 1,
            "icons": [],
            "user": {
                "id": 1,
                "name": "minghao.yu",
                "actor": 2
            }
        }
    ]
}
```