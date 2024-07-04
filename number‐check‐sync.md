## 概要

- 号码检测提交接口[同步获得检测结果]

##### 单次请求一个号码

### 请求URL
`http://api2.nxcloud.com/api/number/check`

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
| phone      | 是   | string  | 请求检测的号码，**需要带国码**，例如: 852xxxxxxxxx,8527xxxxxxx [多个号码通过,分隔;并且同一批次中可检测不同国家的号码]                |
| batchNo    | 否   | string  | 批次号 标识同一批检测中的不同号码 如果没有则自动生成12位随机码，长度不可超过64位 |
| checkLevel | 否   | integer | 检测类型  不填默认为基础版;  1: 基础版 ; 5:HLR版 |
| drUrl      | 否   | string  | 检测结果回调地址 不填默认使用appkey对应的应用配置的回调地址，若应用也未配置回调地址，则不回调检测结果 |
| appkey     | 是   | string  | 应用appkey                                                   |
| sync       | 是   | integer  | 同步检测标识  1=同步检测获得结果 其他值则异步                                                   |

#### 请求示例

```json
{
    "phone": "234800001xxxxx",
    "batchNo": "700265316182",
    "checkLevel": 1,
    "drUrl": "http://my.callback.url/test",
    "appkey": "a1b2c3d4",
    "sync":1
}
```

 **成功返回 不存在错误号码**

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "requestId": "c1e35ae3fe0e4e12aa7fd6a9ed7e34eb",
        "batchNo": "701365618308",
        "failNumber": [],
        "basic": {
            "phone": "852*****83",
            "country": "HK",
            "numberType": "others",
            "operator": "Hong Kong Broadband Network (83440025)",
            "failCode": null,
            "failReason": null
        },
        "cost": {
            "price": 2.1200,
            "currency": "USD"
        }
    },
    "traceId": "db4547c416a14f6c94436f50b27cb70a"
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
    "message": "Sync check supports one phone",
    "traceId": "6e5d18b75d644e50a431114cd99dc2be"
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
| 207  | Phone count beyond the limit 5000                                    |
| 208| Customer app does not have quotation |
| 209| Phone number is invalid                                       |
| 210| Phone number repeat                              |
| -1   | Failure                                           |

