## 启动方式

https://github.com/zouyx/agollo/wiki/%E5%90%AF%E5%8A%A8%E6%96%B9%E5%BC%8F

## 根据 namespace 获取配置

```golang
config := client.GetConfig(namespace)
```

## 根据默认 namespace 获取配置
- String
  
```golang
client.GetStringValue(Key,DefaultValue)
```

- Int
  
```golang
client.GetIntValue(Key,DefaultValue)
```

- Float
  
```golang
client.GetFloatValue(Key,DefaultValue)
```

- Bool
  
```golang
client.GetBoolValue(Key,DefaultValue)
```