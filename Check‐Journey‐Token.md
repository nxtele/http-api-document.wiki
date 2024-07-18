# 校验 Journey Token
通过API校验Zalo Journey Token
- URL：`https://api.nxcloud.com/v1/zalo/checkJourneyToken`
- Method：`POST`
- Content-Type：`application/json`
- 需要鉴权：`是`

## 鉴权机制

鉴权规则请参考地址：[API接口调用约定](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A)

## 请求参数

### header参数：

| **参数名** | **类型** | **必选** | **示例值**               | **说明**                                                 |
| ------------ | ------------ | ------------ | -------------------------------- | ------------------------------------------------------------ |
| accessKey    | String       | 是           | fme2na3kdi3ki                    | 用户身份标识                                                 |
| ts           | String       | 是           | 1655710885431                    | 当前请求的时间戳（单位是毫秒），牛信服务端允许用户端请求最大时间误差为60秒 |
| bizType      | String       | 是           | 9                                | Zalo业务类型，取固定值“9”                      |
| action       | String       | 是           | mt                               | Zalo业务操作，取固定值“mt”                     |
| sign         | String       | 是           | 6e9506557d1f289501d333ee2c365826 | API入参参数签名，[签名算法](https://github.com/nxtele/http-api-document/wiki/API接口调用约定) |

### body参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
appkey | String | 是 | pem28kje | 应用appkey
journeyToken | String | 是 | HmXFqeO5jM1Mw96Xu.... | Journey Token

## 请求示例

### Journey Token 请求示例

body（application/json） 参数：
```json
{
  "appkey": "O5XEr10d",
  "journeyToken": "HmXFqeO5jM1Mw96XuhlVwR1uQQQAxvu8faW8LtTFhXaHuDrywWweA9Zt5bmFCy0JZOMG_2uo3ZWdRDS1rBeJ7NnOZgiLtw78NzDehSkeEyWJCETRMvHCF-8PVSI16UjNuEMVkAkP21p-xCcMcba7l74cJuouUgZlyW1sMIx1Dm6yu6aKswXaeG3zSCb5mYwJb-AZvxsFd8U1BJhmNQYKPe78TyRz5NphTrX-bI8wF5bOpYDxv4DmkcDDgABP6n6E"
}
```

## 响应示例

### 成功示例
```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "createdAt": "1719xxxx69012",
        "expiredAt": "1720xxxx69012",
        "appId": "33101xxxxxx45180048",
        "tokenType": "token_logistics_7",
        "oaId": "352403xxxxxx1237819"
    }
}
```

### 失败示例
```json
{
    "code": -1,
    "message": "Failure",
    "traceId": "77f8709b545f4fee93fd7f098be9df04"
}
```
<a name="xymsm"></a>

## 响应码说明

code | message | 解决办法
-- | -- | --
0 | Success | 
-1 | Failure | 请联系技术人员排除问题
9003 | Customer APP does not exist / Status is unavailable | 应用状态异常，联系业务人员处理云平台应用创建/禁用问题
9005 | Missing customer APP routes | 供应商应用不存在
9010 | Rate limit exceeded | 超过限速
17008 | Zalo get journey token error({0}) | Token 检验异常