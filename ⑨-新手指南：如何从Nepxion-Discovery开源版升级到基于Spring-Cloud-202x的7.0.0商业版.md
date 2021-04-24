Nepxion Discovery开源版从6.9.0开始和基于Spring Cloud 2020的7.0.0商业版做最大使用性差异的屏蔽，但依旧有如下差异
- 对于Spring Cloud 202x版，去掉了对应的Netflix组件引用和相应配置，包括Ribbon、Zuul、Hystrix，使用者不能在该版本中使用这三个组件
- 对于Spring Cloud 202x版，由于它已经移除了Ribbon，用户自定义扩展的时候，需要把`com.netflix.loadbalancer.Server`改为`org.springframework.cloud.client.ServiceInstance`
- 对于Spring Cloud 202x版，由于它采用的负载均衡Spring Cloud LoadBalancer是基于异步的WebFlux，所以必须加上DiscoveryAgent，如下方式
> -javaagent:C:/opt/discovery-agent/discovery-agent-starter-${discovery.agent.version}.jar -Dthread.scan.packages=reactor.core.publisher