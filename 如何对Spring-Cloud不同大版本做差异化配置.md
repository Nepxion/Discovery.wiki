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

## 循环依赖
```
# 解决循环依赖的问题。支持2021.x或更高版本的配置，其它版本不需要该行配置
spring.main.allow-circular-references=true
```

## Swagger兼容
```
# 解决Swaager不兼容问题。支持2021.x或更高版本的配置，其它版本不需要该行配置
spring.mvc.pathmatch.matching-strategy=ant-path-matcher
```


