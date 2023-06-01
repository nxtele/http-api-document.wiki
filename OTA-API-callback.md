# 登录验证状态回执
推送登录验证状态

**请求URL：** 
- DR推送的Http接口地址（由用户提供）
- `例如： http://106.15.34.94:8989/ota/callback`
  
**请求方式：**
- POST
- 相关参数，以 query string 方式，在 url 里传递

**参数：** 

|参数名|必选|类型|说明|
|:----    |:---|:----- |-----   |
|requestId|是|string |一键登录请求获取到的requestId  |
|phone    |是|string |手机号 |
|status   |是|string |身份验证结果（SUCCESS:成功，PENDING:等待，MISMATCH:不匹配，FAILURE：失败，UNKNOWN:未知） |
|drTime   |是|string |回执报告时间，格式为：yyyy-MM-dd HH:mm:ss |

 **推送示例**

``` 
http://106.15.34.94:8080/ota/callback?phone=6282167624806&requestId=b308d94a73f94e6d84ae975c41f4b2a6&drtime=2021-02-26 10:01:15&status=SUCCESS
```

 **用户返回值**  
成功返回字符串：success
失败返回字符串：error