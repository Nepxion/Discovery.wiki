# 目录
- [对接DevOps运维平台架构方案](#对接DevOps运维平台架构方案)
    - [对接DevOps运维平台架构](#对接DevOps运维平台架构)
    - [对接DevOps运维平台方案](#对接DevOps运维平台方案)
- [对接DevOps运维平台环境搭建](#对接DevOps运维平台环境搭建)
- [对接DevOps运维平台最佳实践](#对接DevOps运维平台最佳实践)
    - [启动故障转移（可选）](#启动故障转移（可选）)
    - [启动蓝绿灰度兜底策略](#启动蓝绿灰度兜底策略)
    - [上线新服务](#上线新服务)
    - [启动蓝绿灰度发布](#启动蓝绿灰度发布)
    - [启动无损下线（可选）](#启动无损下线（可选）)
    - [下线旧服务](#下线旧服务)
    - [停止无损下线（可选）](#停止无损下线（可选）)
    - [停止蓝绿灰度发布](#停止蓝绿灰度发布)
- [对接DevOps运维平台步骤详解](#对接DevOps运维平台步骤详解)
    - [流量染色](#流量染色)
    - [故障转移](#故障转移)
    - [蓝绿灰度发布](#蓝绿灰度发布)
    - [无损下线](#无损下线)
- [对接DevOps运维平台半自动化发布](#对接DevOps运维平台半自动化发布)
- [对接DevOps运维平台公共接口](#对接DevOps运维平台公共接口)

![](http://nepxion.gitee.io/discovery/docs/icon-doc/information.png) 本文档只适用于Discovery 6.16.3及以上版本的集成方式

# 对接DevOps运维平台架构方案

## 对接DevOps运维平台架构

① 控制台需要连接注册中心和配置中心

② 控制台建议实现高可用架构，控制台前面部署API网关和运维平台对接

## 对接DevOps运维平台方案

① 运维平台调用控制台的Open API，控制台进行链路智能编排

② 控制台把最终蓝绿灰度规则策略推送到配置中心

![](http://nepxion.gitee.io/discovery/docs/discovery-doc/ConsoleArchitecture.jpg)

# 对接DevOps运维平台环境搭建
① 下载代码，Git clone [https://github.com/Nepxion/DiscoveryGuide.git](https://github.com/Nepxion/DiscoveryGuide.git)，分支为6.x.x-simple。代码很简洁，建议复制出来形成独立工程进行部署

② 运行`discovery-guide-console`下面的`DiscoveryGuideConsole.java`

③ 控制台需要实现高可用，做集群部署，可以前置API网关或者Nginx

# 对接DevOps运维平台最佳实践
> 最佳实践采用举例说明，使用者需要依据实际情况来确认版本号、业务参数名和值等

生产环境上，全链路调用路径，如下
```
API网关 -> 服务A -> 服务B
```
2021年6月1日，运维平台已经上线了服务A和服务B各1个实例，进行如下染色

① 它们的组通过`流量染色`步骤，都赋予为`nepxion`（如果整个企业只有一个网关，可以不设置组，缺省为`default`）

② 它们的版本号通过`流量染色`步骤，都赋予为`20210601-0001`

## 启动故障转移（可选）

在新版本服务上线之前，通过`故障转移`步骤实施，启动故障转移功能

可以通过运维平台实施故障转移的管控

## 启动蓝绿灰度兜底策略

在API网关上，通过`蓝绿灰度发布`的`创建版本蓝绿灰度发布`步骤，创建兜底规则策略，避免流量进入新服务实例

`Yaml`格式
```
service:
  - a
  - b
```
`Json`格式
```
{
  "service": ["a", "b"]
}
```

以Nacos和Apollo配置中心为例，举例配置方式。下同

① Nacos配置中心Group为`nepxion`或者`default`，Data Id为`API网关的服务名`

② Apollo配置中心Key为`API网关的服务名-nepxion`或者`API网关的服务名-default`

## 上线新服务

2021年7月1日，运维平台上线新的服务A和服务B各1个实例，进行如下染色，两个新服务实例都启动成功

① 它们的组通过`流量染色`步骤，都赋予为`nepxion`（如果整个企业只有一个网关，可以不设置组，缺省为`default`）

② 它们的版本号通过`流量染色`步骤，都赋予为`20210701-0001`

## 启动蓝绿灰度发布

在API网关上，通过`蓝绿灰度发布`的`创建版本蓝绿灰度发布`步骤，创建蓝绿灰度发布规则策略

通过在调用API网关的URL上增加基于`Header/Parameter/Cookie`的业务参数`xyz`

① 蓝绿发布
- `xyz`为`1`，切换到蓝路由（旧版本链路）
- `xyz`为`2`，切换到绿路由（新版本链路）
- `xyz`缺失，切换到兜底路由（旧版本链路）

`Yaml`格式
```
service:
  - a
  - b
blueGreen:
  - expression: "#H['xyz'] == '1'"
    route: green
  - expression: "#H['xyz'] == '2'"
    route: blue
```
`Json`格式
```
{
  "service": ["a", "b"],
  "blueGreen": [
    {
      "expression": "#H['xyz'] == '1'",
      "route": "green"
    }, 
    {
      "expression": "#H['xyz'] == '2'",
      "route": "blue"
    }
  ]
}
```

② 灰度发布
- `xyz`为`3`，稳定路由（旧版本链路）和灰度路由（新版本链路）的流量配比是90:10
- `xyz`为`4`，稳定路由（旧版本链路）和灰度路由（新版本链路）的流量配比是70:30
- `xyz`缺失，稳定路由（旧版本链路）和灰度路由（新版本链路）的流量配比是100:0，即流量不会进行新版本服务的链路

`Yaml`格式
```
service:
  - a
  - b
gray:
  - expression: "#H['xyz'] == '3'"
    weight:
      - 90
      - 10
  - expression: "#H['xyz'] == '4'"
    weight:
      - 70
      - 30
  - weight:
      - 100
      - 0
```
`Json`格式
```
{
  "service": ["a", "b"],
  "gray": [
    {
      "expression": "#H['xyz'] == '3'",
      "weight": [90, 10]
    },
    {
      "expression": "#H['xyz'] == '4'",
      "weight": [70, 30]
    },
    {
      "weight": [100, 0]
    }
  ]
}
```

蓝绿灰度执行结果处理
- 蓝绿灰度发布成功，新版本实例测试通过，流量全部切到新版本实例，下线老版本服务实例
- 蓝绿灰度发布失败，新版本实例测试失败，流量全部切到旧版本实例，下线新版本服务实例，待问题解决后重新上线新服务

## 启动无损下线（可选）

在旧版本服务实例下线之前，在API网关上，执行`无损下线`的`添加下线的服务实例到黑名单`步骤，保证流量不会进入要下线的老版本实例

## 下线旧服务

运维平台停止旧版本的服务实例

## 停止无损下线（可选）

等待一段时间后，待旧服务实例彻底下线，在API网关上，执行`无损下线`的`从黑名单清除所有过期的服务实例`步骤

## 停止蓝绿灰度发布

在API网关上，通过`蓝绿灰度发布`的`清除蓝绿灰度发布`步骤，清除蓝绿灰度发布规则策略

整个流程过程，示意如下，`故障转移`和`无损下线`步骤可以省略

![](http://nepxion.gitee.io/discovery/docs/discovery-doc/DevOps.jpg)

# 对接DevOps运维平台步骤详解
## 流量染色

运维平台通过命令行java -jar启动应用，加入启动参数`-Dmetadata.group=xxx`和`-Dmetadata.version=yyy`，表示给服务实例进行组维度和版本维度的流量染色，即
```
java -jar -Dmetadata.group=xxx -Dmetadata.version=yyy abc.jar
```

基于时间戳格式的全局唯一版本号流量染色，有如下两种最佳实践，使用者根据企业现状，选择一种

① Git插件创建版本号（把版本号创建权力下放给基础架构）

服务通过集成插件git-commit-id-plugin产生git信息文件的方式，获取git.commit.time（最后一次代码提交日期）加{git.total.commit.count}（总提交次数）来自动创建版本号，例如，20210601-567。运维平台不再需要加入启动参数`-Dmetadata.version=yyy`

- 增加Git编译插件

```xml
<plugin>
    <groupId>pl.project13.maven</groupId>
    <artifactId>git-commit-id-plugin</artifactId>
    <executions>
        <execution>
            <goals>
                <goal>revision</goal>
            </goals>
        </execution>
    </executions>
    <configuration>
        <!-- 必须配置，并指定为true -->
        <generateGitPropertiesFile>true</generateGitPropertiesFile>
        <!-- 指定日期格式 -->
        <dateFormat>yyyyMMdd</dateFormat>
        <!-- <dateFormat>yyyy-MM-dd-HH:mm:ss</dateFormat> -->
    </configuration>
</plugin>
```

- 开启Git插件产生版本号的开关

```
# 开启和关闭使用Git信息中的字段单个或者多个组合来作为服务版本号。缺失则默认为false
spring.application.git.generator.enabled=true
```

② 运维平台创建版本号（把版本号创建权力下放给运维平台）

运维平台决定版本号可以采用日期戳-序号的格式
- 日期戳表示当天的日期
- 序号表示当天的发布次数，一般定义为四位，即从0001-9999。序号由运维平台来维护，当天每发布一个版本，序号自加1

这种表示方式具有很强的可读性意义，例如，`20210601-0003`，表示某一组服务实例蓝绿灰度的版本为2021年6月1日发布的第三个版本

## 故障转移

在网关和服务上开启如下开关
```
# 启动和关闭版本故障转移。缺失则默认为false
spring.application.strategy.version.failover.enabled=true
```

运维平台对接控制台，在网关上实施故障转移

① 创建故障转移

网关和服务上有默认故障转移方式，如果通过运维平台来实施管控，则默认故障转移方式失效

② 清除故障转移

运维平台取消实施故障转移方式的管控

具体用法，请参考
- Github Wiki ：[如何使用DevOps运维平台对接的公共接口 - 故障转移接口](https://github.com/Nepxion/Discovery/wiki/如何使用DevOps运维平台对接的公共接口#故障转移接口)
- Gitee Wiki ：[如何使用DevOps运维平台对接的公共接口 - 故障转移接口](https://gitee.com/nepxion/Discovery/wikis/pages?sort_id=6428158&doc_id=1124387#故障转移接口)

## 蓝绿灰度发布

运维平台对接控制台，通过链路在后台智能编排的方式，在网关上实施蓝绿灰度发布

① 创建版本蓝绿灰度发布

运维平台通过创建兜底、蓝绿、灰度、混合蓝绿灰度等四种方式实施流量管控

② 清除蓝绿灰度发布

运维平台完成蓝绿灰度发布

③ 校验版本蓝绿灰度发布

运维平台预验证蓝绿灰度对象是否合法，链路智能编排结果是否正确

④ 校验条件表达式

运维平台预验证条件表达式是否正确

⑤ 获取蓝绿灰度发布

运维平台调用`配置接口`的`获取规则配置对象`步骤，获取其中的蓝绿灰度发布规则策略

具体用法，请参考
- Github Wiki ：[如何使用DevOps运维平台对接的公共接口 - 策略接口](https://github.com/Nepxion/Discovery/wiki/如何使用DevOps运维平台对接的公共接口#策略接口)
- Gitee Wiki ：[如何使用DevOps运维平台对接的公共接口 - 策略接口](https://gitee.com/nepxion/Discovery/wikis/pages?sort_id=6428158&doc_id=1124387#策略接口)

## 无损下线

运维平台对接控制台，在服务实例下线之前，在网关上实施服务实例的黑名单屏蔽，在服务实例下线一段时间后，再解除黑名单屏蔽

① 添加下线的服务实例到黑名单

运维平台下线服务实例之前，通过IP地址和端口添加入黑名单（转化成UUId存储）进行单个屏蔽，返回全局唯一的该服务实例的UUId，即可实现实时无损下线

② 通配添加下线的服务实例到黑名单

运维平台下线服务实例之前，通过UUId前缀的日期或者时间（标识服务实例上线的时间戳）以通配符方式加入黑名单进行批量屏蔽，即可实现实时无损下线

例如：
- A服务有两个实例，实例1的UUId为`20220920-113301-033-4289-533-056`，实例2的UUId为`20220920-113259-190-5762-550-884`，代表它们同一天`2022年09月20日`上线
- 通过`20220920*`通配符的方式，表示屏蔽`2022年09月20日`上线的A服务的所有实例，如果希望更精确，`20220920-11*`，表示屏蔽`2022年09月20日11点`上线的A服务的所有实例

③ 从黑名单清除所有过期的服务实例

运维平台下线服务实例一段时间之后（大于负载均衡`3`个时钟周期，推荐`5`分钟），从黑名单清除所有过期的服务实例

注意事项

UUId全局唯一，同样的服务实例重启注册后，UUId会重新产生，不会重复。添加过多的UUId，虽然不会影响功能，但UUId堆积过多，使规则配置文本变得臃肿，可能会影响配置订阅的响应效率

④ 获取下线的服务实例的黑名单

运维平台调用`配置接口`的`获取规则配置对象`步骤，获取其中的黑名单规则策略

具体用法，请参考
- Github Wiki ：[如何使用DevOps运维平台对接的公共接口 - 无损下线黑名单接口](https://github.com/Nepxion/Discovery/wiki/如何使用DevOps运维平台对接的公共接口#无损下线黑名单接口)
- Gitee Wiki ：[如何使用DevOps运维平台对接的公共接口 - 无损下线黑名单接口](https://gitee.com/nepxion/Discovery/wikis/pages?sort_id=6428158&doc_id=1124387#无损下线黑名单接口)

## 对接DevOps运维平台半自动化发布
① 第一次蓝绿灰度发布

- 创建蓝绿灰度发布
通过`根据Yaml格式创建版本蓝绿灰度发布`或者`根据Json格式创建版本蓝绿灰度发布`，手工输入条件表达式，后端链路智能编排
- 停止蓝绿灰度发布
通过`重置蓝绿灰度发布`，保留条件表达式，清除链路路由，以便下一次蓝绿灰度发布不再输入条件表达式

② 第二次以及未来N次蓝绿灰度发布

-  重新创建蓝绿灰度发布
通过`重新创建版本蓝绿灰度发布`，把需要重新执行蓝绿灰度发布的服务列表加入，重用上次的保留条件表达式，进行蓝绿灰度发布
- 停止蓝绿灰度发布
跟第一次蓝绿灰度发布一样

③ 定时更新灰度发布

- 定时灰度发布
DevOps运维平台每隔一段时间，调整灰度权重比例（减少旧版本流量，增加新版本流量），平稳达到流量从旧版本到新版本的迁移

![](http://nepxion.gitee.io/discovery/docs/discovery-doc/AutomationRelease.jpg)

框架通过自动化测试方式提供一个半自动化蓝绿灰度发布模拟的运行流程，请参考[半自动化蓝绿灰度发布模拟器指南示例](https://github.com/Nepxion/DiscoveryGuide/tree/6.x.x-simulator)，分支为6.x.x-simulator

模拟的运行流程，如下
```
discovery 2022-10-16 10:58:35,551 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:105] - -------------------------------------------------
discovery 2022-10-16 10:58:35,552 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:107] - 【模拟场景1】无蓝绿灰度发布场景...
discovery 2022-10-16 10:58:35,552 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:109] - 【模拟场景1】测试网关 -> 服务A -> 服务B全链路调用...
discovery 2022-10-16 10:58:36,239 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:46] - 调用结果 1 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-3932-212-385][T=service][P=Nacos][H=192.168.31.237:3002][V=1.1][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=e47fe11e79610227][SID=be01cdc34bc09bd8] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-6728-492-473][T=service][P=Nacos][H=192.168.31.237:4002][V=1.1][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=e47fe11e79610227][SID=30b46b61498c7603]
discovery 2022-10-16 10:58:36,291 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:46] - 调用结果 2 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-4973-719-106][T=service][P=Nacos][H=192.168.31.237:3001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=38c98edcc2db0425][SID=f3062426b62ddba4] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-6728-492-473][T=service][P=Nacos][H=192.168.31.237:4002][V=1.1][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=38c98edcc2db0425][SID=f414bc4873a38b75]
discovery 2022-10-16 10:58:36,339 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:46] - 调用结果 3 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-3932-212-385][T=service][P=Nacos][H=192.168.31.237:3002][V=1.1][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=6b8393d0dc972ec9][SID=7135af748b0b68f4] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-7347-087-503][T=service][P=Nacos][H=192.168.31.237:4001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=6b8393d0dc972ec9][SID=f733cd43446f9494]
discovery 2022-10-16 10:58:36,377 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:46] - 调用结果 4 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-4973-719-106][T=service][P=Nacos][H=192.168.31.237:3001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=cf606c5475d61825][SID=fc6d1c848bed58c] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-7347-087-503][T=service][P=Nacos][H=192.168.31.237:4001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=cf606c5475d61825][SID=9542801eea0ef3e7]
discovery 2022-10-16 10:58:36,385 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:114] - 【模拟场景1】* 测试通过...
discovery 2022-10-16 10:58:36,398 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:118] - -------------------------------------------------
discovery 2022-10-16 10:58:36,399 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:120] - 【模拟场景2】第1次蓝绿灰度发布场景，启动兜底策略...
discovery 2022-10-16 10:58:36,401 INFO [main] c.n.d.g.t.DiscoveryGuideTestStrategy [DiscoveryGuideTestStrategy.java:39] - 输入规则策略: 
service:
  - discovery-guide-service-a
  - discovery-guide-service-b
discovery 2022-10-16 10:58:38,533 INFO [main] c.n.d.g.t.DiscoveryGuideTestStrategy [DiscoveryGuideTestStrategy.java:44] - 输出规则策略 : 
<?xml version="1.0" encoding="UTF-8"?>
<rule>
    <strategy>
        <version>{"discovery-guide-service-a":"1.0","discovery-guide-service-b":"1.0"}</version>
    </strategy>
</rule>
discovery 2022-10-16 10:58:43,540 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:129] - 【模拟场景2】兜底策略，测试网关 -> 服务A -> 服务B全链路调用...
discovery 2022-10-16 10:58:43,592 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:81] - 调用结果 1 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-4973-719-106][T=service][P=Nacos][H=192.168.31.237:3001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=88f4f5ee9b983463][SID=f1bb36a29e0f8938] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-7347-087-503][T=service][P=Nacos][H=192.168.31.237:4001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=88f4f5ee9b983463][SID=d187ffd747c84a24]
discovery 2022-10-16 10:58:43,634 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:81] - 调用结果 2 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-4973-719-106][T=service][P=Nacos][H=192.168.31.237:3001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=fde76bb7b1a3b05b][SID=f9c902f79d0627ec] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-7347-087-503][T=service][P=Nacos][H=192.168.31.237:4001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=fde76bb7b1a3b05b][SID=8c54d767dc4046ea]
discovery 2022-10-16 10:58:43,674 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:81] - 调用结果 3 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-4973-719-106][T=service][P=Nacos][H=192.168.31.237:3001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=db8f3d491af6692e][SID=d92c4b1f9f450261] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-7347-087-503][T=service][P=Nacos][H=192.168.31.237:4001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=db8f3d491af6692e][SID=188a0767dfa21ec1]
discovery 2022-10-16 10:58:43,713 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:81] - 调用结果 4 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-4973-719-106][T=service][P=Nacos][H=192.168.31.237:3001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=8c19b900b98d6200][SID=c529e80ee921ffe4] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-7347-087-503][T=service][P=Nacos][H=192.168.31.237:4001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=8c19b900b98d6200][SID=20978ff9e440672c]
discovery 2022-10-16 10:58:43,714 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:134] - 【模拟场景2】* 测试通过...
discovery 2022-10-16 10:58:43,721 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:138] - -------------------------------------------------
discovery 2022-10-16 10:58:43,722 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:140] - 【模拟场景3】第1次蓝绿灰度发布场景，启动蓝绿灰度发布策略...
discovery 2022-10-16 10:58:43,723 INFO [main] c.n.d.g.t.DiscoveryGuideTestStrategy [DiscoveryGuideTestStrategy.java:39] - 输入规则策略: 
service:
  - discovery-guide-service-a
  - discovery-guide-service-b
blueGreen:
  - expression: "#H['xyz'] == '1'"
    route: green
  - expression: "#H['xyz'] == '2'"
    route: blue
gray:
  - expression: "#H['xyz'] == '3'"
    weight:
      - 90
      - 10
  - expression: "#H['xyz'] == '4'"
    weight:
      - 70
      - 30
  - weight:
      - 100
      - 0
discovery 2022-10-16 10:58:43,974 INFO [main] c.n.d.g.t.DiscoveryGuideTestStrategy [DiscoveryGuideTestStrategy.java:44] - 输出规则策略 : 
<?xml version="1.0" encoding="UTF-8"?>
<rule>
    <strategy>
        <version>{"discovery-guide-service-a":"1.0","discovery-guide-service-b":"1.0"}</version>
    </strategy>
    <strategy-release>
        <conditions type="blue-green">
            <condition id="condition-0" expression="#H['xyz'] == '1'" version-id="route-0"/>
            <condition id="condition-1" expression="#H['xyz'] == '2'" version-id="route-1"/>
        </conditions>
        <conditions type="gray">
            <condition id="condition-0" expression="#H['xyz'] == '3'" version-id="route-0=90;route-1=10"/>
            <condition id="condition-1" expression="#H['xyz'] == '4'" version-id="route-0=70;route-1=30"/>
            <condition id="condition-2" version-id="route-0=100;route-1=0"/>
        </conditions>
        <routes>
            <route id="route-0" type="version">{"discovery-guide-service-a":"1.0","discovery-guide-service-b":"1.0"}</route>
            <route id="route-1" type="version">{"discovery-guide-service-a":"1.1","discovery-guide-service-b":"1.1"}</route>
        </routes>
    </strategy-release>
</rule>
discovery 2022-10-16 10:58:48,982 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:149] - 【模拟场景3】蓝绿策略，测试网关 -> 服务A -> 服务B全链路调用，Header xyz缺失...
discovery 2022-10-16 10:58:49,208 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:125] - 调用结果 1 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-4973-719-106][T=service][P=Nacos][H=192.168.31.237:3001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=2c3ca299ac307384][SID=50bb2fd91abee698] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-7347-087-503][T=service][P=Nacos][H=192.168.31.237:4001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=2c3ca299ac307384][SID=af4d004a0df83b9]
discovery 2022-10-16 10:58:49,243 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:125] - 调用结果 2 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-4973-719-106][T=service][P=Nacos][H=192.168.31.237:3001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=ed47ba27c26f6db1][SID=426dedb029dc67cd] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-7347-087-503][T=service][P=Nacos][H=192.168.31.237:4001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=ed47ba27c26f6db1][SID=3a95c7275eec8469]
discovery 2022-10-16 10:58:49,281 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:125] - 调用结果 3 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-4973-719-106][T=service][P=Nacos][H=192.168.31.237:3001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=7d462c4ab71ebda9][SID=3befabb2c1444f2] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-7347-087-503][T=service][P=Nacos][H=192.168.31.237:4001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=7d462c4ab71ebda9][SID=889ec770d85cc2a9]
discovery 2022-10-16 10:58:49,318 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:125] - 调用结果 4 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-4973-719-106][T=service][P=Nacos][H=192.168.31.237:3001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=8ca4587be6d8d2de][SID=62df3631f2518402] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-7347-087-503][T=service][P=Nacos][H=192.168.31.237:4001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=8ca4587be6d8d2de][SID=31ca123b914dd6d]
discovery 2022-10-16 10:58:49,318 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:154] - 【模拟场景3】蓝绿策略，测试网关 -> 服务A -> 服务B全链路调用，Header xyz等于1...
discovery 2022-10-16 10:58:49,357 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:125] - 调用结果 1 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-4973-719-106][T=service][P=Nacos][H=192.168.31.237:3001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=764084d94aa68638][SID=89f054a44a66da38] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-7347-087-503][T=service][P=Nacos][H=192.168.31.237:4001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=764084d94aa68638][SID=a88714cff52c713c]
discovery 2022-10-16 10:58:49,395 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:125] - 调用结果 2 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-4973-719-106][T=service][P=Nacos][H=192.168.31.237:3001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=799f8a1c06f0878][SID=16ebfbed2c93819] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-7347-087-503][T=service][P=Nacos][H=192.168.31.237:4001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=799f8a1c06f0878][SID=af38a129bff00d1d]
discovery 2022-10-16 10:58:49,430 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:125] - 调用结果 3 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-4973-719-106][T=service][P=Nacos][H=192.168.31.237:3001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=e4d9988178d5949][SID=4a9b316a7decf591] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-7347-087-503][T=service][P=Nacos][H=192.168.31.237:4001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=e4d9988178d5949][SID=91dfe4aab2178428]
discovery 2022-10-16 10:58:49,464 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:125] - 调用结果 4 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-4973-719-106][T=service][P=Nacos][H=192.168.31.237:3001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=25fccedca529c9f2][SID=9cd350d290b5c3fe] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-7347-087-503][T=service][P=Nacos][H=192.168.31.237:4001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=25fccedca529c9f2][SID=bb90f2b17810a6d3]
discovery 2022-10-16 10:58:49,464 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:159] - 【模拟场景3】蓝绿策略，测试网关 -> 服务A -> 服务B全链路调用，Header xyz等于2...
discovery 2022-10-16 10:58:49,520 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:125] - 调用结果 1 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-3932-212-385][T=service][P=Nacos][H=192.168.31.237:3002][V=1.1][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=d1d1bf6b0c4ef1dd][SID=49cb96064c4d25fb] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-6728-492-473][T=service][P=Nacos][H=192.168.31.237:4002][V=1.1][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=d1d1bf6b0c4ef1dd][SID=92e8974c337eb582]
discovery 2022-10-16 10:58:49,567 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:125] - 调用结果 2 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-3932-212-385][T=service][P=Nacos][H=192.168.31.237:3002][V=1.1][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=eafe3b7fc19e4137][SID=b3152608616c9200] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-6728-492-473][T=service][P=Nacos][H=192.168.31.237:4002][V=1.1][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=eafe3b7fc19e4137][SID=4cd06ff4e112af69]
discovery 2022-10-16 10:58:49,617 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:125] - 调用结果 3 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-3932-212-385][T=service][P=Nacos][H=192.168.31.237:3002][V=1.1][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=c4a5d29fcc6be24e][SID=3a51e1325290448a] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-6728-492-473][T=service][P=Nacos][H=192.168.31.237:4002][V=1.1][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=c4a5d29fcc6be24e][SID=96e0e9d26114189c]
discovery 2022-10-16 10:58:49,658 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:125] - 调用结果 4 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-3932-212-385][T=service][P=Nacos][H=192.168.31.237:3002][V=1.1][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=ab1bd676f32e5e06][SID=718c5d49e324188] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-6728-492-473][T=service][P=Nacos][H=192.168.31.237:4002][V=1.1][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=ab1bd676f32e5e06][SID=de937f56796ade99]
discovery 2022-10-16 10:58:49,659 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:164] - 【模拟场景3】灰度策略，测试网关 -> 服务A -> 服务B全链路调用，Header xyz缺失...
discovery 2022-10-16 10:58:49,659 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:201] - 抽样次数=1500
discovery 2022-10-16 10:58:49,659 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:202] - 权重结果偏差值=2%
discovery 2022-10-16 10:58:49,659 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:203] - A服务期望 : 1.0版本权重=100%, 1.1版本权重=0%
discovery 2022-10-16 10:58:49,660 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:204] - B服务期望 : 1.0版本权重=100%, 1.1版本权重=0%
discovery 2022-10-16 10:59:22,623 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:235] - 调用结果 : A服务1.0版本权重=100.0%
discovery 2022-10-16 10:59:22,624 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:236] - 调用结果 : A服务1.1版本权重=0.0%
discovery 2022-10-16 10:59:22,624 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:237] - 调用结果 : B服务1.0版本权重=100.0%
discovery 2022-10-16 10:59:22,624 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:238] - 调用结果 : B服务1.1版本权重=0.0%
discovery 2022-10-16 10:59:22,624 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:169] - 【模拟场景3】灰度策略，测试网关 -> 服务A -> 服务B全链路调用，Header xyz等于3...
discovery 2022-10-16 10:59:22,625 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:201] - 抽样次数=1500
discovery 2022-10-16 10:59:22,625 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:202] - 权重结果偏差值=2%
discovery 2022-10-16 10:59:22,625 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:203] - A服务期望 : 1.0版本权重=90%, 1.1版本权重=10%
discovery 2022-10-16 10:59:22,625 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:204] - B服务期望 : 1.0版本权重=90%, 1.1版本权重=10%
discovery 2022-10-16 10:59:53,477 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:235] - 调用结果 : A服务1.0版本权重=90.2667%
discovery 2022-10-16 10:59:53,478 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:236] - 调用结果 : A服务1.1版本权重=9.7333%
discovery 2022-10-16 10:59:53,478 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:237] - 调用结果 : B服务1.0版本权重=90.2667%
discovery 2022-10-16 10:59:53,478 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:238] - 调用结果 : B服务1.1版本权重=9.7333%
discovery 2022-10-16 10:59:53,478 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:174] - 【模拟场景3】灰度策略，测试网关 -> 服务A -> 服务B全链路调用，Header xyz等于4...
discovery 2022-10-16 10:59:53,478 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:201] - 抽样次数=1500
discovery 2022-10-16 10:59:53,478 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:202] - 权重结果偏差值=2%
discovery 2022-10-16 10:59:53,478 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:203] - A服务期望 : 1.0版本权重=70%, 1.1版本权重=30%
discovery 2022-10-16 10:59:53,478 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:204] - B服务期望 : 1.0版本权重=70%, 1.1版本权重=30%
discovery 2022-10-16 11:00:27,291 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:235] - 调用结果 : A服务1.0版本权重=69.2%
discovery 2022-10-16 11:00:27,291 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:236] - 调用结果 : A服务1.1版本权重=30.8%
discovery 2022-10-16 11:00:27,292 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:237] - 调用结果 : B服务1.0版本权重=69.2%
discovery 2022-10-16 11:00:27,292 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:238] - 调用结果 : B服务1.1版本权重=30.8%
discovery 2022-10-16 11:00:27,292 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:179] - 【模拟场景3】* 测试通过...
discovery 2022-10-16 11:00:27,298 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:183] - -------------------------------------------------
discovery 2022-10-16 11:00:27,298 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:185] - 【模拟场景4】第1次蓝绿灰度发布场景，重置并停止蓝绿灰度发布策略...
discovery 2022-10-16 11:00:27,298 INFO [main] c.n.d.g.t.DiscoveryGuideTestStrategy [DiscoveryGuideTestStrategy.java:63] - 输入规则策略: 无
discovery 2022-10-16 11:00:27,354 INFO [main] c.n.d.g.t.DiscoveryGuideTestStrategy [DiscoveryGuideTestStrategy.java:68] - 输出规则策略 : 
<?xml version="1.0" encoding="UTF-8"?>
<rule>
    <strategy-release>
        <conditions type="blue-green">
            <condition id="condition-0" expression="#H['xyz'] == '1'" version-id="route-0"/>
            <condition id="condition-1" expression="#H['xyz'] == '2'" version-id="route-1"/>
        </conditions>
        <conditions type="gray">
            <condition id="condition-0" expression="#H['xyz'] == '3'" version-id="route-0=90;route-1=10"/>
            <condition id="condition-1" expression="#H['xyz'] == '4'" version-id="route-0=70;route-1=30"/>
            <condition id="condition-2" version-id="route-0=100;route-1=0"/>
        </conditions>
    </strategy-release>
</rule>
discovery 2022-10-16 11:00:32,370 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:188] - 【模拟场景4】测试网关 -> 服务A -> 服务B全链路调用...
discovery 2022-10-16 11:00:32,422 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:46] - 调用结果 1 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-3932-212-385][T=service][P=Nacos][H=192.168.31.237:3002][V=1.1][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=b91ed81e3dbd4fe2][SID=3f824d25c9e57c66] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-6728-492-473][T=service][P=Nacos][H=192.168.31.237:4002][V=1.1][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=b91ed81e3dbd4fe2][SID=eaa38eba1c333db9]
discovery 2022-10-16 11:00:32,451 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:46] - 调用结果 2 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-4973-719-106][T=service][P=Nacos][H=192.168.31.237:3001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=4324e965f144702][SID=af77d2aff1626c44] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-6728-492-473][T=service][P=Nacos][H=192.168.31.237:4002][V=1.1][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=4324e965f144702][SID=752367b4ef093b26]
discovery 2022-10-16 11:00:32,479 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:46] - 调用结果 3 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-3932-212-385][T=service][P=Nacos][H=192.168.31.237:3002][V=1.1][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=d38284cd7514b952][SID=21641e00cca6a7d9] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-7347-087-503][T=service][P=Nacos][H=192.168.31.237:4001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=d38284cd7514b952][SID=a7ca18727ddb48c]
discovery 2022-10-16 11:00:32,512 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:46] - 调用结果 4 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-4973-719-106][T=service][P=Nacos][H=192.168.31.237:3001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=46c9c3e35e816d86][SID=c496ba02744aedb7] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-7347-087-503][T=service][P=Nacos][H=192.168.31.237:4001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=46c9c3e35e816d86][SID=2bc36b7388656ed0]
discovery 2022-10-16 11:00:32,513 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:193] - 【模拟场景4】* 测试通过...
discovery 2022-10-16 11:00:32,518 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:118] - -------------------------------------------------
discovery 2022-10-16 11:00:32,518 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:120] - 【模拟场景5】第2次蓝绿灰度发布场景，启动兜底策略...
discovery 2022-10-16 11:00:32,520 INFO [main] c.n.d.g.t.DiscoveryGuideTestStrategy [DiscoveryGuideTestStrategy.java:52] - 输入规则策略: 
service:
  - discovery-guide-service-a
  - discovery-guide-service-b
discovery 2022-10-16 11:00:32,553 INFO [main] c.n.d.g.t.DiscoveryGuideTestStrategy [DiscoveryGuideTestStrategy.java:57] - 输出规则策略 : 
<?xml version="1.0" encoding="UTF-8"?>
<rule>
    <strategy>
        <version>{"discovery-guide-service-a":"1.0","discovery-guide-service-b":"1.0"}</version>
    </strategy>
    <strategy-release>
        <conditions type="blue-green">
            <condition id="condition-0" expression="#H['xyz'] == '1'" version-id="route-0"/>
            <condition id="condition-1" expression="#H['xyz'] == '2'" version-id="route-1"/>
        </conditions>
        <conditions type="gray">
            <condition id="condition-0" expression="#H['xyz'] == '3'" version-id="route-0=90;route-1=10"/>
            <condition id="condition-1" expression="#H['xyz'] == '4'" version-id="route-0=70;route-1=30"/>
            <condition id="condition-2" version-id="route-0=100;route-1=0"/>
        </conditions>
    </strategy-release>
</rule>
discovery 2022-10-16 11:00:37,570 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:129] - 【模拟场景5】兜底策略，测试网关 -> 服务A -> 服务B全链路调用...
discovery 2022-10-16 11:00:37,595 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:81] - 调用结果 1 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-4973-719-106][T=service][P=Nacos][H=192.168.31.237:3001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=2e56433bea69b452][SID=d499e697ffe86664] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-7347-087-503][T=service][P=Nacos][H=192.168.31.237:4001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=2e56433bea69b452][SID=b9a381b10e5261f9]
discovery 2022-10-16 11:00:37,617 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:81] - 调用结果 2 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-4973-719-106][T=service][P=Nacos][H=192.168.31.237:3001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=871661255f6c3c14][SID=9482d77386ac9b0f] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-7347-087-503][T=service][P=Nacos][H=192.168.31.237:4001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=871661255f6c3c14][SID=63c09ad604dbe31]
discovery 2022-10-16 11:00:37,640 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:81] - 调用结果 3 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-4973-719-106][T=service][P=Nacos][H=192.168.31.237:3001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=8ab399d12e84c088][SID=3614422c5e570aae] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-7347-087-503][T=service][P=Nacos][H=192.168.31.237:4001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=8ab399d12e84c088][SID=3c9d81b7077ec676]
discovery 2022-10-16 11:00:37,661 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:81] - 调用结果 4 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-4973-719-106][T=service][P=Nacos][H=192.168.31.237:3001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=7c0df14350596054][SID=28b6ba8753444f18] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-7347-087-503][T=service][P=Nacos][H=192.168.31.237:4001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=7c0df14350596054][SID=18e5b0482bd8d09a]
discovery 2022-10-16 11:00:37,662 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:134] - 【模拟场景5】* 测试通过...
discovery 2022-10-16 11:00:37,666 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:138] - -------------------------------------------------
discovery 2022-10-16 11:00:37,667 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:140] - 【模拟场景6】第2次蓝绿灰度发布场景，启动蓝绿灰度发布策略...
discovery 2022-10-16 11:00:37,668 INFO [main] c.n.d.g.t.DiscoveryGuideTestStrategy [DiscoveryGuideTestStrategy.java:52] - 输入规则策略: 
service:
  - discovery-guide-service-a
  - discovery-guide-service-b
condition: true
discovery 2022-10-16 11:00:37,722 INFO [main] c.n.d.g.t.DiscoveryGuideTestStrategy [DiscoveryGuideTestStrategy.java:57] - 输出规则策略 : 
<?xml version="1.0" encoding="UTF-8"?>
<rule>
    <strategy>
        <version>{"discovery-guide-service-a":"1.0","discovery-guide-service-b":"1.0"}</version>
    </strategy>
    <strategy-release>
        <conditions type="blue-green">
            <condition id="condition-0" expression="#H['xyz'] == '1'" version-id="route-0"/>
            <condition id="condition-1" expression="#H['xyz'] == '2'" version-id="route-1"/>
        </conditions>
        <conditions type="gray">
            <condition id="condition-0" expression="#H['xyz'] == '3'" version-id="route-0=90;route-1=10"/>
            <condition id="condition-1" expression="#H['xyz'] == '4'" version-id="route-0=70;route-1=30"/>
            <condition id="condition-2" version-id="route-0=100;route-1=0"/>
        </conditions>
        <routes>
            <route id="route-0" type="version">{"discovery-guide-service-a":"1.0","discovery-guide-service-b":"1.0"}</route>
            <route id="route-1" type="version">{"discovery-guide-service-a":"1.1","discovery-guide-service-b":"1.1"}</route>
        </routes>
    </strategy-release>
</rule>
discovery 2022-10-16 11:00:42,731 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:149] - 【模拟场景6】蓝绿策略，测试网关 -> 服务A -> 服务B全链路调用，Header xyz缺失...
discovery 2022-10-16 11:00:42,755 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:125] - 调用结果 1 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-4973-719-106][T=service][P=Nacos][H=192.168.31.237:3001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=1a8b32bedf592180][SID=b9e59c1e7f5d01a6] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-7347-087-503][T=service][P=Nacos][H=192.168.31.237:4001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=1a8b32bedf592180][SID=3a617103ae322217]
discovery 2022-10-16 11:00:42,777 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:125] - 调用结果 2 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-4973-719-106][T=service][P=Nacos][H=192.168.31.237:3001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=771fecebebf58c2a][SID=33a994d92c979f07] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-7347-087-503][T=service][P=Nacos][H=192.168.31.237:4001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=771fecebebf58c2a][SID=e635532544786441]
discovery 2022-10-16 11:00:42,804 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:125] - 调用结果 3 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-4973-719-106][T=service][P=Nacos][H=192.168.31.237:3001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=820af402c2af970c][SID=46961795c33686fb] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-7347-087-503][T=service][P=Nacos][H=192.168.31.237:4001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=820af402c2af970c][SID=9c87e3bc5177770a]
discovery 2022-10-16 11:00:42,826 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:125] - 调用结果 4 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-4973-719-106][T=service][P=Nacos][H=192.168.31.237:3001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=6f3f000771c0f272][SID=4afac37fc67df13b] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-7347-087-503][T=service][P=Nacos][H=192.168.31.237:4001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=6f3f000771c0f272][SID=7a938cdcfe029ede]
discovery 2022-10-16 11:00:42,826 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:154] - 【模拟场景6】蓝绿策略，测试网关 -> 服务A -> 服务B全链路调用，Header xyz等于1...
discovery 2022-10-16 11:00:42,849 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:125] - 调用结果 1 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-4973-719-106][T=service][P=Nacos][H=192.168.31.237:3001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=f0388b15a96b79ed][SID=89288c0dd09d69eb] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-7347-087-503][T=service][P=Nacos][H=192.168.31.237:4001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=f0388b15a96b79ed][SID=f7502ec67ae3248d]
discovery 2022-10-16 11:00:42,873 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:125] - 调用结果 2 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-4973-719-106][T=service][P=Nacos][H=192.168.31.237:3001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=9a696153dd0b26cd][SID=beaf5f7ea3819c8a] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-7347-087-503][T=service][P=Nacos][H=192.168.31.237:4001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=9a696153dd0b26cd][SID=fbff1dc463ad36b8]
discovery 2022-10-16 11:00:42,896 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:125] - 调用结果 3 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-4973-719-106][T=service][P=Nacos][H=192.168.31.237:3001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=eb2ccc1a76cab84e][SID=f07d20c453469488] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-7347-087-503][T=service][P=Nacos][H=192.168.31.237:4001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=eb2ccc1a76cab84e][SID=449713fe1c6fe8d7]
discovery 2022-10-16 11:00:42,918 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:125] - 调用结果 4 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-4973-719-106][T=service][P=Nacos][H=192.168.31.237:3001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=3acbba39ca254612][SID=ef1a8efd9d78e614] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-7347-087-503][T=service][P=Nacos][H=192.168.31.237:4001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=3acbba39ca254612][SID=ab271eab1246f926]
discovery 2022-10-16 11:00:42,918 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:159] - 【模拟场景6】蓝绿策略，测试网关 -> 服务A -> 服务B全链路调用，Header xyz等于2...
discovery 2022-10-16 11:00:42,942 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:125] - 调用结果 1 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-3932-212-385][T=service][P=Nacos][H=192.168.31.237:3002][V=1.1][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=160138831bb46381][SID=d6fff289264a9a1a] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-6728-492-473][T=service][P=Nacos][H=192.168.31.237:4002][V=1.1][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=160138831bb46381][SID=111fa088e7aa245]
discovery 2022-10-16 11:00:42,965 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:125] - 调用结果 2 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-3932-212-385][T=service][P=Nacos][H=192.168.31.237:3002][V=1.1][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=46d789226cb3e1c7][SID=a216eaf6654f2ed9] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-6728-492-473][T=service][P=Nacos][H=192.168.31.237:4002][V=1.1][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=46d789226cb3e1c7][SID=cd79aa0c5149a7eb]
discovery 2022-10-16 11:00:42,989 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:125] - 调用结果 3 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-3932-212-385][T=service][P=Nacos][H=192.168.31.237:3002][V=1.1][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=a0da6da50b4d232][SID=bffa33b5f9e3849f] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-6728-492-473][T=service][P=Nacos][H=192.168.31.237:4002][V=1.1][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=a0da6da50b4d232][SID=1eb75e8686dc7d15]
discovery 2022-10-16 11:00:43,013 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:125] - 调用结果 4 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-3932-212-385][T=service][P=Nacos][H=192.168.31.237:3002][V=1.1][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=4ad43b6ab590ccf3][SID=4cefd0c89b753320] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-6728-492-473][T=service][P=Nacos][H=192.168.31.237:4002][V=1.1][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=4ad43b6ab590ccf3][SID=9678f59ae7743004]
discovery 2022-10-16 11:00:43,013 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:164] - 【模拟场景6】灰度策略，测试网关 -> 服务A -> 服务B全链路调用，Header xyz缺失...
discovery 2022-10-16 11:00:43,013 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:201] - 抽样次数=1500
discovery 2022-10-16 11:00:43,013 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:202] - 权重结果偏差值=2%
discovery 2022-10-16 11:00:43,013 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:203] - A服务期望 : 1.0版本权重=100%, 1.1版本权重=0%
discovery 2022-10-16 11:00:43,014 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:204] - B服务期望 : 1.0版本权重=100%, 1.1版本权重=0%
discovery 2022-10-16 11:01:16,965 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:235] - 调用结果 : A服务1.0版本权重=100.0%
discovery 2022-10-16 11:01:16,965 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:236] - 调用结果 : A服务1.1版本权重=0.0%
discovery 2022-10-16 11:01:16,965 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:237] - 调用结果 : B服务1.0版本权重=100.0%
discovery 2022-10-16 11:01:16,966 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:238] - 调用结果 : B服务1.1版本权重=0.0%
discovery 2022-10-16 11:01:16,966 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:169] - 【模拟场景6】灰度策略，测试网关 -> 服务A -> 服务B全链路调用，Header xyz等于3...
discovery 2022-10-16 11:01:16,966 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:201] - 抽样次数=1500
discovery 2022-10-16 11:01:16,966 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:202] - 权重结果偏差值=2%
discovery 2022-10-16 11:01:16,966 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:203] - A服务期望 : 1.0版本权重=90%, 1.1版本权重=10%
discovery 2022-10-16 11:01:16,966 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:204] - B服务期望 : 1.0版本权重=90%, 1.1版本权重=10%
discovery 2022-10-16 11:01:47,634 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:235] - 调用结果 : A服务1.0版本权重=89.4%
discovery 2022-10-16 11:01:47,635 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:236] - 调用结果 : A服务1.1版本权重=10.6%
discovery 2022-10-16 11:01:47,635 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:237] - 调用结果 : B服务1.0版本权重=89.4%
discovery 2022-10-16 11:01:47,635 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:238] - 调用结果 : B服务1.1版本权重=10.6%
discovery 2022-10-16 11:01:47,635 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:174] - 【模拟场景6】灰度策略，测试网关 -> 服务A -> 服务B全链路调用，Header xyz等于4...
discovery 2022-10-16 11:01:47,635 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:201] - 抽样次数=1500
discovery 2022-10-16 11:01:47,635 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:202] - 权重结果偏差值=2%
discovery 2022-10-16 11:01:47,635 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:203] - A服务期望 : 1.0版本权重=70%, 1.1版本权重=30%
discovery 2022-10-16 11:01:47,636 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:204] - B服务期望 : 1.0版本权重=70%, 1.1版本权重=30%
discovery 2022-10-16 11:02:15,958 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:235] - 调用结果 : A服务1.0版本权重=70.0667%
discovery 2022-10-16 11:02:15,958 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:236] - 调用结果 : A服务1.1版本权重=29.9333%
discovery 2022-10-16 11:02:15,958 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:237] - 调用结果 : B服务1.0版本权重=70.0667%
discovery 2022-10-16 11:02:15,959 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:238] - 调用结果 : B服务1.1版本权重=29.9333%
discovery 2022-10-16 11:02:15,959 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:179] - 【模拟场景6】* 测试通过...
discovery 2022-10-16 11:02:15,964 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:183] - -------------------------------------------------
discovery 2022-10-16 11:02:15,964 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:185] - 【模拟场景7】第2次蓝绿灰度发布场景，重置并停止蓝绿灰度发布策略...
discovery 2022-10-16 11:02:15,964 INFO [main] c.n.d.g.t.DiscoveryGuideTestStrategy [DiscoveryGuideTestStrategy.java:63] - 输入规则策略: 无
discovery 2022-10-16 11:02:16,064 INFO [main] c.n.d.g.t.DiscoveryGuideTestStrategy [DiscoveryGuideTestStrategy.java:68] - 输出规则策略 : 
<?xml version="1.0" encoding="UTF-8"?>
<rule>
    <strategy-release>
        <conditions type="blue-green">
            <condition id="condition-0" expression="#H['xyz'] == '1'" version-id="route-0"/>
            <condition id="condition-1" expression="#H['xyz'] == '2'" version-id="route-1"/>
        </conditions>
        <conditions type="gray">
            <condition id="condition-0" expression="#H['xyz'] == '3'" version-id="route-0=90;route-1=10"/>
            <condition id="condition-1" expression="#H['xyz'] == '4'" version-id="route-0=70;route-1=30"/>
            <condition id="condition-2" version-id="route-0=100;route-1=0"/>
        </conditions>
    </strategy-release>
</rule>
discovery 2022-10-16 11:02:21,070 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:188] - 【模拟场景7】测试网关 -> 服务A -> 服务B全链路调用...
discovery 2022-10-16 11:02:21,116 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:46] - 调用结果 1 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-3932-212-385][T=service][P=Nacos][H=192.168.31.237:3002][V=1.1][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=16bbc63b19fd2fb8][SID=2ecd0b13b937be11] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-6728-492-473][T=service][P=Nacos][H=192.168.31.237:4002][V=1.1][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=16bbc63b19fd2fb8][SID=89dfe729f546d50b]
discovery 2022-10-16 11:02:21,139 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:46] - 调用结果 2 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-4973-719-106][T=service][P=Nacos][H=192.168.31.237:3001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=15ea712eca9f7f8a][SID=61a3f41b1ff9b349] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-6728-492-473][T=service][P=Nacos][H=192.168.31.237:4002][V=1.1][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=15ea712eca9f7f8a][SID=8b9a6b019d7d5b39]
discovery 2022-10-16 11:02:21,160 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:46] - 调用结果 3 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-3932-212-385][T=service][P=Nacos][H=192.168.31.237:3002][V=1.1][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=8041fa2a186956e0][SID=b66311ad3bff1c03] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-7347-087-503][T=service][P=Nacos][H=192.168.31.237:4001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=8041fa2a186956e0][SID=3a24feae9d561ee6]
discovery 2022-10-16 11:02:21,180 INFO [main] c.n.d.g.t.DiscoveryGuideTestCases [DiscoveryGuideTestCases.java:46] - 调用结果 4 : gateway -> [ID=discovery-guide-service-a][UID=20221016-092546-425-4973-719-106][T=service][P=Nacos][H=192.168.31.237:3001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=bcd7e2980e1f5368][SID=a568ce2ed4a48cc1] -> [ID=discovery-guide-service-b][UID=20221016-092546-425-7347-087-503][T=service][P=Nacos][H=192.168.31.237:4001][V=1.0][R=default][E=default][Z=default][G=discovery-guide-group][A=false][TID=bcd7e2980e1f5368][SID=b041792cf842e3bf]
discovery 2022-10-16 11:02:21,180 INFO [main] c.n.d.g.t.DiscoveryGuideSimulator [DiscoveryGuideSimulator.java:193] - 【模拟场景7】* 测试通过...
```

上面提到的步骤，请参考
- Github Wiki ：[如何使用DevOps运维平台对接的公共接口 - 策略接口](https://github.com/Nepxion/Discovery/wiki/如何使用DevOps运维平台对接的公共接口#策略接口)
- Gitee Wiki ：[如何使用DevOps运维平台对接的公共接口 - 策略接口](https://gitee.com/nepxion/Discovery/wikis/pages?sort_id=6428158&doc_id=1124387#策略接口)

## 对接DevOps运维平台公共接口
- Github Wiki ：[如何使用DevOps运维平台对接的公共接口](https://github.com/Nepxion/Discovery/wiki/如何使用DevOps运维平台对接的公共接口)
- Gitee Wiki ：[如何使用DevOps运维平台对接的公共接口](https://gitee.com/nepxion/Discovery/wikis/pages?sort_id=6428158&doc_id=1124387)

<br><br><br>
<p>2017-2050 &copy;<a href="http://www.nepxion.com" tppabs="#">Nepxion Studio</a> Apache License</p>

<a href="https://github.com/Nepxion" tppabs="#" target="_blank"><img width="25" height="25" src="http://nepxion.gitee.io/discovery/docs/icon-doc/github.png"></a>&nbsp;  <a href="https://gitee.com/Nepxion" tppabs="#" target="_blank"><img width="25" height="25" src="http://nepxion.gitee.io/discovery/docs/icon-doc/gitee.png"></a>&nbsp;  <a href="https://search.maven.org/search?q=g:com.nepxion" tppabs="#" target="_blank"><img width="25" height="25" src="http://nepxion.gitee.io/discovery/docs/icon-doc/maven.png"></a>&nbsp;  <a href="http://nepxion.gitee.io/discovery/docs/contact-doc/wechat.jpg" tppabs="#" target="_blank"><img width="25" height="25" src="http://nepxion.gitee.io/discovery/docs/icon-doc/wechat.png"></a>&nbsp;  <a href="http://nepxion.gitee.io/discovery/docs/contact-doc/dingding.jpg" tppabs="#" target="_blank"><img width="25" height="25" src="http://nepxion.gitee.io/discovery/docs/icon-doc/dingding.png"></a>&nbsp;  <a href="http://nepxion.gitee.io/discovery/docs/contact-doc/gongzhonghao.jpg" tppabs="#" target="_blank"><img width="25" height="25" src="http://nepxion.gitee.io/discovery/docs/icon-doc/gongzhonghao.png"></a>&nbsp;  <a href="mailto:1394997@qq.com" tppabs="#"><img width="25" height="25" src="http://nepxion.gitee.io/discovery/docs/icon-doc/email.png"></a>

![Total visits](https://visitor-badge.laobi.icu/badge?page_id=Nepxion&title=total%20visits)