目前Nepxion Discovery不支持象RocketMQ、RabbitMQ、Redis等数据存储型中间件的全链路流量管控。本文提供一定的思路，以供开发者把这些中间件绑定在Nepxion Discovery全链路流量管控的逻辑上，例如，RocketMQ、RabbitMQ、Redis可以和服务进行联合灰度蓝绿发布

# 中间件流量管控绑定服务元数据属性
支持实现中间件根据服务自身元数据属性来实施流量管控，例如，根据不同的版本差异化的选择消息队列的Queue，发生消息之前，先获取到服务版本，选择Queue
```java
@Autowired
private PluginAdapter pluginAdapter;

String version = pluginAdapter.getVersion();
```

