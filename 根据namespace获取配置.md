- 根据namespace获取配置

```golang
config := agollo.GetConfig(namespace)
```

- String
  
```golang
config.GetStringValue(Key,DefaultValue)
```

- Int
  
```golang
config.GetIntValue(Key,DefaultValue)
```

- Float
  
```golang
config.GetFloatValue(Key,DefaultValue)
```

- Bool
  
```golang
config.GetBoolValue(Key,DefaultValue)
```