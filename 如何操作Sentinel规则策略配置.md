# Sentinel规则策略配置
Sentinel规则策略配置有五项，以流控规则举例
假设您的服务名叫a，它的组名叫b，那么该配置的表现形式，如下
- Nacos配置中心上，该配置的Group为b，DataId为a-sentinel-flow，配置内容为Json格式
- Apollo配置中心上，该配置的Key为b-a-sentinel-flow，配置内容为Json格式，配置内容为Json格式