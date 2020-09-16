## 启动方式

https://github.com/zouyx/agollo/wiki/%E5%90%AF%E5%8A%A8%E6%96%B9%E5%BC%8F

## 根据 namespace 获取配置

```golang
cache := client.GetConfigCache(namespace)
v,e:=cache.Get("key")
```