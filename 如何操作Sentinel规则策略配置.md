# Sentinel规则策略配置
Sentinel规则策略配置有五项，假设您的服务名叫a，它的组名叫b，那么该配置的表现形式，如下

① 流控规则
- Nacos配置中心上，该配置的Group为b，DataId为a-sentinel-flow，配置内容为Json格式
- Apollo配置中心上，该配置的Key为b-a-sentinel-flow，配置内容为Json格式

② 降级规则
- Nacos配置中心上，该配置的Group为b，DataId为a-sentinel-degrade，配置内容为Json格式
- Apollo配置中心上，该配置的Key为b-a-sentinel-degrade，配置内容为Json格式

③ 授权规则
- Nacos配置中心上，该配置的Group为b，DataId为a-sentinel-authority，配置内容为Json格式
- Apollo配置中心上，该配置的Key为b-a-sentinel-authority，配置内容为Json格式

④ 系统规则
- Nacos配置中心上，该配置的Group为b，DataId为a-sentinel-system，配置内容为Json格式
- Apollo配置中心上，该配置的Key为b-a-sentinel-system，配置内容为Json格式

⑤ 热点参数流控规则
- Nacos配置中心上，该配置的Group为b，DataId为a-sentinel-param-flow，配置内容为Json格式
- Apollo配置中心上，该配置的Key为b-a-sentinel-param-flow，配置内容为Json格式

它的含义是只有Group和DataId都符合的服务才订阅该配置