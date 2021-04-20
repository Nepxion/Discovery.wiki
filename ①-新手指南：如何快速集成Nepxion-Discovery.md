# 引入依赖
您根据实际的微服务选型，按需选择不同的注册中心和配置中心

## 引入注册中心依赖
您需要选择如下的一种注册中心依赖
```xml
<dependency>
    <groupId>com.nepxion</groupId>
    <!-- <artifactId>discovery-plugin-register-center-starter-eureka</artifactId> -->
    <!-- <artifactId>discovery-plugin-register-center-starter-consul</artifactId> -->
    <!-- <artifactId>discovery-plugin-register-center-starter-zookeeper</artifactId> -->
    <artifactId>discovery-plugin-register-center-starter-nacos</artifactId>
</dependency>
```

## 引入配置中心依赖
您需要选择如下的一种配置中心依赖
```xml
<dependency>
    <groupId>com.nepxion</groupId>
    <!-- <artifactId>discovery-plugin-config-center-starter-apollo</artifactId> -->
    <artifactId>discovery-plugin-config-center-starter-nacos</artifactId>
    <!-- <artifactId>discovery-plugin-config-center-starter-redis</artifactId> -->
    <!-- <artifactId>discovery-plugin-config-center-starter-zookeeper</artifactId> -->
    <!-- <artifactId>discovery-plugin-config-center-starter-consul</artifactId> -->
    <!-- <artifactId>discovery-plugin-config-center-starter-etcd</artifactId> -->
</dependency>
```

## 引入管理中心依赖
管理中心依赖是可选依赖，不引入不会影响核心功能
```xml
<dependency>
    <groupId>${project.groupId}</groupId>
    <artifactId>discovery-plugin-admin-center-starter</artifactId>
</dependency>
```

## 引入策略编排依赖
您需要选择策略编排依赖，策略编排依赖在业务服务/网关有所不同

### 引入业务服务端的策略编排依赖
```xml
<dependency>
    <groupId>com.nepxion</groupId>
    <artifactId>discovery-plugin-strategy-starter-service</artifactId>
</dependency>
```

### 引入Spring Cloud Gateway的策略编排依赖
```xml
<dependency>
    <groupId>com.nepxion</groupId>
    <artifactId>discovery-plugin-strategy-starter-gateway</artifactId>
</dependency>
```

### 引入Zuul的策略编排依赖
```xml
<dependency>
    <groupId>com.nepxion</groupId>
    <artifactId>discovery-plugin-strategy-starter-zuul</artifactId>
</dependency>
```

# 设置相关地址
您需要设置注册中心和配置中心地址，以Nacos注册中心和配置中心为例

## 注册中心地址
```
spring.cloud.nacos.discovery.server-addr=localhost:8848
```

## 配置中心地址
```
spring.cloud.nacos.config.server-addr=localhost:8848
```

# 设置流量染色的元数据
您根据实际的蓝绿灰度发布维度和场景，配置染色方式的元数据，适用于所有的配置中心

组名必须要配置，版本、区域、环境和可用区根据具体场景选择其中一种或者几种进行配置
```
spring.cloud.discovery.metadata.group=discovery-guide-group
spring.cloud.discovery.metadata.version=1.0
spring.cloud.discovery.metadata.region=dev
spring.cloud.discovery.metadata.env=env1
spring.cloud.discovery.metadata.zone=zone1
```
您也可以通过Java运行参数进行设置
```
-Dmetadata.group=discovery-guide-group
-Dmetadata.version=1.0
-Dmetadata.region=dev
-Dmetadata.env=env1
-Dmetadata.zone=zone1
```

# 设置扫描目录
您需要设置含有@RestController注解的RestController类所在的目录，其用法和Swagger相似
```
spring.application.strategy.scan.packages=com.abc.xyz
```
注意：从6.10.0版本开始，扫描目录可以不用设置

基础集成工作如上，具体请参考

[指南示例](https://github.com/Nepxion/DiscoveryGuide)的`6.x.x-simple`分支