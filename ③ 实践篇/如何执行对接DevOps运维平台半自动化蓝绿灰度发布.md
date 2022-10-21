![](http://nepxion.gitee.io/discovery/docs/discovery-doc/AutomationRelease.jpg)

① 第一次蓝绿灰度发布

通过`创建版本蓝绿灰度发布`，手工输入条件表达式，后端链路智能编排。Open API支持Yaml和Json格式两种，任选一个
```
http://localhost:6001/strategy/create-version-release-yaml/{group}/{serviceId}
http://localhost:6001/strategy/create-version-release-json/{group}/{serviceId}
```
接口传输内容示例
```
service:
  - service-a
  - service-b
blueGreen:
  - expression: "#H['xyz'] == '1'"
     route: green
  - expression: "#H['xyz'] == '2'"
     route: blue
```

② 第二次以及未来N次蓝绿灰度发布

通过`重新创建版本蓝绿灰度发布`，把需要重新执行蓝绿灰度发布的服务列表加入，重用上次的保留条件表达式，进行蓝绿灰度发布。Open API支持Yaml和Json格式两种，任选一个
```
http://localhost:6001/strategy/recreate-version-release-yaml/{group}/{serviceId}
http://localhost:6001/strategy/recreate-version-release-json/{group}/{serviceId}
```
接口传输内容示例
```
service:
  - service-a
  - service-b
condition: true
```

③ 停止蓝绿灰度发布

通过`重置蓝绿灰度发布`，保留条件表达式，清除链路路由，以便下一次蓝绿灰度发布不再输入条件表达式。Open API如下
```
http://localhost:6001/strategy/reset-release/{group}/{serviceId}
```

④ 定时更新灰度发布

DevOps运维平台每隔一段时间，调整灰度权重比例（减少旧版本流量，增加新版本流量），平稳达到流量从旧版本到新版本的迁移

⑤ 半自动化蓝绿灰度发布模拟流程测试

框架通过自动化测试方式提供一个半自动化蓝绿灰度发布的模拟流程，请参考[半自动化蓝绿灰度发布模拟器指南示例](https://github.com/Nepxion/DiscoveryGuide/tree/6.x.x-simulator)，分支为6.x.x-simulator

采用全链路智能编排 + 流量侦测相结合的做法，支持网关和服务为侦测入口两种方式，用于测试环境或者开发环境通过自动化测试手段验证全链路蓝绿灰度方式的准确性

![](http://nepxion.gitee.io/discovery/docs/icon-doc/error.png) 注意事项

禁止在生产环境使用

![](http://nepxion.gitee.io/discovery/docs/icon-doc/information_message.png) application.properties配置文件

- “spring.application.test.console.url”替换成部署在测试环境控制台的地址
- “testcase.group”和“testcase.service”替换成相应的订阅的组名和服务名
- 网关侦测入口或者服务侦测入口任选一种，把“testcase.inspect.url”替换成相应的网关地址或者服务地址。当选择网关作为侦测入口时候，“testcase.inspect.context.service”替换成网关后第一跳的服务名，当选择服务作为侦测入口时候，“testcase.inspect.context.service”不能配置
- 其它参数可以按照默认的来设置，不需要改动

```
# 自动化测试框架内置配置
# 测试用例类的扫描路径
spring.application.test.scan.packages=com.nepxion.discovery.simulator
# 测试用例的配置内容推送后，等待生效的时间。推送远程配置中心后，再通知各服务更新自身的配置缓存，需要一定的时间，缺失则默认为3000
spring.application.test.config.operation.await.time=5000
# 测试用例的配置内容推送的控制台地址。控制台是连接服务注册发现中心、远程配置中心和服务的纽带
spring.application.test.console.url=http://localhost:6001/

# 业务测试配置
# 订阅的组名
testcase.group=discovery-guide-group
# 订阅的服务名
testcase.service=discovery-guide-gateway
# testcase.service=discovery-guide-service-a

# 网关侦测入口地址
testcase.inspect.url=http://localhost:5001/discovery-guide-service-a/inspector/inspect
# 网关侦测入口转发服务
testcase.inspect.context.service=discovery-guide-service-a

# 服务侦测入口地址
# testcase.inspect.url=http://localhost:3001/inspector/inspect

# 每个测试用例执行循环次数
testcase.loop.times=1

# 测试用例的灰度权重采样总数。采样总数越大，灰度权重准确率越高，但耗费时间越长
testcase.bluegreen.sample.count=100

# 测试用例的灰度权重采样总数。采样总数越大，灰度权重准确率越高，但耗费时间越长
testcase.gray.sample.count=500
# 测试用例的灰度权重准确率偏离值。采样总数越大，灰度权重准确率偏离值越小
testcase.gray.weight.offset=5
```

![](http://nepxion.gitee.io/discovery/docs/icon-doc/information_message.png) 规则策略文件

在如下四个文件

- discovery-first-version-basic-release.yaml
- discovery-first-version-bluegreen-gray-release.yaml
- discovery-second-version-basic-release.yaml
- discovery-second-version-bluegreen-gray-release.yaml

如下服务列表替换成测试环境要模拟蓝绿灰度发布的服务列表
```
service:
  - discovery-guide-service-a
  - discovery-guide-service-b
```

![](http://nepxion.gitee.io/discovery/docs/icon-doc/information_message.png) 模拟流程部分结果

```
【模拟场景3】蓝绿策略，测试全链路调用，Header xyz缺失...
抽样次数 : 100
调用结果 : discovery-guide-service-a@1.1命中次数=0
调用结果 : discovery-guide-service-a@1.0命中次数=100
调用结果 : discovery-guide-service-b@1.1命中次数=0
调用结果 : discovery-guide-service-b@1.0命中次数=100
测试结果 : 通过
【模拟场景3】蓝绿策略，测试全链路调用，Header xyz等于1...
抽样次数 : 100
调用结果 : discovery-guide-service-a@1.1命中次数=0
调用结果 : discovery-guide-service-a@1.0命中次数=100
调用结果 : discovery-guide-service-b@1.1命中次数=0
调用结果 : discovery-guide-service-b@1.0命中次数=100
测试结果 : 通过
【模拟场景3】蓝绿策略，测试全链路调用，Header xyz等于2...
抽样次数 : 100
调用结果 : discovery-guide-service-a@1.1命中次数=100
调用结果 : discovery-guide-service-a@1.0命中次数=0
调用结果 : discovery-guide-service-b@1.1命中次数=100
调用结果 : discovery-guide-service-b@1.0命中次数=0
测试结果 : 通过
【模拟场景3】灰度策略，测试全链路调用，Header xyz缺失...
抽样次数 : 500
抽样进度 : 第100次...
抽样进度 : 第200次...
抽样进度 : 第300次...
抽样进度 : 第400次...
抽样进度 : 第500次...
调用结果 : discovery-guide-service-a@1.1命中次数=0
调用结果 : discovery-guide-service-a@1.0命中次数=500
调用结果 : discovery-guide-service-b@1.1命中次数=0
调用结果 : discovery-guide-service-b@1.0命中次数=500
权重结果偏差值=5%
期望结果 : 旧版本路由权重=100%, 新版本路由权重=0%
最终结果 : 旧版本路由权重=100.0%, 新版本路由权重=0.0%
测试结果 : 通过
【模拟场景3】灰度策略，测试全链路调用，Header xyz等于3...
抽样次数 : 500
抽样进度 : 第100次...
抽样进度 : 第200次...
抽样进度 : 第300次...
抽样进度 : 第400次...
抽样进度 : 第500次...
调用结果 : discovery-guide-service-a@1.1命中次数=52
调用结果 : discovery-guide-service-a@1.0命中次数=448
调用结果 : discovery-guide-service-b@1.1命中次数=52
调用结果 : discovery-guide-service-b@1.0命中次数=448
权重结果偏差值=5%
期望结果 : 旧版本路由权重=90%, 新版本路由权重=10%
最终结果 : 旧版本路由权重=89.6%, 新版本路由权重=10.4%
测试结果 : 通过
【模拟场景3】灰度策略，测试全链路调用，Header xyz等于4...
抽样次数 : 500
抽样进度 : 第100次...
抽样进度 : 第200次...
抽样进度 : 第300次...
抽样进度 : 第400次...
抽样进度 : 第500次...
调用结果 : discovery-guide-service-a@1.1命中次数=147
调用结果 : discovery-guide-service-a@1.0命中次数=353
调用结果 : discovery-guide-service-b@1.1命中次数=147
调用结果 : discovery-guide-service-b@1.0命中次数=353
权重结果偏差值=5%
期望结果 : 旧版本路由权重=70%, 新版本路由权重=30%
最终结果 : 旧版本路由权重=70.6%, 新版本路由权重=29.4%
测试结果 : 通过
【模拟场景3】* 测试通过...
```

上面提到的步骤，请参考
- Github Wiki ：[如何使用DevOps运维平台对接的公共接口 - 策略接口](https://github.com/Nepxion/Discovery/wiki/如何使用DevOps运维平台对接的公共接口#策略接口)
- Gitee Wiki ：[如何使用DevOps运维平台对接的公共接口 - 策略接口](https://gitee.com/nepxion/Discovery/wikis/pages?sort_id=6428158&doc_id=1124387#策略接口)

<br><br><br>
<p>2017-2050 &copy;<a href="http://www.nepxion.com" tppabs="#">Nepxion Studio</a> Apache License</p>

<a href="https://github.com/Nepxion" tppabs="#" target="_blank"><img width="25" height="25" src="http://nepxion.gitee.io/discovery/docs/icon-doc/github.png"></a>&nbsp;  <a href="https://gitee.com/Nepxion" tppabs="#" target="_blank"><img width="25" height="25" src="http://nepxion.gitee.io/discovery/docs/icon-doc/gitee.png"></a>&nbsp;  <a href="https://search.maven.org/search?q=g:com.nepxion" tppabs="#" target="_blank"><img width="25" height="25" src="http://nepxion.gitee.io/discovery/docs/icon-doc/maven.png"></a>&nbsp;  <a href="http://nepxion.gitee.io/discovery/docs/contact-doc/wechat.jpg" tppabs="#" target="_blank"><img width="25" height="25" src="http://nepxion.gitee.io/discovery/docs/icon-doc/wechat.png"></a>&nbsp;  <a href="http://nepxion.gitee.io/discovery/docs/contact-doc/dingding.jpg" tppabs="#" target="_blank"><img width="25" height="25" src="http://nepxion.gitee.io/discovery/docs/icon-doc/dingding.png"></a>&nbsp;  <a href="http://nepxion.gitee.io/discovery/docs/contact-doc/gongzhonghao.jpg" tppabs="#" target="_blank"><img width="25" height="25" src="http://nepxion.gitee.io/discovery/docs/icon-doc/gongzhonghao.png"></a>&nbsp;  <a href="mailto:1394997@qq.com" tppabs="#"><img width="25" height="25" src="http://nepxion.gitee.io/discovery/docs/icon-doc/email.png"></a>

![Total visits](https://visitor-badge.laobi.icu/badge?page_id=Nepxion&title=total%20visits)