目前Nepxion Discovery支持Spring Cloud Gateway和Netflix Zuul实现对Spring Cloud服务全链路流量管控的功能，如果使用者希望把这个功能逻辑和标准移植到其它网关上，参考如下

# Nepxion Discovery网关功能
- 支持网关对流量管控规则的解析
- 支持网关过滤器实现全链路流量管控Header的传递
- 支持网关实现对流量管控规则等相关埋点在监控平台（例如，SkyWalking/Jaeger）的输出
- 支持网关在异步（WebFlux）负载均衡机制下Header上下文对象缓存的处理
- 支持网关实现动态路由规则在六大配置中心（例如，Nacos/Apollo/Consul/Etcd/Redis/ZooKeeper）的订阅
- 支持网关实现动态路由规则增/删/改监听并通过事件总线推送事件，供外部订阅

# 其它网关二次开发

参考https://github.com/Nepxion/Discovery/blob/6.x.x/discovery-plugin-strategy/discovery-plugin-strategy-starter-gateway

## 流量管控规则的解析
① StrategyWrapper封装流量管控的解析逻辑

其它网关如果也是Java网关，重用StrategyWrapper逻辑即可

## 全链路流量管控Header的传递
① AbstractGatewayStrategyRouteFilter

- `filterOrder`需要设置合适的值，一般是把过滤器放在处理外部Header网关内置过滤器之后
- `gatewayHeaderPriority`和`gatewayOriginalHeaderIgnored`开关逻辑
    - `gatewayHeaderPriority`开关逻辑，举例，版本蓝绿Header`n-d-version`可以由网关本身从配置中心的规则获取并解析出来，被全链路传递下去，但是版本蓝绿Header也可以从网关外部传入（Postman上设置并传入）。`gatewayHeaderPriority`如果设置`true`，表示优先取值配置中心的值，如果没有配置，则取值外部传入的值，如果设置`false`逻辑刚好相反
    - `gatewayOriginalHeaderIgnored`开关逻辑，举例，当`gatewayHeaderPriority`为`true`，如果`gatewayOriginalHeaderIgnored`设置为`true`，表示配置中心未设置版本蓝绿Header`n-d-version`的值，而外部却传入该值，那么网关拒绝这个外部传入的值，反之则接受
    - 上述两个开关的逻辑实现，参考`GatewayStrategyFilterResolver`
- `gatewayCoreHeaderTransmissionEnabled`开关逻辑，全局订阅下，用户可能不需要全链路传递流量管控Header，通过该开关设置`false`关闭Header传递

