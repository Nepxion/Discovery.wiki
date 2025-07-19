# 版本兼容
DiscoveryX 10.0默认对应Spring Cloud 2023，但经过测试可以同时兼容Spring Cloud 2024 - 2025（甚至更高版本），所以，高版本Spring Cloud使用者只需要在根目录的pom.xml中把如下的版本号升级成相应的第三方版本号或者Java的版本即可
```
<spring.cloud.version>2023.0.5</spring.cloud.version>
<spring.cloud.alibaba.version>2023.0.3.3</spring.cloud.alibaba.version>
<spring.boot.version>3.3.13</spring.boot.version>
<java.version>17</java.version>
```

# 性能优化
从2024版开始，做了一个小的性能优化，参考
[https://github.com/spring-cloud/spring-cloud-commons/pull/1363/files](https://github.com/spring-cloud/spring-cloud-commons/pull/1363/files)

为了跟官方保持同步，对于使用Spring Cloud 2024及以上版本的用户，我们将提供相应的升级版RoundRobinLoadBalancerDecorator.java覆盖到如下源码目录即可

```
discovery-plugin-framework\discovery-plugin-framework-starter\src\main\java\com\nepxion\discovery\plugin\framework\decorator
```

<br><br><br>
<p>2017-2050 &copy;<a href="http://www.nepxion.com" tppabs="#">Nepxion Studio</a> Apache License</p>

<a href="https://github.com/Nepxion" tppabs="#" target="_blank"><img width="25" height="25" src="https://nepxion.github.io/Discovery/docs/icon-doc/github.png"></a>&nbsp;  <a href="https://gitee.com/Nepxion" tppabs="#" target="_blank"><img width="25" height="25" src="https://nepxion.github.io/Discovery/docs/icon-doc/gitee.png"></a>&nbsp;  <a href="https://search.maven.org/search?q=g:com.nepxion" tppabs="#" target="_blank"><img width="25" height="25" src="https://nepxion.github.io/Discovery/docs/icon-doc/maven.png"></a>&nbsp;  <a href="https://nepxion.github.io/Discovery/docs/contact-doc/wechat.jpg" tppabs="#" target="_blank"><img width="25" height="25" src="https://nepxion.github.io/Discovery/docs/icon-doc/wechat.png"></a>&nbsp;  <a href="https://nepxion.github.io/Discovery/docs/contact-doc/dingding.jpg" tppabs="#" target="_blank"><img width="25" height="25" src="https://nepxion.github.io/Discovery/docs/icon-doc/dingding.png"></a>&nbsp;  <a href="https://nepxion.github.io/Discovery/docs/contact-doc/gongzhonghao.jpg" tppabs="#" target="_blank"><img width="25" height="25" src="https://nepxion.github.io/Discovery/docs/icon-doc/gongzhonghao.png"></a>&nbsp;  <a href="mailto:1394997@qq.com" tppabs="#"><img width="25" height="25" src="https://nepxion.github.io/Discovery/docs/icon-doc/email.png"></a>

![Total visits](https://visitor-badge.laobi.icu/badge?page_id=Nepxion&title=total%20visits)