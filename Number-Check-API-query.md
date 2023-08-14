## 概要

- 号码检测查询接口[分页查询]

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
| page      | 是| integer  | 当前页号                                              |
| pageSize| 是   | integer    | 当前页数 ，每页最多100条                                        |
| date| 是   | string  | 日期 yyyy-MM-dd      ，最多查询14天内的检测记录                                     |
| messageId  | 否   | string  | 查询检测结果的messageId，业务id, 客户回执中推送 [精确查找]       |
| batchNo    | 否   | string  | 批次号，批次号batchNo和messageId不能同时为空 [批量查找]                                     |
| phone      | 否   | string  | 手机号                                          |
| appkey| 否| string| 应用appkey                                             |
#### 批次号batchNo和messageId不能同时为空
#### 请求示例

```json
{
    "batchNo": "101713775788",
    "page": 1,
    "date": "2023-08-12",
    "pageSize": 100
}
```

 **返回参数说明** 

| 参数名    | 类型    | 说明                                       |
| :-------- | :------ | ------------------------------------------ |
| data      | object  | 请求结果      说明如下                             |
| msg   | string  | 请求结果说明                               |
| code      | integer | 结果编码                                   |

**data**

| 参数名         | 类型    | 说明                                                         |
| :------------- | :------ | ------------------------------------------------------------ |
| page| integer | 当前页号                          |
| pageSize| integer | 当前页数                          |
| totalPage| integer | 总页数                         |
| totalSize| integer | 总条数                          |
| result| array[object]  | 检测结果 说明如下                       |

**result**

| 参数名         | 类型    | 说明                                                         |
| :------------- | :------ | ------------------------------------------------------------ |
| messageId      | string  | 消息id 最大长度为64位                                        |
| batchNo        | string  | 批次号                                                       |
| phone          | string  | 手机号                                                       |
| checkLevel| integer| 检测类型 1: 基础版; 4: 呼叫版 ; 5:HLR版                                                       |
| preCheck       | string  | 格式检查是否通过。 YES:通过;  NO:未通过                          |
| regionCode     | string  | 区号 iso                                                     |
| countryCode    | string  | 国码                                                         |
| nationalNumber | string  | 本地格式                                                     |
| standNumber    | string  | 标准格式                                                     |
| numberType     | integer | 号码类型。<br>0: 其它类型<br>1: 固定电话<br>2: 移动号码<br>3: 免费电话<br>4: VOIP号码<br>5: 机构/企业电话<br>6: 特殊私人号码<br>7: 语音信箱<br>8: 特殊限制号码|
| carrier        | string  | 运营商                                                       |
| price          | number  | 费用。精确到四位小数                                            |
| currency       | string  | 币种                                                         |

#### HRL检测额外字段返回
| 参数名         | 类型    | 说明                                                         |
| :------------- | :------ | ------------------------------------------------------------ |
| validity       | string  | 号码是否有效。 "YES": 是; "NO": 否; "UNKNOWN": 未知            |
| reachable      | string  | 设备是否在线。 "YES": 是; "NO": 否; "UNKNOWN": 未知            |
| roaming        | string  | 是否漫游中。   "YES": 是; "NO": 否; "UNKNOWN": 未知              |

#### 呼叫版检测额外字段返回
| 参数名         | 类型    | 说明                                                         |
| :------------- | :------ | ------------------------------------------------------------ |
| early          | string  | 是否响铃 "YES": 是; "NO": 否; "UNKNOWN": 未知                |
| answered       | string  | 是否接听 "YES": 是; "NO": 否; "UNKNOWN": 未知                |
| response       | string  | 响应状态。<br>bell: 响铃<br>music: 彩铃<br>busy: 用户忙<br>no_response: 用户无应答<br>invalid_number: 空号<br>not_available: 号码不可用<br>number_paused: 暂停使用<br>power_off: 关机<br>power_off_or_out_of_service: 关机或不在服务区<br>voicemail: 语音信箱<br>others: 暂时无法接通 |

 
 **成功返回1**
```json 
{
    "msg": "请求成功",
    "code": 0,
    "data": {
        "result": [
            {
                "standNumber": "84****",
                "preCheck": "YES",
                "batchNo": "101713775788",
                "checkLevel": 2,
                "numberType": 2,
                "roaming": "",
                "messageId": "33f7c158a4194abe9ccdf3eac34a8422-2",
                "reachable": "",
                "regionCode": "VN",
                "carrier": "Viettel",
                "phone": "8498****",
                "nationalNumber": "98****",
                "countryCode": "84",
                "price": 0,
                "currency": "VND",
                "validity": ""
            },
            {
                "standNumber": "8498****",
                "preCheck": "YES",
                "batchNo": "101713775788",
                "checkLevel": 2,
                "numberType": 2,
                "roaming": "",
                "messageId": "33f7c158a4194abe9ccdf3eac34a8422-2",
                "reachable": "",
                "regionCode": "VN",
                "carrier": "Viettel",
                "phone": "849****",
                "nationalNumber": "98****",
                "countryCode": "84",
                "price": 0,
                "currency": "VND",
                "validity": ""
            }
        ],
        "totalSize": 2,
        "totalPage": 1,
        "pageSize": 100,
        "page": 1
    }
}
```

**成功返回2**
```json
{
    "msg": "请求成功",
    "code": 0,
    "data": {
        "totalSize": 0,
        "result": [],
        "totalPage": 0,
        "pageSize": 100,
        "page": 1
    }
}
```


 **失败返回** 

```json
{
    "msg": "日期格式不正确[yyyy-MM-dd]",
    "code": 88,
    "data": {}
}
```

#### 错误代码

| code | msg|
| :--- | -------------------------------------------------- |
| 0    | 成功                                               |
| 88   | 请求失败 并返回具体的失败原因                        |
| 202| 应用不可用或appkey错误                                     |
| 210| 鉴权机制对应的客户信息与appkey对应的客户信息不一致                             |

