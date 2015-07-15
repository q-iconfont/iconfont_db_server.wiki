## 收藏接口

主要举出获取用户全部收藏图标，新增收藏图标和删除收藏图标的接口。

### 获取全部收藏

    GET /user/collections

**Response**

```json
{
    "ret": true,
    "data": [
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
            "repository_id": 1,
            "collections": {
                "user_id": 1,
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
            "create_time": "2015-07-15T21:12:30.000Z",
            "apply_time": null,
            "status": 20,
            "uploader": 1,
            "repository_id": 1,
            "collections": {
                "user_id": 1,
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
            "create_time": "2015-07-15T21:12:30.000Z",
            "apply_time": null,
            "status": 20,
            "uploader": 1,
            "repository_id": 1,
            "collections": {
                "user_id": 1,
                "icon_id": 3
            }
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
            "repository_id": 1,
            "collections": {
                "user_id": 1,
                "icon_id": 4
            }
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
            "repository_id": 1,
            "collections": {
                "user_id": 1,
                "icon_id": 5
            }
        }
    ]
}
```

### 新增收藏

    POST /user/collections/:colId

**Response**

```json
{
    "ret": true,
    "data": null
}
```

### 删除收藏

    DELETE /user/collections/:colId

**Response**

```json
{
    "ret": true,
    "data": null
}


