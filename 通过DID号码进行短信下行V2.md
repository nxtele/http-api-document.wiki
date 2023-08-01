**简要描述：** 

- 通过DID号码进行短信下行(V2版本)

**请求方式：**
- URL：`http://did.nxcloud.com/didsms/mtsend`
- Method：`POST`
- Content-Type：`application/json`
- 需要鉴权：`是`

**额外说明：**
- 客户的短信上行推送地址同时会作为本接口的回执推送地址


## 鉴权机制

鉴权规则请参考地址：[API接口调用约定](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A)

## 请求参数说明

### header参数：

| **参数名** | **类型** | **必选** | **示例值**               | **说明**                                                 |
| ------------ | ------------ | ------------ | -------------------------------- | ------------------------------------------------------------ |
| accessKey    | String       | 是           | fme2na3kdi3ki                    | 用户身份标识                                                 |
| ts           | String       | 是           | 1655710885431                    | 当前请求的时间戳（单位是毫秒），牛信服务端允许用户端请求最大时间误差为60秒 |
| bizType      | String       | 是           | 4                                | did业务类型，取固定值“2”                                     |
| action       | String       | 是           | mtsend                           | aid业务操作，取固定值“mtsend”                     |
| sign         | String       | 是           | 6e9506557d1f289501d333ee2c365826 | API入参参数签名，[签名算法](https://github.com/nxtele/http-api-document/wiki/API接口调用约定) |

### body参数
参数名 | 必选 | 类型 | 说明
-- | -- | -- | --
sender | 是 | string| DID号码(国码+手机号，比如：8615088888888)
phone | 是 | string | 短信被叫号码(国码+手机号，比如：8615088888888)目前仅支持单个手机号码下行
content | 是 | string | 发送的短信内容

## 返回参数说明

|参数名|类型|说明|
|:-----  |:-----|-----|
|message |string   |请求提示 |
|data |string   |系统返回的数据 |
|code |string   |错误码 |
|messageId|string|消息id|

### 返回示例
```json
{
   "code":"0",
   "message":"Success",
   "data":{
      "messageId":"fdgrthtyjujukiulkil646kli6465ilul"
   }
}

```
 **备注** 

-HTTP 错误代码

|code|说明|
|:----- |-----|
|0 |请求成功  | 
|1 |用户名或者密码不可用   |
|2 |参数错误或为空   |
|3 |余额不足   |
|4 |内容为空或包含非法关键词   |
|5 |内容过长   |
|6 |号码有误   |
|7 |DID号码不属于您的账号   |
|18 |DID号码为不为可用状态   |
|88 |请求失败   |
|99 |系统错误   |
