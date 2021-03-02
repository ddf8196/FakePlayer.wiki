## 客户端发送

### 获取假人列表
```
{
    "type": "list"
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

### 获取假人状态
```
{
    "type": "getState",
    "data": {
        "name": "假人名称"
    }
}
```

## 断开连接假人
```
{
    "type": "disconnect",
    "data": {
        "name": "假人名称"
    }
}
```

## 连接假人
```
{
    "type": "connect",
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

### 假人状态响应
```
{
    "type": "getState",
    "data": {
        "name": "假人名称",
        "success": true,
        "reason": ""
        "state": 0
    }
}
```
```
state
```

## 断开连接假人响应
```
{
    "type": "disconnect",
    "data": {
        "name": "假人名称"
        "success": true,
        "reason": ""
    }
}
```

## 连接假人响应
```
{
    "type": "connect",
    "data": {
        "name": "假人名称"
        "success": true,
        "reason": ""
    }
}
```