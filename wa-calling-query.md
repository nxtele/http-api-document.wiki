## 查询calling的流水记录

使用此接口查询calling的流水记录。

## 接口

- URL：`https://api2.nxcloud.com/api/wa/calling/query`
- Method：`POST`
- Content-Type：`application/json`
- 需要鉴权：`是`


## 鉴权机制

鉴权规则请参考地址：[API接口调用约定](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A)

## 请求参数

### header参数：

| **参数名** | **类型** | **必选** | **示例值**                       | **说明**                                                     |
| ---------- | -------- | -------- | -------------------------------- | ------------------------------------------------------------ |
| accessKey  | String   | 是       | fme2na3kdi3ki                    | 用户身份标识                                                 |
| ts         | String   | 是       | 1655710885431                    | 当前请求的时间戳（单位是毫秒），牛信服务端允许用户端请求最大时间误差为60秒 |
| bizType    | String   | 是       | 2                                | WhatsApp业务类型，取固定值“2”                                |
| action     | String   | 是       | mt                               | WhatsApp业务操作，取固定值“mt”                               |
| sign       | String   | 是       | 6e9506557d1f289501d333ee2c365826 | API入参参数签名，[签名算法](https://github.com/nxtele/http-api-document/wiki/API接口调用约定) |

### body参数：

| 参数名         | 类型   | 必选 | 示例值   | 说明                                            |
| -------------- | ------ | ---- | -------- | ----------------------------------------------- |
| appkey         | String | 是   | pem28kje | 应用appkey                                      |
| business_phone | String | 是   | 86133xxx | 商户的WhatsApp号码，需要带国码。如86158xxxx1795 |
| call_id        | String | 是   |          | call_id                                         |

#### 请求示例1

```json
{
    "appkey": "xxx",
    "business_phone": "xxx",
    "call_id": "outgoing:wacid.HBgNODYxMzc2MzMzOTA3MBUCABIYIDAyQ0JGREQyNkM1Qjg0ODI3NTU3Q0JBOEYwRUZEM0I3HBgMNjIyMTUwOTgwMzY2FQIAFTgA"
}
```

### 响应参数

| 参数名  | 类型   | 示例值  | 说明 |
| ------- | ------ | ------- | ---- |
| code    | String | 0       |      |
| message | String | Success |      |
| data    | Object |         |      |

#### data Object

| 参数名         | 类型          | 示例值   | 说明                                            |
| -------------- | ------------- | -------- | ----------------------------------------------- |
| app_id         | Integer       | 282      | 应用id                                          |
| business_phone | String        | 86133xxx | 商户的WhatsApp号码，需要带国码。如86158xxxx1795 |
| wabaId         | String        | 1        | waba_id                                         |
| calls          | Array[Object] |          | calls信息                                       |

#### calls   Array[Object]

| 参数名        | 类型    | 示例值    | 说明                                  |
| ------------- | ------- | --------- | ------------------------------------- |
| call_id       | String  | xxx       | String                                |
| from          | String  | xxx       | 拨打方号码                            |
| to            | String  | xxx       | 接听方号码                            |
| costs         | Object  |           | 费用信息                              |
| start_time    | String  |  1757915478         | 通话开始时间戳                        |
| end_time      | String  |   1757915479| 通话终止时间戳                        |
| record        | String  |     https:xxx      | 录音文件地址                          |
| call_duration | Integer | 20        | 通话时长/秒                           |
| fee_duration  | Integer | 24        | 计费时长/秒                           |
| bill_type     | String  | 6+6       | 计费方式6+6                           |
| end_direction | Integer | 0         | 挂断方：0主叫， 1被叫，2服务器,3 未知 |
| end_reason    | String  | Busy Here | 终止原因                              |

#### costs Object

| 参数名    | 类型    | 示例值 | 说明           |
| --------- | ------- | ------ | -------------- |
| direction | Integer | 1      | 1-呼出 0-呼入  |
| currency  | String  | USD    | 币种           |
| price     | Double  | 0.33   | 币种对应的费用 |

#### 响应示例1   记录存在

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "app_id": 282,
        "business_phone": "xxx",
        "wabaId": "xxx",
        "calls": [
            {
                "call_id": "outgoing:wacid.HBgNODYxMzc2MzMzOTA3MBUCABIYIDAyQ0JGREQyNkM1Qjg0ODI3NTU3Q0JBOEYwRUZEM0I3HBgMNjIyMTUwOTgwMzY2FQIAFTgA",
                "from": "xxx",
                "to": "xxx",
                "costs": [
                    {
                        "direction": 0,
                        "currency": "EUR",
                        "price": 0.080000
                    }
                ],
                "start_time": "1757915478",
                "end_time": "1757915509",
                "record": "https://hhd.xxx",
                "call_duration": 31,
                "fee_duration": 36,
                "bill_type": "6+6",
                "end_direction": 1,
                "end_reason": "NORMAL_CLEARING"
            }
        ]
    },
    "traceId": "0146fbd1aa46440fac0934bcc8343ca4"
}
```

#### 响应示例2  记录不存在

```json
{
    "code": 10014,
    "message": "Calling cdr not exist",
    "traceId": "7673af8320764892977efbb25e4077dc"
}
```

## 响应码说明

| code      | message                                             | 含义/解决办法                                                |
| --------- | --------------------------------------------------- | ------------------------------------------------------------ |
| 0         | Success                                             |                                                              |
| -1        | Failure                                             | 请联系技术人员排除问题                                       |
| 1000~100X | Authentication failed                               | 详情查看API鉴权部分                                          |
| 1100      | Customer does not exist / Status is unavailable     | 账号状态异常，联系业务人员处理账号问题                       |
| 1102      | Insufficient balance                                | 账号余额不足，请联系业务人员充值                             |
| 9000      | Request parameter error                             | 参数缺失，请检查必须的参数                                   |
| 9001      | System business error                               | 系统业务错误，请联系技术人员排除问题                         |
| 9002      | Phone number error                                  | 非法号码，请检查号码正确性                                   |
| 9003      | Customer APP does not exist / Status is unavailable | 应用状态异常（不存在/禁用），联系业务人员处理云平台应用创建/禁用问题 |
| 10003     | WhatsApp business phone is not bind app             | 该whatsapp号码未绑定应用，请联系业务人员处理应用和手机号绑定操作 |
| 10014     | Calling cdr not exist                               | Calling cdr不存在                                            |
