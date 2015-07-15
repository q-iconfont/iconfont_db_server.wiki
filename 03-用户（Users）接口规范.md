## 用户接口

主要举出获取已登录用户信息，以及获取其他用户信息的方法。其中获取已登录用户需要在 header 中存在 `User-RTX` 字段（不区分大小写）获取其他用户需要传递 `userId` 的值。

### 获取已登录用户信息

需要在 header 中存在 `User-RTX` 字段（不区分大小写）。

    GET /user

**Response**

```json
{
    "ret": true,
    "data": {
        "id": 4,
        "name": "hello.world",
        "actor": 0
    }
}
```
### 获取全部用户

    GET /users

**Response**

```json
{
    "ret": true,
    "data": [
        {
            "id": 1,
            "name": "minghao.yu",
            "actor": 2
        },
        {
            "id": 2,
            "name": "shaonan.zhang",
            "actor": 1
        },
        {
            "id": 3,
            "name": "missy.liu",
            "actor": 0
        },
        {
            "id": 4,
            "name": "hello.world",
            "actor": 0
        }
    ]
}
```

### 获取单个用户信息（他人）

    GET /user/:userId

**Response**

```json
{
    "ret": true,
    "data": {
        "id": 4,
        "name": "hello.world",
        "actor": 0
    }
}
```

### 修改用户信息（他人）

超管可以修改其他用户的权限，将其提升至大库管理员

    PATCH /user/:userId

**Parameters**

名称        |类型    |描述
:-----------|:-------|:--
`actor`     |`number` |用户角色权限

**Response**

```json
{
    "ret": true,
    "data": null
}
```