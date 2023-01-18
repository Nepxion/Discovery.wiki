# 全链路蓝绿灰度发布界面
![](http://nepxion.gitee.io/discovery/docs/discovery-doc/Mockup-BlueGreenGray1.jpg)

## 推送蓝绿灰度发布策略到组和应用
① 组对应到元数据`metadata.group`值。下拉框中的组列表，通过[查询服务组名列表](https://github.com/Nepxion/Discovery/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8DevOps%E8%BF%90%E7%BB%B4%E5%B9%B3%E5%8F%B0%E5%AF%B9%E6%8E%A5%E7%9A%84%E5%85%AC%E5%85%B1%E6%8E%A5%E5%8F%A3#%E6%9F%A5%E8%AF%A2%E6%9C%8D%E5%8A%A1%E7%BB%84%E5%90%8D%E5%88%97%E8%A1%A8)接口获取到全部的组列表

② 应用对应到`spring.application.name`值，包括网关或者服务，如果选择网关，即蓝绿灰度发布策略推送到网关，如果选择服务，即蓝绿灰度发布策略推送到服务。下拉框中的应用列表，根据上面选中的`组`，通过[根据组名和服务类型查询服务名列表](https://github.com/Nepxion/Discovery/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8DevOps%E8%BF%90%E7%BB%B4%E5%B9%B3%E5%8F%B0%E5%AF%B9%E6%8E%A5%E7%9A%84%E5%85%AC%E5%85%B1%E6%8E%A5%E5%8F%A3#%E6%A0%B9%E6%8D%AE%E7%BB%84%E5%90%8D%E5%92%8C%E6%9C%8D%E5%8A%A1%E7%B1%BB%E5%9E%8B%E6%9F%A5%E8%AF%A2%E6%9C%8D%E5%8A%A1%E5%90%8D%E5%88%97%E8%A1%A8)接口获取到全部的服务列表。由于蓝绿灰度发布可以推送到网关或者服务，所以服务类型列表需要传入`[ "service", "gateway"]`，使得下拉框显示所属组下网关和所有的服务

## 参与蓝绿灰度发布的服务列表
① 列表中的服务列表，根据上面选中的`组`，通过[根据组名和服务类型查询服务名列表](https://github.com/Nepxion/Discovery/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8DevOps%E8%BF%90%E7%BB%B4%E5%B9%B3%E5%8F%B0%E5%AF%B9%E6%8E%A5%E7%9A%84%E5%85%AC%E5%85%B1%E6%8E%A5%E5%8F%A3#%E6%A0%B9%E6%8D%AE%E7%BB%84%E5%90%8D%E5%92%8C%E6%9C%8D%E5%8A%A1%E7%B1%BB%E5%9E%8B%E6%9F%A5%E8%AF%A2%E6%9C%8D%E5%8A%A1%E5%90%8D%E5%88%97%E8%A1%A8)接口获取到全部的服务列表。由于网关作为特殊的服务，并不参与蓝绿灰度发布，需要排除它，所以服务类型列表需要传入`[ "service"]`，使得下拉框显示所属组下所有的服务

② 多个选中的服务不能包含`应用`下拉列表选择的服务，需要弹出对话框提示。例如，在`应用`下拉列表中选择了`discovery-guide-service-a`，那么`参与蓝绿灰度发布的服务列表`中就不能选择`discovery-guide-service-a`



当每次策略变更的时候，弹出对话框做二次确认，以免策略不符合预期而引起生产环境流量异常

![](http://nepxion.gitee.io/discovery/docs/discovery-doc/Mockup-BlueGreenGray2.jpg)

# 全链路自动化流量侦测测试
![](http://nepxion.gitee.io/discovery/docs/discovery-doc/Mockup-Automation-Inspector.jpg)

# 全链路自动化模拟流程测试
![](http://nepxion.gitee.io/discovery/docs/discovery-doc/Mockup-Automation-Sumulator.jpg)

<br><br><br>
<p>2017-2050 &copy;<a href="http://www.nepxion.com" tppabs="#">Nepxion Studio</a> Apache License</p>

<a href="https://github.com/Nepxion" tppabs="#" target="_blank"><img width="25" height="25" src="http://nepxion.gitee.io/discovery/docs/icon-doc/github.png"></a>&nbsp;  <a href="https://gitee.com/Nepxion" tppabs="#" target="_blank"><img width="25" height="25" src="http://nepxion.gitee.io/discovery/docs/icon-doc/gitee.png"></a>&nbsp;  <a href="https://search.maven.org/search?q=g:com.nepxion" tppabs="#" target="_blank"><img width="25" height="25" src="http://nepxion.gitee.io/discovery/docs/icon-doc/maven.png"></a>&nbsp;  <a href="http://nepxion.gitee.io/discovery/docs/contact-doc/wechat.jpg" tppabs="#" target="_blank"><img width="25" height="25" src="http://nepxion.gitee.io/discovery/docs/icon-doc/wechat.png"></a>&nbsp;  <a href="http://nepxion.gitee.io/discovery/docs/contact-doc/dingding.jpg" tppabs="#" target="_blank"><img width="25" height="25" src="http://nepxion.gitee.io/discovery/docs/icon-doc/dingding.png"></a>&nbsp;  <a href="http://nepxion.gitee.io/discovery/docs/contact-doc/gongzhonghao.jpg" tppabs="#" target="_blank"><img width="25" height="25" src="http://nepxion.gitee.io/discovery/docs/icon-doc/gongzhonghao.png"></a>&nbsp;  <a href="mailto:1394997@qq.com" tppabs="#"><img width="25" height="25" src="http://nepxion.gitee.io/discovery/docs/icon-doc/email.png"></a>

![Total visits](https://visitor-badge.laobi.icu/badge?page_id=Nepxion&title=total%20visits)