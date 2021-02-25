## 客户端发送
### 获取假人列表
```
{
    "type": "list",
    "data": {}
}
```
### 添加假人
```
{
    "type": "add",
    "data": {
        "name": "假人名称",
        "skin": "假人皮肤(steve或alex)"
    }
}
```
### 移除假人
```
{
    "type": "remove",
    "data": {
        "name": "假人名称"
    }
}
```

## 服务端响应
### 假人列表响应
```
{
    "type": "list",
    "data": {
        "list": [
            "假人名称1",
            "假人名称2"
        ]
    }
}
```

### 添加假人响应
```
{
    "type": "add",
    "data": {
        "name": "假人名称",
        "success": true,
        "reason": ""
    }
}
```

### 移除假人响应
```
{
    "type": "remove",
    "data": {
        "name": "假人名称",
        "success": true,
        "reason": ""
    }
}
```