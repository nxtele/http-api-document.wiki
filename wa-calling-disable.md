## 禁用商户号码的calling能力

使用此接口启用禁用号码的calling能力。

### 接口

- URL：`https://api2.nxcloud.com/api/wa/calling/disable`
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
| bizType    | String   | 是       | 2                                | WhatsApp业务类型，取固定值"2"                                |
| action     | String   | 是       | mt                               | WhatsApp业务操作，取固定值"mt"                               |
| sign       | String   | 是       | 6e9506557d1f289501d333ee2c365826 | API入参参数签名，[[签名算法](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A)](https://github.com/nxtele/http-api-document/wiki/API接口调用约定)                               |


### body参数：

| 参数名         | 类型   | 必选 | 示例值   | 说明                                            |
| -------------- | ------ | ---- | -------- | ----------------------------------------------- |
| appkey         | String | 是   | pem28kje | 应用appkey                                      |
| business_phone | String | 是   | 86133xxx | 商户的WhatsApp号码，需要带国码。如86158xxxx1795 |

#### 请求示例1

```json
{
    "appkey": "xxx",
    "business_phone": "xxx"
}
```

### 响应参数

| 参数名  | 类型   | 示例值  | 说明 |
| ------- | ------ | ------- | ---- |
| code    | String | 0       |      |
| message | String | Success |      |
| data    | Object |         |      |

#### data Object

| 参数名         | 类型    | 示例值 | 说明                         |
| -------------- | ------- | ------ | ---------------------------- |
| disabled       | Boolean | true   | true禁用成功/  false禁用失败 |
| business_phone | String  |  xxx      | 商户号                       |

#### 响应示例1  

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "disabled": true,
        "business_phone": "xxx"
    },
    "traceId": "97176a1d20494c9380c218b202d56282"
}
```

#### 响应示例1  

```json
{
    "code": 10003,
    "message": "WhatsApp business phone is not bind app",
    "traceId": "dfc3f3a9be3d4b089aadf5e8374c0a9b"
}
```
