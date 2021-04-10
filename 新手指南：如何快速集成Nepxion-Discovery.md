# 引入依赖
您根据实际的微服务选型，按需选择不同的注册中心和配置中心

## 引入注册中心依赖
您可以选择如下的一种注册中心依赖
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
您可以选择如下的一种配置中心依赖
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