## 概要

- 号码检测查询接口

### 请求URL
`http://api2.nxcloud.com/api/number/query`

### 请求方式
- Method: POST
- Content-Type: application/json

**鉴权机制** 

鉴权规则请参考地址：[API接口调用约定](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A)

![image](https://user-images.githubusercontent.com/33716197/186609154-14abec1d-8e3f-41d0-91d6-d4d56c64fce7.png)

### 请求Header

| 参数名称 | 参数类型 | 是否必填 | 示例值                       | 参数描述                                                 |
| :------------ | ------------ | ------------ | -------------------------------- | ------------------------------------------------------------ |
| accessKey    | String       | 是           | fme2na3kdi3ki                    | 用户身份标识                                                 |
| ts           | String       | 是           | 1655710885431                    | 当前请求的时间戳（单位是毫秒），牛信服务端允许用户端请求最大时间误差为60秒 |
| bizType      | String       | 是           | 1                                | [业务类型] 固定值 用来标识号码检测                           |
| action       | String       | 是           | numbercheck                      | 固定值 用来标识号码检测                                      |
| sign         | String       | 是           | 6e9506557d1f289501d333ee2c365826 | API入参参数签名，[签名算法](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A) |

### 请求Body

| 参数名     | 必选 | 类型    | 说明                                                         |
| :--------- | :--- | :------ | ------------------------------------------------------------ |
| messageId  | 是   | string  | 查询检测结果的messageId，业务id, 客户回执中推送                 |

#### 请求示例

```json
{
    "messageId": "311950bba96d49b29eb89c9c3cdcd2c1-267371"
}
```

 **成功返回**
字段含义 请参照回执接口  ** https://github.com/nxtele/http-api-document/wiki/Number-Check-API-callback **
```json
{
    "messageId": "311950bba96d49b29eb89c9c3cdcd2c1-267371",
    "code": 0,
    "msg": "success",
    "batchNo": "801811903570",
    "phone": "84522291021",
    "data": {
        "basic": {
            "preCheck": "YES",
            "regionCode": "VN",
            "countryCode": "84",
            "nationalNumber": "522291021",
            "standNumber": "84522291021",
            "numberType": 2,
            "carrier": "Vietnamobile"
        },
        "live": {
            "validity": "UNKNOWN",
            "reachable": "UNKNOWN",
            "roaming": "UNKNOWN"
        }
    },
    "cost": {
        "price": 0.0100,
        "currency": "USD"
    }
}
```

 **返回参数说明** 

| 参数名    | 类型    | 说明                                       |
| :-------- | :------ | ------------------------------------------ |
| data      | json    | 请求结果                                   |
| messageId | string  | 消息id 唯一标识该条检测任务 长度不超过64位 |
| msg   | string  | 请求结果说明                               |
| code      | integer | 结果编码                                   |

 **失败返回** 

```json
{
    "msg": "messageId不合法",
    "code": 319,
    "data": {}
}
```

#### 错误代码

| code | msg|
| :--- | -------------------------------------------------- |
| 0    | 成功                                               |
| 88   | 请求失败                                            |
| 319  | messageId不合法                                     |
| 320  | messageId不属于当前客户                             |

