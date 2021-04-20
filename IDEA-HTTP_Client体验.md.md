
- [一.FAQ](#-faq)
  * [1.什么东西?](#1-----)
  * [2.长什么样?](#2-----)
  * [3.有什么好?](#3-----)
  * [4.是否支持前置登录Cookie保持](#4--------cookie--)
  * [5.是否支持组合链路调用](#5----------)
  * [6.使用场景?](#6-----)
- [二.特性使用](#-----)
  * [自动转换`curl格式`为`HTTP格式`](#-----curl-----http---)
  * [自定义环境变量-目标域/认证账户](#----------------)
  * [Basic authentication 认证](#basic-authentication---)
  * [client.global暂存响应变量](#clientglobal------)
  * [内置动态变量: \$uuid \$timestamp(时间戳秒) \$randomInt(随机数0~1000)](#----------uuid---timestamp---------randomint----0-1000-)
- [三.小功能开关](#------)
- [四.标准示例](#-----)
  * [get-requests.http](#get-requestshttp)
  * [post-requests.http](#post-requestshttp)
  * [requests-with-authorization.http](#requests-with-authorizationhttp)
  * [requests-with-tests.http](#requests-with-testshttp)

# 一.FAQ

##  1.什么东西?

- 类似postman的Http Client工具.

## 2.长什么样?

![](https://resources.jetbrains.com/help/img/idea/2020.1/basic_request.png)

## 3.有什么好?

- 1.集成在IntelliJ开发工具中(如:IDEA,PyCharm). 轻量文本编写. 亲和程序员
- 2.`分段式管理`,最少的切换,高内聚的测试一组HttpClient

## 4.是否支持前置登录Cookie保持

- 支持

## 5.是否支持组合链路调用

- 支持(详见下文client.global的使用)

## 6.使用场景?

- `研发高效自测`: 个人会将控制器接口(\*\*Controller.java)同步建立一个http测试文件(\*\*Controller.http). 方便的进行单元测试.
- `测试问题重放`: 切换选择环境,便利的切换本地/测试/线上环境,微调参数来重现,调试应用.
- `工程等级共享`: 编写的测试代码跟随工程源代码.协作同事能方便的测试接口.
- `自动化测试`: 组合链路,过程通过变量传递数据.
- `更多`: 非开放的后门工具; 
- 体验的使用方式(供参考)
![](https://ll-blog.oss-cn-hangzhou.aliyuncs.com/picgo/20200630105849.png)

# 二.特性使用

## 自动转换`curl格式`为`HTTP格式`

> 直接从剪切板粘贴,将会自动完成转换

```http
# curl 'https://www.baidu.com/home/msg/data/personalcontent 
#  -H 'Cookie: BAIDUID=E0F507729D34E45E15AFDD6108344AC7:...'
GET https://www.baidu.com/home/msg/data/personalcontent?num=8&indextype=manht&_req_seqid=3003905515&asyn=1&t=1593484430212&sid=32189_1432_32124_21088_32140_31253_32046_32092
Cookie: BAIDUID=E0F507729D34E45E15AFDD6108344AC7:...
```

- 或点选`Convert cURL to HTTP`

![](https://resources.jetbrains.com/help/img/idea/2020.1/ps_convert_curl_request_dialog.png)

## 自定义环境变量-目标域/认证账户

```json
# 定义http-client.env.json (工程内任意位置)
{
  "dev": {
    "domain": "http://***.svc.cluster.local:8088/",
    "username": "",
    "password": ""
  },
  "local": {
    "domain": "http://localhsot:8088/",
    "username": "",
    "password": ""
  }
}

# 使用
GET http://{{domain}}/ok
```
## Basic authentication 认证

- 通过身份验证访问Web服务
```
### Basic authentication
GET http://example.com
Authorization: Basic username password
```

- 配置驱动
```
GET http://{{host}}/api/json/get?id={{id-value}}
Authorization: Basic {{username}} {{password}}
Content-Type: application/json
```

## client.global暂存响应变量

```javaScript
POST http://{{host}}:{{port}}/login
Content-Type: application/json
Accept: application/json

> {% 
client.global.set("auth_token", response.body.result.token);
client.log(client.global.get("auth_token"));// (非必要)Response Handler中查看
%}

注意: response.body.`result.token` 为实际响应的数据结构
```

- 示例

```javaScript
### 第一步:获取AuthCode(即tempRandom)
POST http://10.58.10.18:8090/api/user/getAuthCode?account=lck
Content-Type: application/x-www-form-urlencoded

password=SB176tqnLrt8q9Xjdv0Ha8Rij8J4dVlr0GHniwu3kExumLOtT0rUtebPlCa5B0st5prUuoyzTHt/yYQmAoEXj6PtheGFl11CyMWcDJPI8xPmt4xuISpDka8PoHZLtEIQP2g0GbmPA6osCBxyy4UqepmJUaYNHCaVzRoH3LCUblY=

> {%
client.global.set("tempRandom", response.body.data);
client.log(client.global.get("tempRandom"));// (非必要)Response Handler中查看
%}

### 第二步:登录,获取csrfToken(即X-Cf-Random)
POST http://10.58.10.18:8090/api/user/login?account=lck&tempRandom={{tempRandom}}
Content-Type: application/x-www-form-urlencoded

password=SB176tqnLrt8q9Xjdv0Ha8Rij8J4dVlr0GHniwu3kExumLOtT0rUtebPlCa5B0st5prUuoyzTHt/yYQmAoEXj6PtheGFl11CyMWcDJPI8xPmt4xuISpDka8PoHZLtEIQP2g0GbmPA6osCBxyy4UqepmJUaYNHCaVzRoH3LCUblY=

> {%
client.global.set("csrfToken", response.body.data.csrfToken);
client.log(client.global.get("csrfToken"));// (非必要)Response Handler中查看
%}
```

## 内置动态变量: \$uuid \$timestamp(时间戳秒) \$randomInt(随机数0~1000)

- `$uuid`: generates a universally unique identifier (UUID-v4)
- `$timestamp`: generates the current UNIX timestamp
- `$randomInt`: generates a random integer between 0 and 1000.

```javascript
GET http://localhost/api/get?id={{$uuid}}

{"timestamp":{{$timestamp}}000,"randomInt":{{$randomInt}}}
```
注: 变量`不支持计算`,但支持字符拼接.

# 三.小功能开关

- 启用或禁用以下重定向
> 可能希望HTTP请求遵循重定向或不遵循重定向。当遵循重定向时，将返回重定向的页面响应；否则，返回实际的重定向响应头（例如301或302）
```javascript
// @no-redirect
example.com/status/301
```

- 启用或禁用将请求保存到请求历史记录
> 防止将请求保存到请求历史记录中。如果请求包含一些敏感数据，并且您不想对其进行记录，这将很有帮助。在请求之前，添加带有@no-log标签的注释行
```javascript
// @no-log
GET example.com/api
```

- 启用或禁用将收到的cookie保存到cookie jar
```javascript
// @no-cookie-jar
GET example.com/api
```



# 四.标准示例

## get-requests.http
```yaml
### GET request with a header
GET https://httpbin.org/ip
Accept: application/json

### GET request with parameter
GET https://httpbin.org/get?show_env=1
Accept: application/json

### GET request with environment variables
GET {{host}}/get?show_env={{show_env}}
Accept: application/json

### GET request with disabled redirects
# @no-redirect
GET http://httpbin.org/status/301

### GET request with dynamic variables
GET http://httpbin.org/anything?id={{$uuid}}&ts={{$timestamp}}
```

## post-requests.http
```yaml
### Send POST request with json body
POST https://httpbin.org/post
Content-Type: application/json

{
  "id": 999,
  "value": "content"
}

### Send POST request with body as parameters
POST https://httpbin.org/post
Content-Type: application/x-www-form-urlencoded

id=999&value=content

### Send a form with the text and file fields
POST https://httpbin.org/post
Content-Type: multipart/form-data; boundary=WebAppBoundary

--WebAppBoundary
Content-Disposition: form-data; name="element-name"
Content-Type: text/plain

Name
--WebAppBoundary
Content-Disposition: form-data; name="data"; filename="data.json"
Content-Type: application/json

< ./request-form-data.json
--WebAppBoundary--

### Send request with dynamic variables in request's body
POST https://httpbin.org/post
Content-Type: application/json

{
  "id": {{$uuid}},
  "price": {{$randomInt}},
  "ts": {{$timestamp}},
  "value": "content"
}
```
## requests-with-authorization.http
```yaml
### Basic authorization.
GET https://httpbin.org/basic-auth/user/passwd
Authorization: Basic user passwd

### Basic authorization with variables.
GET https://httpbin.org/basic-auth/user/passwd
Authorization: Basic {{username}} {{password}}

### Digest authorization.
GET https://httpbin.org/digest-auth/realm/user/passwd
Authorization: Digest user passwd

### Digest authorization with variables.
GET https://httpbin.org/digest-auth/realm/user/passwd
Authorization: Digest {{username}} {{password}}

### Authorization by token, part 1. Retrieve and save token.
POST https://httpbin.org/post
Content-Type: application/json

{
  "token": "my-secret-token"
}

> {% client.global.set("auth_token", response.body.json.token); %}

### Authorization by token, part 2. Use token to authorize.
GET https://httpbin.org/headers
Authorization: Bearer {{auth_token}}
```
## requests-with-tests.http

```yaml
### Successful test: check response status is 200
GET https://httpbin.org/status/200

> {%
client.test("Request executed successfully", function() {
  client.assert(response.status === 200, "Response status is not 200");
});
%}

### Failed test: check response status is 200
GET https://httpbin.org/status/404

> {%
client.test("Request executed successfully", function() {
  client.assert(response.status === 200, "Response status is not 200");
});
%}

### Check response status and content-type
GET https://httpbin.org/get

> {%
client.test("Request executed successfully", function() {
  client.assert(response.status === 200, "Response status is not 200");
});

client.test("Response content-type is json", function() {
  var type = response.contentType.mimeType;
  client.assert(type === "application/json", "Expected 'application/json' but received '" + type + "'");
});
%}

### Check response body
GET https://httpbin.org/get

> {%
client.test("Headers option exists", function() {
  client.assert(response.body.hasOwnProperty("headers"), "Cannot find 'headers' option in response");
});
%}
```

---
**参考**  
[HTTP client in IntelliJ IDEA code editor - Help | IntelliJ IDEA](https://www.jetbrains.com/help/idea/http-client-in-product-code-editor.html)  

[使用编辑器语法探索HTTP请求](https://www.jetbrains.com/help/idea/exploring-http-syntax.html?q=cookie&s=quick#using_request_vars)  

[IDEA的HttpClient使用教程](https://blog.csdn.net/M_Q_L_/article/details/104895135)   

[简单使用一下IDEA 的HTTP Client](https://zhuanlan.zhihu.com/p/98609898)  




