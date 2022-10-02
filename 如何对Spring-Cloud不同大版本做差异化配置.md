# Spring Cloud Hoxton版

## Spring Cloud Gateway兼容
Nepxion Discovery在Hoxton版只支持Ribbon负载均衡，必须在Spring Cloud Gateway加上如下配置
```
# 当启动自动路由（locator.enabled=true）时候，必须关闭reactive模式，否则无法执行蓝绿灰度发布。只有H版需要该配置
spring.cloud.discovery.reactive.enabled=false
```

# Spring Cloud 2020版
无

# Spring Cloud 2021版
无


