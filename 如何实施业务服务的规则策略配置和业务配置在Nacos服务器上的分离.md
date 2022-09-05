![](http://nepxion.gitee.io/discovery/docs/icon-doc/information.png) 本文档只适用于Discovery 6.16.0及以上版本的集成方式

如果您是通过Spring Cloud Alibaba中间件使用Spring Cloud技术栈，那么您也许会使用Spring Cloud Alibaba Nacos Config来使用Nacos服务器的来动态配置业务属性

Nepxion Discovery框架也可以通过Nacos服务器的来动态配置规则策略。本着尽量减少重复配置的方式，Nepxion Discovery框架支持利用Spring Cloud Alibaba Nacos Config的接入地址等配置，但是这么做，也有个弊端，即业务配置和规则策略配置混在Nacos服务器上的同一个配置Namespace下。Nepxion Discovery框架也支持把规则策略配置在不同的Namespace下，甚至不同的Nacos服务器下

# 同一个Nacos服务器，不同的Namespace配置方式
```
spring.cloud.nacos.config.server-addr=192.168.0.1:8848
spring.cloud.nacos.config.namespace=application

nacos.namespace=nepxion
```
表示，同一样192.168.0.1:8848的Nacos服务器，业务配置在application的Namespace下，规则策略配置在nepxion的Namespace下

# 不同的Nacos服务器配置方式
```
spring.cloud.nacos.config.server-addr=192.168.0.1:8848

nacos.server-addr=localhost:192.168.0.2:8848
```
表示，业务配置在192.168.0.1:8848的Nacos服务器下，规则策略配置在192.168.0.2:8848的Nacos服务器下

# 逻辑解释

在Nepxion Discovery层面上看，先去寻址`nacos`为前缀的配置，如果找不到，再去寻址`spring.cloud.nacos.config`为前缀的配置，所以，在取值方式上，`nacos.x.y.z`优先于`spring.cloud.nacos.config.x.y.z`