# 全链路蓝绿灰度发布管理界面
![](https://nepxion.github.io/Discovery/docs/discovery-doc/Mockup-BlueGreenGray1.jpg)

管理界面的元素数据，通过数据库存储

## 表格元素
① 〔发布名称〕，全局唯一

② 〔发布类型〕，包括三个：`蓝绿`、`灰度`、`混合`。其中，`混合`指蓝绿灰度混合发布

③ 〔发布状态〕，包括四个：`兜底`、`发布`、`回滚`、`结束`，指当前发布执行到哪个状态。其中，`回滚`和`兜底`等效

④ 〔订阅模式〕，包括两个：`局部订阅`、`全局订阅`。其中，局部订阅需要同时具备`组`和`应用`，全局订阅只需要具备`组`

⑤ 〔组〕，订阅的组主键

⑥ 〔应用〕，订阅的应用主键。其中，`组` + `应用`全局唯一

⑦ 〔创建时间〕，新建发布的时间

⑧ 〔创建者〕，新建发布的人

⑨ 〔执行时间〕，最近一次执行发布的时间

⑩ 〔执行者〕，最近一次执行发布的人

## 工具栏元素
① 〔新建发布〕，弹出下面〔[全链路蓝绿灰度发布界面](#全链路蓝绿灰度发布界面)〕界面，从数据库里插入该发布数据，同时把创建的界面元素的值存入到数据库

② 〔打开发布〕，选中表格中的一条数据进行打开，跳到下面〔[全链路蓝绿灰度发布界面](#全链路蓝绿灰度发布界面)〕，在该界面上〔订阅模式〕、〔组〕、〔应用〕和〔应用列表中只显示网关〕等界面元素不可再更改，直接灰掉。界面元素的值从数据库中读取，执行发布相关操作后，把〔发布类型〕的数据库字段进行更新，同时把修改的界面元素的值更新到数据库

③ 〔删除发布〕，选中表格中的一条数据进行删除，从数据库里删除该发布数据。只有〔发布状态〕处于`结束`的发布，才可以被删除

# 全链路蓝绿灰度发布界面
![](https://nepxion.github.io/Discovery/docs/discovery-doc/Mockup-BlueGreenGray2.jpg)

## 执行蓝绿灰度发布的入口组和应用
① 〔局部订阅〕所选应用订阅策略发布，〔全局订阅〕所选〔组〕下的所有应用都订阅策略发布，〔应用〕下拉菜单可以不必选择，建议灰掉或者隐藏掉

> 标签〔局部订阅〕右边的“？”，鼠标移上去弹出“所选应用订阅策略发布”的提示。标签〔全局订阅〕右边的“？”，鼠标移上去弹出“所选组下的所有应用都订阅策略发布”的提示

② 〔组〕下拉框的数据，通过[查询服务组名列表](https://github.com/Nepxion/Discovery/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8DevOps%E8%BF%90%E7%BB%B4%E5%B9%B3%E5%8F%B0%E5%AF%B9%E6%8E%A5%E7%9A%84%E5%85%AC%E5%85%B1%E6%8E%A5%E5%8F%A3#%E6%9F%A5%E8%AF%A2%E6%9C%8D%E5%8A%A1%E7%BB%84%E5%90%8D%E5%88%97%E8%A1%A8)接口获取到全部的组列表

〔刷新〕按钮点击，即通过该接口重置〔组〕下拉框的数据

③ 〔应用〕包括网关或者服务，如果选择网关，即蓝绿灰度发布策略推送到网关，如果选择服务，即蓝绿灰度发布策略推送到服务。〔应用〕下拉框的数据，根据上面选中的〔组〕，〔服务类型〕为`[ "service", "gateway"]`，通过[根据组名和服务类型查询服务名列表](https://github.com/Nepxion/Discovery/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8DevOps%E8%BF%90%E7%BB%B4%E5%B9%B3%E5%8F%B0%E5%AF%B9%E6%8E%A5%E7%9A%84%E5%85%AC%E5%85%B1%E6%8E%A5%E5%8F%A3#%E6%A0%B9%E6%8D%AE%E7%BB%84%E5%90%8D%E5%92%8C%E6%9C%8D%E5%8A%A1%E7%B1%BB%E5%9E%8B%E6%9F%A5%E8%AF%A2%E6%9C%8D%E5%8A%A1%E5%90%8D%E5%88%97%E8%A1%A8)接口获取到所属组下所有网关和服务

〔刷新〕按钮点击，即通过该接口重置〔应用〕下拉框的数据，以及下面〔参与蓝绿灰度发布的服务列表〕

## 参与蓝绿灰度发布的服务列表
① 列表中〔参与蓝绿灰度发布的服务列表〕，根据上面选中的〔组〕，服务类型为`[ "service"]`，通过[根据组名和服务类型查询服务名列表](https://github.com/Nepxion/Discovery/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8DevOps%E8%BF%90%E7%BB%B4%E5%B9%B3%E5%8F%B0%E5%AF%B9%E6%8E%A5%E7%9A%84%E5%85%AC%E5%85%B1%E6%8E%A5%E5%8F%A3#%E6%A0%B9%E6%8D%AE%E7%BB%84%E5%90%8D%E5%92%8C%E6%9C%8D%E5%8A%A1%E7%B1%BB%E5%9E%8B%E6%9F%A5%E8%AF%A2%E6%9C%8D%E5%8A%A1%E5%90%8D%E5%88%97%E8%A1%A8)接口获取到所属组下所有服务

② 列表中多个选中的服务不能包含〔应用〕下拉列表选择的服务，需要弹出对话框提示。例如，在〔应用〕下拉列表中选择了`discovery-guide-service-a`，那么〔参与蓝绿灰度发布的服务列表〕中就不能包含`discovery-guide-service-a`

> 标签〔域网关模式〕右边的“？”，鼠标移上去弹出“服务列表显示属于所选组下的服务”的提示。标签〔非域网关模式〕右边的“？”，鼠标移上去弹出“服务列表显示所有服务”的提示

> 注意：〔应用〕的下拉框和〔参与蓝绿灰度发布的服务列表〕的列表需要跟〔组〕的下拉框进行联动

> 建议：在存在多个〔组〕的情况下了，可以实现基于组的权限控制，一般来说，组的地位等同于部门，例如，有A组（部门）和B组（部门），等于用户张三属于A部门，那他无权对B部门的服务实施灰度蓝绿发布

## 当前生效的策略
该区域显示目前配置中心正在生效的蓝绿灰度发布的规则策略，通过Xml格式显示。如果用拓扑图来展现，就更直观

## 当前发布的状态
当前发布执行到哪个状态，包括四个：`兜底`、`发布`、`回滚`、`结束`。从管理界面进入后，需要在比该标签上显示状态。如果是新建的发布，状态显示为`无`

## 蓝绿灰度发布条件
支持蓝绿发布、灰度发布和蓝绿灰度混合发布，支持内置参数。需要通过勾选启动对应的功能，未勾选的功能项默认灰掉

① 蓝绿灰度发布版本算法〔根据版本排序〕和〔根据时间戳排序〕，分别对应到Yaml中的`sort: version`和`sort: time`字段，默认选中〔根据版本排序〕

> 标签〔根据版本排序〕右边的“？”，鼠标移上去弹出“版本可排序，取版本值最大的实例为新版本”的提示。标签〔根据时间戳排序〕右边的“？”，鼠标移上去弹出“版本不可排序，取上线时间最晚的实例为新版本”的提示

② 蓝绿发布支持〔绿条件〕和〔蓝条件〕两种条件，分别指旧版本链路和新版本链路的驱动条件，输入格式为SPEL表达式。〔绿条件〕和〔蓝条件〕的文本框不能留空，且两者不能相同

> 标签〔蓝绿发布〕右边的“？”，鼠标移上去弹出“蓝条件对应为新版本路由”的提示

③ 灰度发布可以支持无限个〔灰度条件〕，输入格式为SPEL表达式，通过右侧的〔+〕和〔-〕进行增减。〔灰度权重〕指新版本链路所占的权重百分比（只允许输入0<=灰度权重<=100的整数值），例如，输入10，表示新版本链路所占的权重百分比为10%，旧版本链路所占的权重百分比为90%

> 标签〔灰度发布〕右边的“？”，鼠标移上去弹出“灰度权重值对应为新版本路由的权重百分比”的提示

所有灰度条件不能相同，跟蓝绿发布不同之处，灰度条件可以允许空（但只允许一个灰度条件为空）

④ 内置条件，需要首尾判断是否有空格

> 标签〔灰度发布〕右边的“？”，鼠标移上去弹出“代替外置参数的蓝绿灰度驱动”的提示

## 蓝绿灰度发布执行
> 蓝绿灰度发布的操作需要规避同一个发布由不同的人并行操作，建议通过锁的技术手段保证同一时刻只能由一个人操作

① 〔执行兜底〕。点击之前，需要判断上面的条件是否设置正确，如果不正确，弹出对话框提示。点击之后，把界面元素拼装成Yaml格式，并弹出对话框做二次确认，以免策略不符合预期而引起生产环境流量异常

![](https://nepxion.github.io/Discovery/docs/discovery-doc/Mockup-BlueGreenGray3.jpg)

预览项中，Yaml格式需要自行拼装，Xml格式通过[校验Yaml格式版本蓝绿灰度发布](https://github.com/Nepxion/Discovery/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8DevOps%E8%BF%90%E7%BB%B4%E5%B9%B3%E5%8F%B0%E5%AF%B9%E6%8E%A5%E7%9A%84%E5%85%AC%E5%85%B1%E6%8E%A5%E5%8F%A3#%E6%A0%A1%E9%AA%8CYaml%E6%A0%BC%E5%BC%8F%E7%89%88%E6%9C%AC%E8%93%9D%E7%BB%BF%E7%81%B0%E5%BA%A6%E5%8F%91%E5%B8%83)接口从Yaml转化成Xml

二次确认后，通过[根据Yaml格式创建版本蓝绿灰度发布](https://github.com/Nepxion/Discovery/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8DevOps%E8%BF%90%E7%BB%B4%E5%B9%B3%E5%8F%B0%E5%AF%B9%E6%8E%A5%E7%9A%84%E5%85%AC%E5%85%B1%E6%8E%A5%E5%8F%A3#%E6%A0%B9%E6%8D%AEYaml%E6%A0%BC%E5%BC%8F%E5%88%9B%E5%BB%BA%E7%89%88%E6%9C%AC%E8%93%9D%E7%BB%BF%E7%81%B0%E5%BA%A6%E5%8F%91%E5%B8%83)接口把规则策略由控制台从Yaml转化成Xml保存到配置中心

保存到配置中心后，再通过[查询规则配置](https://github.com/Nepxion/Discovery/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8DevOps%E8%BF%90%E7%BB%B4%E5%B9%B3%E5%8F%B0%E5%AF%B9%E6%8E%A5%E7%9A%84%E5%85%AC%E5%85%B1%E6%8E%A5%E5%8F%A3#%E6%9F%A5%E8%AF%A2%E8%A7%84%E5%88%99%E9%85%8D%E7%BD%AE)接口向配置中心查询Xml格式的规则策略，并在文本区域显示给用户
```
Xml规则...
```

② 〔执行发布〕
```
Xml规则...
```
> 该步骤可以和运维的 “上线新服务” 步骤整合成一个原子操作，在〔执行发布〕之前，通过界面选中的服务列表，自动从GitLab拉取相应的新代码，进行打包部署，流量染色后上线，等新服务实例全部在注册中心注册成功后，等待少许时间后，自动更新蓝绿发布规则策略

③ 〔执行回滚〕

回滚到上一次状态，等效于〔执行兜底〕操作

④ 〔结束发布〕
```
Xml规则...
```
> 该步骤可以和运维的 “下线旧服务” 步骤整合成一个原子操作，在〔结束发布〕之前，通过界面选中的服务列表，下线对应的旧版本服务实例，等旧服务实例全部在注册中心注销成功后，等待少许时间后，自动清除蓝绿发布规则策略

> 注意：每次执行完，最好把界面相关字段值保存到数据库中，使得下次操作可以重用，不需要手工再输入一遍

## 蓝绿灰度发布流程
![](https://nepxion.github.io/Discovery/docs/discovery-doc/DevOps.jpg)

# 全链路自动化流量侦测测试
![](https://nepxion.github.io/Discovery/docs/discovery-doc/Mockup-Automation-Inspector.jpg)

## 侦测策略
用户手工填入Yaml格式的侦测策略，具体内容参考[mock-inspector.yaml](https://github.com/Nepxion/DiscoveryTool/blob/automation-springboot-2.x.x/discovery-automation-inspector/discovery-automation-inspector-application/src/test/resources/mock-inspector.yaml)

## 流量侦测测试结果
该区域显示流量侦测测试结果，内容来自于日志采集器。如果用拓扑图来展现，就更直观

## 侦测条件
用户手工选择或者输入侦测条件，具体内容参考[application.properties](https://github.com/Nepxion/DiscoveryTool/blob/automation-springboot-2.x.x/discovery-automation-inspector/discovery-automation-inspector-application/src/test/resources/application.properties)

## 侦测执行
〔执行侦测〕，调用[发起自动化流量侦测测试任务](https://github.com/Nepxion/Discovery/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8DevOps%E8%BF%90%E7%BB%B4%E5%B9%B3%E5%8F%B0%E5%AF%B9%E6%8E%A5%E7%9A%84%E5%85%AC%E5%85%B1%E6%8E%A5%E5%8F%A3#%E5%8F%91%E8%B5%B7%E8%87%AA%E5%8A%A8%E5%8C%96%E6%B5%81%E9%87%8F%E4%BE%A6%E6%B5%8B%E6%B5%8B%E8%AF%95%E4%BB%BB%E5%8A%A1)接口，启动自动化流量侦测测试任务，返回测试任务的全局唯一ID（`group@@serviceId`格式），根据该ID查询日志采集器，结果通过〔流量侦测测试结果〕显示

> 注意：每次执行完，最好把界面相关字段值保存到数据库中，使得下次操作可以重用，不需要手工再输入一遍

# 全链路自动化模拟流程测试
![](https://nepxion.github.io/Discovery/docs/discovery-doc/Mockup-Automation-Sumulator.jpg)

## 执行蓝绿灰度发布的入口组和应用
跟[全链路蓝绿灰度发布界面](#全链路蓝绿灰度发布界面)操作一致

## 发布策略
用户手工填入Yaml格式的发布策略，三个策略具体内容，分别参考[mock-version-release-basic.yaml](https://github.com/Nepxion/DiscoveryTool/blob/automation-springboot-2.x.x/discovery-automation-simulator/discovery-automation-simulator-application/src/test/resources/mock-version-release-basic.yaml)、[mock-version-release-1.yaml](https://github.com/Nepxion/DiscoveryTool/blob/automation-springboot-2.x.x/discovery-automation-simulator/discovery-automation-simulator-application/src/test/resources/mock-version-release-1.yaml)、[mock-version-release-2.yaml](https://github.com/Nepxion/DiscoveryTool/blob/automation-springboot-2.x.x/discovery-automation-simulator/discovery-automation-simulator-application/src/test/resources/mock-version-release-2.yaml)

## 模拟流程测试结果
该区域显示模拟流程测试结果，内容来自于日志采集器。如果用拓扑图来展现，就更直观

## 模拟条件
用户手工选择或者输入模拟条件，具体内容参考[application.properties](https://github.com/Nepxion/DiscoveryTool/blob/automation-springboot-2.x.x/discovery-automation-simulator/discovery-automation-simulator-application/src/test/resources/application.properties)

## 模拟执行
〔执行模拟〕，调用[发起自动化模拟流程测试任务](https://github.com/Nepxion/Discovery/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8DevOps%E8%BF%90%E7%BB%B4%E5%B9%B3%E5%8F%B0%E5%AF%B9%E6%8E%A5%E7%9A%84%E5%85%AC%E5%85%B1%E6%8E%A5%E5%8F%A3#%E5%8F%91%E8%B5%B7%E8%87%AA%E5%8A%A8%E5%8C%96%E6%A8%A1%E6%8B%9F%E6%B5%81%E7%A8%8B%E6%B5%8B%E8%AF%95%E4%BB%BB%E5%8A%A1)接口，启动自动化模拟流程测试任务，返回测试任务的全局唯一ID（`group@@serviceId`格式），根据该ID查询日志采集器，结果通过〔模拟流程测试结果〕显示

由于`group@@serviceId`名称的任务同一时间只允许运行一个，启动自动化模拟流程测试任务之前，通过[获取当前正在运行的自动化模拟流程测试任务列表](https://github.com/Nepxion/Discovery/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8DevOps%E8%BF%90%E7%BB%B4%E5%B9%B3%E5%8F%B0%E5%AF%B9%E6%8E%A5%E7%9A%84%E5%85%AC%E5%85%B1%E6%8E%A5%E5%8F%A3#%E8%8E%B7%E5%8F%96%E5%BD%93%E5%89%8D%E6%AD%A3%E5%9C%A8%E8%BF%90%E8%A1%8C%E7%9A%84%E8%87%AA%E5%8A%A8%E5%8C%96%E6%A8%A1%E6%8B%9F%E6%B5%81%E7%A8%8B%E6%B5%8B%E8%AF%95%E4%BB%BB%E5%8A%A1%E5%88%97%E8%A1%A8)接口预先判断任务是否已经在执行，如果是，需要弹出对话框提示阻止用户启动

> 注意：每次执行完，最好把界面相关字段值保存到数据库中，使得下次操作可以重用，不需要手工再输入一遍

<br><br><br>
<p>2017-2050 &copy;<a href="http://www.nepxion.com" tppabs="#">Nepxion Studio</a> Apache License</p>

<a href="https://github.com/Nepxion" tppabs="#" target="_blank"><img width="25" height="25" src="https://nepxion.github.io/Discovery/docs/icon-doc/github.png"></a>&nbsp;  <a href="https://gitee.com/Nepxion" tppabs="#" target="_blank"><img width="25" height="25" src="https://nepxion.github.io/Discovery/docs/icon-doc/gitee.png"></a>&nbsp;  <a href="https://search.maven.org/search?q=g:com.nepxion" tppabs="#" target="_blank"><img width="25" height="25" src="https://nepxion.github.io/Discovery/docs/icon-doc/maven.png"></a>&nbsp;  <a href="https://nepxion.github.io/Discovery/docs/contact-doc/wechat.jpg" tppabs="#" target="_blank"><img width="25" height="25" src="https://nepxion.github.io/Discovery/docs/icon-doc/wechat.png"></a>&nbsp;  <a href="https://nepxion.github.io/Discovery/docs/contact-doc/dingding.jpg" tppabs="#" target="_blank"><img width="25" height="25" src="https://nepxion.github.io/Discovery/docs/icon-doc/dingding.png"></a>&nbsp;  <a href="https://nepxion.github.io/Discovery/docs/contact-doc/gongzhonghao.jpg" tppabs="#" target="_blank"><img width="25" height="25" src="https://nepxion.github.io/Discovery/docs/icon-doc/gongzhonghao.png"></a>&nbsp;  <a href="mailto:1394997@qq.com" tppabs="#"><img width="25" height="25" src="https://nepxion.github.io/Discovery/docs/icon-doc/email.png"></a>

![Total visits](https://visitor-badge.laobi.icu/badge?page_id=Nepxion&title=total%20visits)