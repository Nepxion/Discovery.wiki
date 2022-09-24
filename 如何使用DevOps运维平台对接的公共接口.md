# 策略接口

文档只列出部分重要和常用的接口，更多接口请访问控制台的[http://localhost:6001/swagger-ui.html](http://localhost:6001/swagger-ui.html)

## 创建版本蓝绿灰度发布
<font size=5>**描述**</font>

向API网关创建版本蓝绿灰度发布的策略

<font size=5>**请求URL**</font>

```
http://localhost:6001/strategy/create-version-release/{group}/{gatewayId}
```

<font size=5>**请求类型**</font>

POST

<font size=5>**请求参数**</font>

| 名称 | 类型 | 参数 | 是否必须 | 描述 |
| --- | --- | --- | --- | --- |
| group | String | PathVariable | 是 | 订阅的组名 |
| gatewayId | String | PathVariable | 是 | 订阅的网关名 |
| conditionStrategy | ConditionStrategy | RequestBody | 是 | 蓝绿灰度策略对象 |

<font size=5>**返回参数**</font>

| 参数类型 | 描述 |
| --- | --- |
| Xml | 创建后的策略内容 |

<font size=5>**错误编码**</font>

| 错误代码 | 描述 | 语义 |
| --- | --- | --- |
| 200 | OK | 正常 |
| 400 | Bad Request | 客户端请求中的语法错误 |
| 403 | Forbidden | 没有权限 |
| 404 | Not Found | 无法找到资源 |
| 500 | Internal Server Error | 服务器内部错误 |

<font size=5>**示例**</font>

ConditionStrategy对象有如下表现形式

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

## 解析版本蓝绿灰度发布
<font size=5>**描述**</font>

根据输入的ConditionStrategy对象解析出最终的XML规则策略。适用于预验证蓝绿灰度对象是否合法，链路智能编排接过是否正确

<font size=5>**请求URL**</font>

```
http://localhost:6001/strategy/parse-version-release
```

<font size=5>**请求类型**</font>

POST

<font size=5>**请求参数**</font>

| 名称 | 类型 | 参数 | 是否必须 | 描述 |
| --- | --- | --- | --- | --- |
| conditionStrategy | ConditionStrategy | RequestBody | 是 | 蓝绿灰度策略对象 |

<font size=5>**返回参数**</font>

| 参数类型 | 描述 |
| --- | --- |
| Xml | 策略内容 |

<font size=5>**错误编码**</font>

| 错误代码 | 描述 | 语义 |
| --- | --- | --- |
| 200 | OK | 正常 |
| 400 | Bad Request | 客户端请求中的语法错误 |
| 403 | Forbidden | 没有权限 |
| 404 | Not Found | 无法找到资源 |
| 500 | Internal Server Error | 服务器内部错误 |

<font size=5>**示例**</font>

参考[创建蓝绿灰度发布](#创建蓝绿灰度发布)

## 清除蓝绿灰度发布
<font size=5>**描述**</font>

向API网关清除版本蓝绿灰度发布的策略

<font size=5>**请求URL**</font>

```
http://localhost:6001/strategy/strategy/clear-release/{group}/{gatewayId}
```

<font size=5>**请求类型**</font>

POST

<font size=5>**请求参数**</font>

| 名称 | 类型 | 参数 | 是否必须 | 描述 |
| --- | --- | --- | --- | --- |
| group | String | PathVariable | 是 | 订阅的组名 |
| gatewayId | String | PathVariable | 是 | 订阅的网关名 |

<font size=5>**返回参数**</font>

| 参数类型 | 描述 |
| --- | --- |
| Xml | 清除后的策略内容 |

<font size=5>**错误编码**</font>

| 错误代码 | 描述 | 语义 |
| --- | --- | --- |
| 200 | OK | 正常 |
| 400 | Bad Request | 客户端请求中的语法错误 |
| 403 | Forbidden | 没有权限 |
| 404 | Not Found | 无法找到资源 |
| 500 | Internal Server Error | 服务器内部错误 |

<font size=5>**示例**</font>

无

# 配置接口

