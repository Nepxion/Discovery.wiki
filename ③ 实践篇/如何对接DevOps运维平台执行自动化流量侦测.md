全链路侦测，用来侦测调试蓝绿灰度发布、路由隔离等一系列流量管控手段是否符合预期

## 自动化流量侦测
![](http://nepxion.gitee.io/discovery/docs/discovery-doc/Inspector.jpg)

使用者集成Nepxion Discovery后，需要通过Postman调用一下去验证是否成功集成，该方式比较繁琐，可以通过“全链路流量侦测”方式进行验证

![](http://nepxion.gitee.io/discovery/docs/icon-doc/confirm_32.png) 适合在生产环境使用

支持网关和服务为侦测入口两种方式，通过自动化测试手段验证全链路蓝绿灰度方式的准确性，由于不能通过大规模模拟调用来冲击生产环境的稳定性，需要通过人工判断来确定结果的准确性

![](http://nepxion.gitee.io/discovery/docs/icon-doc/warning.png) 注意事项

使用侦测功能，服务必须引入discovery-plugin-admin-center-starter依赖

![](http://nepxion.gitee.io/discovery/docs/icon-doc/information_message.png) 执行过程，有两种方式

- 通过[https://github.com/Nepxion/DiscoveryTool/releases](https://github.com/Nepxion/DiscoveryTool/releases)下载最新版本的Discovery Inspector
    - 解压后，根据下文提示做相应修改
    - 运行startup.cmd或者startup.sh
- 编译[https://github.com/Nepxion/DiscoveryTool/tree/inspector](https://github.com/Nepxion/DiscoveryTool/tree/inspector)，分支为inspector
    - 下载后，根据下文提示做相应修改
    - 执行mvn clean install，运行打包过程中的自动化测试，或者执行mvn clean install -DskipTests，产生第一种方式的包，再运行startup.cmd或者startup.sh

![](http://nepxion.gitee.io/discovery/docs/icon-doc/information_message.png) 修改application.properties配置文件

- 网关侦测入口或者服务侦测入口任选一种，把testcase.inspect.url替换成相应的网关地址或者服务地址
    - 当选择网关作为侦测入口，testcase.inspect.context.service替换成网关后第一跳的服务名
    - 当选择服务作为侦测入口，testcase.inspect.context.service禁止配置
- 其它参数可以遵照默认设置，也可以视具体使用场景做改动

```
# 网关侦测入口地址
testcase.inspect.url=http://localhost:5001/discovery-guide-service-a/inspector/inspect
# 网关侦测入口转发服务
testcase.inspect.context.service=discovery-guide-service-a

# 服务侦测入口地址
# testcase.inspect.url=http://localhost:3001/inspector/inspect

# 测试用例的总数。采样总数越大，准确率越高，但耗费时间越长。缺失则默认为10
# testcase.sample.count=10

# 测试用例结果的过滤，不允许出现空格。缺失则默认为ID,V，即显示服务名和版本号
# 候选项包括
# ID,UID,AID,T,P,H,V,R,E,Z,G,A,TID,SID
# ID=ServiceId,UID=UUID,AID=ApplicationId,T=ServiceType,P=Plugin,H=host:port,V=Version,R=Region,E=Environment,Z=Zone,G=Group,A=Active,TID=TraceId,SID=SpanId
# testcase.result.filter=ID,V

# 测试用例抛错，通过debug日志定位问题
# logging.level.com.nepxion.discovery.inspector=debug
```

![](http://nepxion.gitee.io/discovery/docs/icon-doc/information_message.png) 修改规则策略文件

在inspector.yaml里，服务列表替换成要侦测的服务列表，header替换成要侦测的参数
```
service:
  - discovery-guide-service-a
  - discovery-guide-service-b
header:
  xyz: 1
```

![](http://nepxion.gitee.io/discovery/docs/icon-doc/information_message.png) 参考侦测部分结果

```
[ID=discovery-guide-gateway][V=1.0] -> [ID=discovery-guide-service-a][V=1.0] -> [ID=discovery-guide-service-b][V=1.0]
```

## 流量侦测接口
使用者可以通过DevOps运维平台来对接流量侦测接口，实现DevOps运维平台界面上的全链路流量侦测功能

具体用法，请参考
- Github Wiki ：[如何使用DevOps运维平台对接的公共接口 - 流量侦测接口](https://github.com/Nepxion/Discovery/wiki/如何使用DevOps运维平台对接的公共接口#流量侦测接口)
- Gitee Wiki ：[如何使用DevOps运维平台对接的公共接口 - 流量侦测接口](https://gitee.com/nepxion/Discovery/wikis/pages?sort_id=6428158&doc_id=1124387#流量侦测接口)