Nepxion Discovery开源版和基于Spring Cloud 2020的7.0.0（含）以上商业版在实现上做了最大使用性差异的屏蔽，但依旧有如下无法规避的兼容性问题

# WebFlux的支持
Spring Cloud 20xx版采用的负载均衡Spring Cloud LoadBalancer是基于异步的WebFlux，那么必须加上DiscoveryAgent，如下方式
```
-javaagent:C:/opt/discovery-agent/discovery-agent-starter-${discovery.agent.version}.jar
```

`${discovery.agent.version}`为版本号，例如，`1.3.1`

在Linux操作系统或者容器环境下，DiscoveryAgent在启动过程中，如果出现以下提示
```
(com.nepxion.discovery.agent.plugin.Pluginfinder) /.../discovery/plugin is not found
```
必须赋予`discovery/plugin`目录相应读权限，否则DiscoveryAgent会无法正常工作

# Netflix组件的移除
Spring Cloud 20xx版移除相应的Netflix组件引用和相应配置，包括Ribbon、Zuul、Hystrix，那么Nepxion Discovery也移除了这三个组件的扩展功能

# 负载均衡实例名的修改
Spring Cloud 20xx版移除了Ribbon，那么用户自定义扩展的时候，需要把`com.netflix.loadbalancer.Server`改为`org.springframework.cloud.client.ServiceInstance`，主要接口和用法不变

# 调用链中间件的不兼容
Spring Cloud 20xx版不再兼容和支持Opentracing协议，那么Nepxion Discovery对Opentracing相关扩展在Spring Cloud 20xx也无法工作

<br><br><br>
<p>2017-2050 &copy;<a href="http://www.nepxion.com" tppabs="#">Nepxion Studio</a> Apache License</p>

<a href="https://github.com/Nepxion" tppabs="#" target="_blank"><img width="25" height="25" src="https://nepxion.github.io/Discovery/docs/icon-doc/github.png"></a>&nbsp;  <a href="https://gitee.com/Nepxion" tppabs="#" target="_blank"><img width="25" height="25" src="https://nepxion.github.io/Discovery/docs/icon-doc/gitee.png"></a>&nbsp;  <a href="https://search.maven.org/search?q=g:com.nepxion" tppabs="#" target="_blank"><img width="25" height="25" src="https://nepxion.github.io/Discovery/docs/icon-doc/maven.png"></a>&nbsp;  <a href="https://nepxion.github.io/Discovery/docs/contact-doc/wechat.jpg" tppabs="#" target="_blank"><img width="25" height="25" src="https://nepxion.github.io/Discovery/docs/icon-doc/wechat.png"></a>&nbsp;  <a href="https://nepxion.github.io/Discovery/docs/contact-doc/dingding.jpg" tppabs="#" target="_blank"><img width="25" height="25" src="https://nepxion.github.io/Discovery/docs/icon-doc/dingding.png"></a>&nbsp;  <a href="https://nepxion.github.io/Discovery/docs/contact-doc/gongzhonghao.jpg" tppabs="#" target="_blank"><img width="25" height="25" src="https://nepxion.github.io/Discovery/docs/icon-doc/gongzhonghao.png"></a>&nbsp;  <a href="mailto:1394997@qq.com" tppabs="#"><img width="25" height="25" src="https://nepxion.github.io/Discovery/docs/icon-doc/email.png"></a>

![Total visits](https://visitor-badge.laobi.icu/badge?page_id=Nepxion&title=total%20visits)