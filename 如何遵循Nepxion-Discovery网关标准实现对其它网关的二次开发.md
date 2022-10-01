目前Nepxion Discovery支持Spring Cloud Gateway和Netflix Zuul实现对Spring Cloud服务全链路流量管控的功能，如果使用者希望把这个功能逻辑和标准移植到其它网关上，参考如下

# Nepxion Discovery网关功能
- 支持网关过滤器实现外部业务Header转化成全链路流量管控Header
- 支持网关实现对流量管控规则等相关埋点在监控平台（例如，SkyWalking/Jaeger）的输出
- 支持网关在异步（WebFlux）负载均衡机制下Header上下文对象缓存的处理
- 支持网关实现动态路由规则在六大配置中心（例如，Nacos/Apollo/Consul/Etcd/Redis/ZooKeeper）的订阅
- 支持网关实现动态路由规则增/删/改监听并通过事件总线推送事件，供外部订阅

# 其它网关二次开发

## 业务Header转化成全链路流量管控Header
