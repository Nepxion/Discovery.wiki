# 配置策略
Sentinel规则策略配置有五项，假设您的服务名叫a，它的组名叫b，那么该配置方式，如下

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

<br><br><br>
<p>2017-2050 &copy;<a href="http://www.nepxion.com" tppabs="#">Nepxion Studio</a> Apache License</p>

<a href="https://github.com/Nepxion" tppabs="#" target="_blank"><img width="25" height="25" src="https://nepxion.github.io/Discovery/docs/icon-doc/github.png"></a>&nbsp;  <a href="https://gitee.com/Nepxion" tppabs="#" target="_blank"><img width="25" height="25" src="https://nepxion.github.io/Discovery/docs/icon-doc/gitee.png"></a>&nbsp;  <a href="https://search.maven.org/search?q=g:com.nepxion" tppabs="#" target="_blank"><img width="25" height="25" src="https://nepxion.github.io/Discovery/docs/icon-doc/maven.png"></a>&nbsp;  <a href="https://nepxion.github.io/Discovery/docs/contact-doc/wechat.jpg" tppabs="#" target="_blank"><img width="25" height="25" src="https://nepxion.github.io/Discovery/docs/icon-doc/wechat.png"></a>&nbsp;  <a href="https://nepxion.github.io/Discovery/docs/contact-doc/dingding.jpg" tppabs="#" target="_blank"><img width="25" height="25" src="https://nepxion.github.io/Discovery/docs/icon-doc/dingding.png"></a>&nbsp;  <a href="https://nepxion.github.io/Discovery/docs/contact-doc/gongzhonghao.jpg" tppabs="#" target="_blank"><img width="25" height="25" src="https://nepxion.github.io/Discovery/docs/icon-doc/gongzhonghao.png"></a>&nbsp;  <a href="mailto:1394997@qq.com" tppabs="#"><img width="25" height="25" src="https://nepxion.github.io/Discovery/docs/icon-doc/email.png"></a>

![Total visits](https://visitor-badge.laobi.icu/badge?page_id=Nepxion&title=total%20visits)