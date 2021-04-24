# 判断依据
判断Nepxion Discovery蓝绿灰度是否已经生效，关键在于判断路由Header是否全链路传递

# 开启Debug开关
您需要增加如下两个开关
```
spring.application.strategy.monitor.enabled=true
spring.application.strategy.logger.debug.enabled=true
```
如果您用了Feign、RestTemplate或者WebClient调用方式，建议再增加如下开关，判断Feign、RestTemplate或者WebClient在转发Header过程中，是否正常
```
spring.application.strategy.rest.intercept.debug.enabled=true
```

# Debug样例
① 网关端和服务端自身蓝绿灰度埋点Debug辅助监控
```
----------------------- Logger Debug -----------------------
trace-id=dade3982ae65e9e1
span-id=997e31021e9fce20
n-d-service-group=discovery-guide-group
n-d-service-type=service
n-d-service-id=discovery-guide-service-a
n-d-service-address=172.27.208.1:3001
n-d-service-version=1.0
n-d-service-region=dev
n-d-service-env=env1
n-d-service-zone=zone1
n-d-version={"discovery-guide-service-a":"1.0", "discovery-guide-service-b":"1.0"}
mobile=13812345678
user=
------------------------------------------------------------
```

② 服务端Feign、RestTemplate或者WebClient拦截输入的蓝绿灰度埋点Debug辅助监控
```
--------- Feign Intercept Input Header Information ---------
n-d-service-group=discovery-guide-group
n-d-version={"discovery-guide-service-a":"1.0", "discovery-guide-service-b":"1.0"}
n-d-service-type=gateway
n-d-service-id=discovery-guide-zuul
n-d-service-env=default
mobile=13812345678
n-d-service-region=default
n-d-service-zone=default
n-d-service-address=172.27.208.1:5002
n-d-service-version=1.0
------------------------------------------------------------
```

③ 服务端Feign、RestTemplate或者支持WebClient调用拦截输出的蓝绿灰度埋点Debug辅助监控
```
-------- Feign Intercept Output Header Information ---------
mobile=[13812345678]
n-d-service-address=[172.27.208.1:3001]
n-d-service-env=[env1]
n-d-service-group=[discovery-guide-group]
n-d-service-id=[discovery-guide-service-a]
n-d-service-region=[dev]
n-d-service-type=[service]
n-d-service-version=[1.0]
n-d-service-zone=[zone1]
n-d-version=[{"discovery-guide-service-a":"1.0", "discovery-guide-service-b":"1.0"}]
------------------------------------------------------------
```

对于上面以版本为维度的蓝绿灰度，只需要观测n-d-version从网关全链路传递到服务过程中，是否会丢失，是否相同
