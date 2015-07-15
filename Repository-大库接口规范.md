## 大库接口

主要举出大库相关的数据接口，包含获取大库集合、获取单个大库以及更新单个大库的接口。在本次版本中，大库无法新建和删除，当管理员审核通过图标时会将字体加入大库，会使用到更新单个大库。

### 获取大库集合

在获取大库集合时同时返回大库的管理员，在 `owner` 参数里。

    GET /repositories 

**Response**

```json
{
    "ret": true,
    "data": [
        {
            "id": 1,
            "name": "3w",
            "alias": "www",
            "owner": 1,
            "icons": [
                {
                    "id": 1,
                    "name": "h呵呵",
                    "font_class": "www-hehe1",
                    "tags": "嗯嗯",
                    "code": 61440,
                    "file_name": null,
                    "create_time": "2015-07-03T13:13:05.000Z",
                    "apply_time": "2015-07-03T13:13:05.000Z",
                    "status": 20,
                    "uploader": 1,
                    "repository_id": 1
                }
            ],
            "user": {
                "id": 1,
                "name": "minghao.yu",
                "actor": 2
            }
        }
    ]
}
```

### 获取单个大库

请使用大库的 `id` 来获取唯一大库信息。

    GET /repository/:id
    
**Response**

```json
{
    "ret": true,
    "data": {
        "id": 1,
        "name": "3w",
        "alias": "www",
        "owner": 1,
        "icons": [
            {
                "id": 1,
                "name": "h呵呵",
                "font_class": "www-hehe1",
                "tags": "嗯嗯",
                "code": 61440,
                "file_name": null,
                "create_time": "2015-07-03T13:13:05.000Z",
                "apply_time": null,
                "status": 20,
                "uploader": 1,
                "repository_id": 1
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

### 更新单个大库

更新大库的操作发生在管理员审核图标入库阶段，届时会将管理员输入的图标的 `tags` 与 `name` 作为图标最后确定的值，并给图标生成唯一的 `font_class` 与 `code` ，并将图标状态更改为 `status: 20`，此操作详见审核接口。
