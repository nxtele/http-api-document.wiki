**简要描述：**
- 发送FlashCall验证请求  

**请求URL：**
- `http://api2.nxcloud.com/otp/call/`
- **注意结尾的 / 斜杠！！**

**请求方式：**
- POST http://api2.nxcloud.com/otp/call/
- Content-Type: application/x-www-form-urlencoded  
appkey=aaa&appsecret=bbb&msisdn=62xxxxxxxxx

**请求参数：**
  
  |参数名|类型|说明|
  |:-----  |:-----|-----|
  |appkey |string   |牛信平台，flash call 应用的 app key |
  |secretkey |string   |牛信平台，flash call 应用的 secret key |
  |msisdn |string   |需要验证的客户号码 |  

**返回参数说明**
  
  |参数名|类型|说明|
  |:-----  |:-----|-----|
  |code |string   |结果编码，为0是成功，其他都是失败，具体参考失败代码表 |
  |requestId |string   |此次请求的ID，可以用来追踪一次验证调用 |
  |token |string   |验证码。是即将用来拨打 msisdn 的号码的后四位 |  

- 错误代码：

|code|含义|
|:-----  |:-----|
|0 |成功   |
|1 |appkey/secretkey 不正确   |
|2 |应用已停用   |
|3 |该应用请求过于频繁   |
|4 |余额不足   |
|5 |msisdn 错误   |
|6 |同个客户号码（msisdn）请求过于频繁   |
|7 |日期时间格式不正确，必须是： yyyy-MM-dd HH:mm:ss 格式  |
|8 |该国家尚未开通 flash call |
