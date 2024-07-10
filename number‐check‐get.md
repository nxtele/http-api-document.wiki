## 概要

- 号码检测提交接口[同步获得检测结果]

##### 单次请求一个号码

### 请求URL
`http://api2.nxcloud.com/api/number/check/get`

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
| phone      | 是   | string  | 请求检测的号码，**需要带国码**，只能填一个号码               |
| batchNo    | 否   | string  | 批次号 标识同一批检测中的不同号码 如果没有则自动生成12位随机码，长度不可超过64位 |
| checkLevel | 否   | integer | 检测类型  不填默认为基础版;  1: 基础版 ; |
| appkey     | 是   | string  | 应用appkey                                                   |

#### 请求示例

```json
{
    "phone": "234800001xxxxx",
    "checkLevel": 1,
    "appkey": "a1b2c3d4"
   
}
```
 **返回参数说明** 

| 参数名    | 类型    | 说明                                       |
| :-------- | :------ | ------------------------------------------ |
| data      | object| 请求结果                                   |
| message| string  | 请求结果说明                               |
| code      | integer | 结果编码                                   |

**data**

| 参数名    | 类型    | 说明                                       |
| :-------- | :------ | ------------------------------------------ |
| requestId | string  | 业务id 唯一标识该条检测任务 长度不超过64位  |
| batchNo   | string  | 批次号 用户主动输入或者系统自动生成        |
| cost| object  | 费用信息，结构见下方说明                                      |
| basic| object  | 基础检测结果信息，结构见下方说明                                      |

**cost**

| 参数名         | 类型    | 说明                                                         |
| :------------- | :------ | ------------------------------------------------------------ |
| price          | number  | 费用。精确到四位小数                                            |
| currency       | string  | 币种                                                         |

**basic** 

| 参数名         | 类型    | 说明                                                         |
| :------------- | :------ | ------------------------------------------------------------ |
| phone          | string  | 手机号                                                       |
| country| string  | 区号 iso                                                     |
| numberType     | string| 号码类型。mobile , others,invalid|
| operator| string  | 运营商                                                       |
| failCode| string  | 检测失败的code编码                                |
| failReason| string  | 检测失败的原因                 |


 **成功返回 不存在错误号码**

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "requestId": "d62beedc7f4f47fabbbda5de68a5e67c",
        "batchNo": "401593206904",
        "basic": {
            "phone": "133xxx",
            "country": "US",
            "numberType": "mobile",
            "operator": "xxx Telecom",
            "failCode": null,
            "failReason": null
        },
        "cost": {
            "price": 2.0000,
            "currency": "USD"
        }
    },
    "traceId": "da9426b6242445d19d6921d7a573069b"
}
```

 **成功返回 存在错误号码**

```json
{
    "code": 209,
    "message": "Phone number is invalid",
    "traceId": "0c33e320de98441a87a53021546f0eed"
}
```

 **成功返回 同步检测只支持单个号码**

```json
{
    "code": 220,
    "message": "Only one phone number is supported for detection",
    "traceId": "6e5d18b75d644e50a431114cd99dc2be"
}
```

 **失败返回** 

```json
{
    "code": 203,
    "message": "Appkey not available or incorrect"
}
```


#### 错误代码

| code | message|
| :--- | -------------------------------------------------- |
| 0    | Success|
| 201  | Appkey missed                                     |
| 202  | Phone missed                          |
| 203  | Appkey not available or incorrect                      |
| 204  | CheckLevel illegal                                   |
| 205  | DrUrl length beyond the limit 255                                  |
| 206  | BatchNo length beyond the limit 64                              |
| 208| Customer app does not have quotation |
| 209| Phone number is invalid                                       |
| 210| Phone number repeat                              |
| 220| Only one phone number is supported for detection                             |
| -1   | Failure                                           |

