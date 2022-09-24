![](http://nepxion.gitee.io/discovery/docs/icon-doc/information.png) 本文档只适用于Discovery 6.16.3及以上版本的集成方式

# 对接DevOps运维平台架构方案
![](http://nepxion.gitee.io/discovery/docs/icon-doc/information_message.png) 架构

① 控制台需要连接注册中心和配置中心

② 控制台建议实现高可用架构，控制台前面部署API网关和运维平台对接

![](http://nepxion.gitee.io/discovery/docs/icon-doc/information_message.png) 方案

① 运维平台调用控制台的Open API，控制台进行链路智能编排

② 控制台把最终蓝绿灰度规则策略推送到配置中心

![](http://nepxion.gitee.io/discovery/docs/discovery-doc/ConsoleArchitecture.jpg)

# 对接DevOps运维平台最佳实践
> 最佳实践采用举例说明，使用者需要依据实际情况来确认版本号、业务参数名和值等

生产环境上，全链路调用路径，如下
```
API网关 -> 服务A -> 服务B
```
2021年6月1日，运维平台已经上线了服务A和服务B各1个实例，进行如下染色

① 它们的组通过`流量染色`步骤，都赋予为`nepxion`（如果整个企业只有一个网关，可以不设置组，缺省为`default`）

② 它们的版本号通过`流量染色`步骤，都赋予为`20210601-0001`

![](http://nepxion.gitee.io/discovery/docs/icon-doc/information_message.png) 启动故障转移（可选）

在新版本服务上线之前，通过`故障转移`步骤实施，启动故障转移功能

![](http://nepxion.gitee.io/discovery/docs/icon-doc/information_message.png) 启动蓝绿灰度兜底策略

在API网关上，通过`蓝绿灰度发布`步骤，配置蓝绿灰度发布兜底规则策略，避免流量进入新服务实例

以Nacos和Apollo配置中心为例，举例配置方式。下同

① Nacos配置中心Group为`nepxion`或者`default`，Data Id为`API网关的服务名`

② Apollo配置中心Key为`API网关的服务名-nepxion`或者`API网关的服务名-default`

![](http://nepxion.gitee.io/discovery/docs/icon-doc/information_message.png) 上线新服务

2021年7月1日，运维平台上线新的服务A和服务B各1个实例，进行如下染色，两个新服务实例都启动成功

① 它们的组通过`流量染色`步骤，都赋予为`nepxion`（如果整个企业只有一个网关，可以不设置组，缺省为`default`）

② 它们的版本号通过`流量染色`步骤，都赋予为`20210701-0001`

![](http://nepxion.gitee.io/discovery/docs/icon-doc/information_message.png) 启动蓝绿灰度发布

在API网关上，通过`蓝绿灰度发布`步骤，配置蓝绿灰度发布规则策略

通过在调用API网关的URL上增加基于`Header/Parameter/Cookie`的业务参数`xyz`

① 蓝绿发布
- `xyz`为`1`，切换到蓝路由（旧版本链路）
- `xyz`为`2`，切换到绿路由（新版本链路）
- `xyz`缺失，切换到兜底路由（旧版本链路）

② 灰度发布
- `xyz`为`3`，稳定路由（旧版本链路）和灰度路由（新版本链路）的流量配比是90:10
- `xyz`为`4`，稳定路由（旧版本链路）和灰度路由（新版本链路）的流量配比是70:30
- `xyz`缺失，稳定路由（旧版本链路）和灰度路由（新版本链路）的流量配比是100:0，即流量不会进行新版本服务的链路

蓝绿灰度执行结果处理
- 蓝绿灰度发布成功，新版本实例测试通过，流量全部切到新版本实例，下线老版本服务实例
- 蓝绿灰度发布失败，新版本实例测试失败，流量全部切到旧版本实例，下线新版本服务实例，待问题解决后重新上线新服务

![](http://nepxion.gitee.io/discovery/docs/icon-doc/information_message.png) 启动无损下线（可选）

在旧版本服务实例下线之前，在API网关上，执行`无损下线`的`添加黑名单`步骤，保证流量不会进入要下线的老版本实例

![](http://nepxion.gitee.io/discovery/docs/icon-doc/information_message.png) 下线旧服务

运维平台停止旧版本的服务实例

![](http://nepxion.gitee.io/discovery/docs/icon-doc/information_message.png) 停止无损下线（可选）

等待一段时间后，待旧服务实例彻底下线，在API网关上，执行`无损下线`的`清除黑名单`步骤

![](http://nepxion.gitee.io/discovery/docs/icon-doc/information_message.png) 停止蓝绿灰度发布

在API网关上，通过`蓝绿灰度发布`步骤，清空蓝绿灰度发布规则策略

整个流程过程，示意如下，`故障转移`和`无损下线`步骤可以省略

![](http://nepxion.gitee.io/discovery/docs/discovery-doc/DevOps.jpg)

# 对接DevOps运维平台步骤详解
![](http://nepxion.gitee.io/discovery/docs/icon-doc/information_message.png) 流量染色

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

![](http://nepxion.gitee.io/discovery/docs/icon-doc/information_message.png) 故障转移

在网关和服务上开启如下开关
```
# 启动和关闭版本故障转移。缺失则默认为false
spring.application.strategy.version.failover.enabled=true
```

运维平台对接`Nepxion Discovery Console`平台，在网关上实施故障转移配置

① 创建故障转移规则策略，统一调用`Nepxion Discovery Console`平台的FailoverEndpoint如下API
```java
/**
  * 局部网关订阅方式，创建故障转移规则策略
  * @param group 订阅的组名
  * @param gatewayId 订阅的网关名
  * @param failoverType 故障转移的七种类型
  * @param failoverType 故障转移值
  * @return Xml格式的规则策略
*/
String createFailover(String group, String gatewayId, FailoverType failoverType, String failoverValue);
```

② 清除故障转移规则策略，统一调用`Nepxion Discovery Console`平台的FailoverEndpoint如下API
```java
/**
  * 局部网关订阅方式，清除故障转移规则策略
  * @param group 订阅的组名
  * @param gatewayId 订阅的网关名
  * @param failoverType 故障转移的七种类型
  * @return Xml格式的规则策略
*/
String clearFailover(String group, String gatewayId, FailoverType failoverType);
```

③ 查询故障转移规则策略，统一调用`Nepxion Discovery Console`平台的FailoverEndpoint如下API

查询配置中心的Xml格式的规则策略
```java
/**
  * 查询规则策略
  * @param group 订阅的组名
  * @param serviceId 订阅的服务名
  * @return Xml格式的规则策略
*/
String getRemoteConfig(String group, String serviceId) throws Exception;
```

把Xml格式的规则策略，转化成RuleEntity对象的Json格式
```java
/**
  * 查询规则策略
  * @param group 订阅的组名
  * @param serviceId 订阅的服务名
  * @return Xml格式的规则策略
*/
RuleEntity parse(String config);
```

- 获取故障转移规则策略
```java
StrategyFailoverEntity strategyFailoverEntity = ruleEntity.getStrategyBlacklistEntity();
// 版本偏好
String versionPreferValue = strategyFailoverEntity.getVersionPreferValue();
// 版本故障转移
String versionFailoverValue = strategyFailoverEntity.getVersionFailoverValue();
// 区域调试转移
String regionTransferValue = strategyFailoverEntity.getRegionTransferValue();
// 区域故障转移
String regionFailoverValue = strategyFailoverEntity.getRegionFailoverValue();
// 环境故障转移
String environmentFailoverValue = strategyFailoverEntity.getEnvironmentFailoverValue();
// 可用区故障转移
String zoneFailoverValue = strategyFailoverEntity.getZoneFailoverValue();
// IP地址和端口故障转移
String addressFailoverValue = strategyFailoverEntity.getAddressFailoverValue();
```

![](http://nepxion.gitee.io/discovery/docs/icon-doc/information_message.png) 蓝绿灰度发布

运维平台对接`Nepxion Discovery Console`平台，通过链路在后台智能编排的方式，在网关上实施蓝绿灰度发布

① 创建兜底、蓝绿、灰度规则策略，统一调用`Nepxion Discovery Console`平台的StrategyEndpoint如下API
```java
/**
  * 局部网关订阅方式，创建兜底、蓝绿、灰度规则策略
  * @param group 订阅的组名
  * @param gatewayId 订阅的网关名
  * @param conditionStrategy 蓝绿灰度策略对象
  * @return Xml格式的规则策略
*/
String createVersionRelease(String group, String gatewayId, ConditionStrategy conditionStrategy);
```
`ConditionStrategy`的Json数据结构

- 兜底规则策略
```
{
  "service": ["a", "b"]
}
```
- 蓝绿规则策略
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
- 灰度规则策略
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
- 混合蓝绿灰度+内置Header规则策略
```
{
  "service": ["a", "b"],
  "blueGreen": [
    {
      "expression": "#H['xyz'] == '1'",
      // 绿（旧版本）路由链路
      "route": "green"
    }, 
    {
      "expression": "#H['xyz'] == '2'",
      // 蓝（新版本）路由链路
      "route": "blue"
    }
  ],
  "gray": [
    {
      "expression": "#H['xyz'] == '3'",
      // 稳定（旧版本）路由链路权重，灰度（新版本）路由链路权重
      "weight": [10, 90]
    },
    {
      "expression": "#H['xyz'] == '4'",
      "weight": [40, 60]
    },
    {
      "weight": [0, 100]
    }
  ],
  "header": {"xyz": "1"}
}
```

② 验证兜底、蓝绿、灰度规则策略，统一调用`Nepxion Discovery Console`平台的StrategyEndpoint如下API

如果用户对输入的Json准确性无法判断，可以通过调用该API观察最终Xml结果
```java
/**
  * 局部网关订阅方式，清除兜底、蓝绿、灰度规则策略
  * @param conditionStrategy 蓝绿灰度策略对象
  * @return Xml格式的规则策略
*/
String parseVersionRelease(ConditionStrategy conditionStrategy);
```

③ 清除兜底、蓝绿、灰度规则策略，统一调用`Nepxion Discovery Console`平台的StrategyEndpoint如下API
```java
/**
  * 局部网关订阅方式，清除兜底、蓝绿、灰度规则策略
  * @param group 订阅的组名
  * @param gatewayId 订阅的网关名
  * @return Xml格式的规则策略
*/
String clearRelease(String group, String gatewayId);
```

④ 查询兜底、蓝绿、灰度规则策略，统一调用`Nepxion Discovery Console`平台的ConfigEndpoint如下API

- 查询规则策略

查询配置中心的Xml格式的规则策略
```java
/**
  * 查询规则策略
  * @param group 订阅的组名
  * @param serviceId 订阅的服务名
  * @return Xml格式的规则策略
*/
String getRemoteConfig(String group, String serviceId) throws Exception;
```

把Xml格式的规则策略，转化成RuleEntity对象的Json格式
```java
/**
  * 查询规则策略
  * @param group 订阅的组名
  * @param serviceId 订阅的服务名
  * @return Xml格式的规则策略
*/
RuleEntity parse(String config);
```

- 获取兜底规则策略
```java
StrategyEntity strategyEntity = ruleEntity.StrategyEntity();
// 兜底路由
String versionValue = strategyEntity.getVersionValue();
```

- 获取蓝绿灰度规则策略
```java
StrategyReleaseEntity strategyReleaseEntity = ruleEntity.getStrategyReleaseEntity();
// 蓝绿条件列表
List<StrategyConditionBlueGreenEntity> strategyConditionBlueGreenEntityList = strategyReleaseEntity.getStrategyConditionBlueGreenEntityList();
// 灰度条件列表
List<StrategyConditionGrayEntity> strategyConditionGrayEntityList = strategyReleaseEntity.getStrategyConditionGrayEntityList();
// 路由列表
List<StrategyRouteEntity> strategyRouteEntityList = strategyReleaseEntity.getStrategyRouteEntityList();
// 内置Header
StrategyHeaderEntity strategyHeaderEntity = strategyReleaseEntity.getStrategyHeaderEntity();
```

![](http://nepxion.gitee.io/discovery/docs/icon-doc/information_message.png) 无损下线

运维平台通对接`Nepxion Discovery Console`平台，在服务实例实施下线的时候，为达到无损下线的目的，通过`Nepxion Discovery Console`的相关API写入下线实例黑名单的Xml，在下线一段后，再清除相关的黑名单

① 运维平台下线某个服务实例之前，调用`Nepxion Discovery Console`平台的BlacklistEndpoint如下API，把需要下线的服务实例根据IP地址和端口添加进黑名单，返回全局唯一的该服务实例的UUId，即可实现实时无损下线
```java
/**
  * 局部网关订阅方式，根据服务实例IP地址和端口，添加下线的服务实例UUId到黑名单
  * @param group 订阅的组名
  * @param gatewayId 订阅的网关名
  * @param serviceId 待下线实例的服务名
  * @param host 待下线实例的IP地址
  * @param port 待下线实例的端口
  * @return 待下线实例的UUId
*/
String addBlacklist(String group, String gatewayId, String serviceId, String host, int port);
```
也可以通过通配方式，把批量需要下线的服务实例根据日期或者时间通配符方式加入黑名单。例如：
- A服务有两个实例，实例1的UUId为`20220920-113301-033-4289-533-056`，实例2的UUId为`20220920-113259-190-5762-550-884`，代表它们同一天`2022年09月20日`上线
- 通过`20220920*`通配符的方式，表示屏蔽`2022年09月20日`上线的指定服务的所有实例，如果希望更精确，`20220920-11*`，表示屏蔽`2022年09月20日11点`上线的指定服务的所有实例

```java
/**
  * 局部网关订阅方式，根据服务实例IP地址和端口，添加下线的服务实例UUId到黑名单
  * @param group 订阅的组名
  * @param gatewayId 订阅的网关名
  * @param serviceId 待下线实例的服务名
  * @param serviceUUId 待下线实例的UUId，支持通配符
  * @return 待下线实例的UUId
*/
String addBlacklist(String group, String gatewayId, String serviceId, String serviceUUId);
```

② 运维平台每添加一个黑名单后，把返回的服务实例的UUId存储下来（推荐用高可用方案来存储）

③ 运维平台下线某个服务实例一段时间之后（大于负载均衡`3`个时钟周期，推荐`5`分钟），调用`Nepxion Discovery Console`平台的BlacklistEndpoint如下API，从黑名单清除所有过期的服务实例
```java
/**
  * 局部网关订阅方式，从黑名单清除所有过期的服务实例
  * @param group 订阅的组名
  * @param gatewayId 订阅的网关名
  * @return 操作成功或者失败
*/
boolean clearBlacklist(String group, String gatewayId);
```
需要注意，UUId全局唯一，同样的服务实例重启注册后，UUId会重新产生，不会重复，但追加过多的UUId，虽然不会影响功能，但UUId堆积过多，使规则文本变得臃肿，可能会影响配置订阅的响应效率

④ 查询黑名单规则策略

- 查询规则策略

查询配置中心的Xml格式的规则策略
```java
/**
  * 查询规则策略
  * @param group 订阅的组名
  * @param serviceId 订阅的服务名
  * @return Xml格式的规则策略
*/
String getRemoteConfig(String group, String serviceId) throws Exception;
```

把Xml格式的规则策略，转化成RuleEntity对象的Json格式
```java
/**
  * 查询规则策略
  * @param group 订阅的组名
  * @param serviceId 订阅的服务名
  * @return Xml格式的规则策略
*/
RuleEntity parse(String config);
```

- 获取黑名单规则策略
```java
StrategyBlacklistEntity strategyBlacklistEntity = ruleEntity.getStrategyBlacklistEntity();
// Id黑名单
String idValue = strategyBlacklistEntity.getIdValue();
// IP地址和端口黑名单
String addressValue = strategyBlacklistEntity.getAddressValue();
```

![](http://nepxion.gitee.io/discovery/docs/icon-doc/information_message.png) 对接Open API

① 配置操作Config Endpoint

| 操作 | 路径 | 参数 | 方式 |
| --- | --- | --- | --- |
| 更新规则配置 | `http://`[控制台IP:PORT]/remote/update/{group}/{serviceId}/xml | 规则配置内容 | POST |
| 清除规则配置 | `http://`[控制台IP:PORT]/remote/clear/{group}/{serviceId} | 无 | POST |
| 查看规则配置 | `http://`[控制台IP:PORT]/remote/view/{group}/{serviceId} | 无 | GET |
| 解析规则配置内容成对象 | `http://`[控制台IP:PORT]/parse | Xml内容 | POST |
| 反解析规则配置对象成内容| `http://`[控制台IP:PORT]/deparse | RuleEntity | POST |

② 服务操作Service Endpoint

| 操作 | 路径 | 参数 | 方式 |
| --- | --- | --- | --- |
| 获取服务组名列表 | `http://`[控制台IP:PORT]/groups | 无 | GET |
| 根据服务名获取组名 | `http://`[控制台IP:PORT]/group/{serviceId} | 无 | GET |
| 获取服务名列表 | `http://`[控制台IP:PORT]/services | 无 | GET |
| 根据类型（网关/服务）获取服务名列表 | `http://`[控制台IP:PORT]/service-list | service或者gateway | POST |
| 获取网关名列表 | `http://`[控制台IP:PORT]/gateways | 无 | GET |
| 根据服务名获取实例列表 | `http://`[控制台IP:PORT]/instance-list/{serviceId}| 无 | GET |
| 根据组名列表获取服务名->实例列表结构的Map | `http://`[控制台IP:PORT]/instance-map | 组名列表 | POST |

③ 故障转移操作Rest Endpoint

| 操作 | 路径 | 参数 | 方式 |
| --- | --- | --- | --- |
| 全局方式，创建故障转移 | `http://`[控制台IP:PORT]/failover/create-failover/{group}/{failoverType} | 故障转移值 | POST |
| 全局方式，清除故障转移 | `http://`[控制台IP:PORT]/failover/clear-failover/{group}/{failoverType} | 无 | POST |
| 局部方式，创建故障转移 | `http://`[控制台IP:PORT]/failover/create-failover/{group}/{gatewayId}/{failoverType} | 故障转移值 | POST |
| 局部方式，清除故障转移 | `http://`[控制台IP:PORT]/failover/clear-failover/{group}/{gatewayId}/{failoverType} | 无 | POST |

<br><br><br>
<p>2017-2050 &copy;<a href="http://www.nepxion.com" tppabs="#">Nepxion Studio</a> Apache License</p>

<a href="https://github.com/Nepxion" tppabs="#" target="_blank"><img width="25" height="25" src="http://nepxion.gitee.io/discovery/docs/icon-doc/github.png"></a>&nbsp;  <a href="https://gitee.com/Nepxion" tppabs="#" target="_blank"><img width="25" height="25" src="http://nepxion.gitee.io/discovery/docs/icon-doc/gitee.png"></a>&nbsp;  <a href="https://search.maven.org/search?q=g:com.nepxion" tppabs="#" target="_blank"><img width="25" height="25" src="http://nepxion.gitee.io/discovery/docs/icon-doc/maven.png"></a>&nbsp;  <a href="http://nepxion.gitee.io/discovery/docs/contact-doc/wechat.jpg" tppabs="#" target="_blank"><img width="25" height="25" src="http://nepxion.gitee.io/discovery/docs/icon-doc/wechat.png"></a>&nbsp;  <a href="http://nepxion.gitee.io/discovery/docs/contact-doc/dingding.jpg" tppabs="#" target="_blank"><img width="25" height="25" src="http://nepxion.gitee.io/discovery/docs/icon-doc/dingding.png"></a>&nbsp;  <a href="http://nepxion.gitee.io/discovery/docs/contact-doc/gongzhonghao.jpg" tppabs="#" target="_blank"><img width="25" height="25" src="http://nepxion.gitee.io/discovery/docs/icon-doc/gongzhonghao.png"></a>&nbsp;  <a href="mailto:1394997@qq.com" tppabs="#"><img width="25" height="25" src="http://nepxion.gitee.io/discovery/docs/icon-doc/email.png"></a>

![Total visits](https://visitor-badge.laobi.icu/badge?page_id=Nepxion&title=total%20visits)