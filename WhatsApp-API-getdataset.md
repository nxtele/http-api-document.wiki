# 根据公共主页ID查询绑定的数据集列表
根据公共主页ID查询绑定的数据集列表。
- URL：`https://api2.nxcloud.com/v1/wa/m/ads/getdataset`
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
| bizType      | String       | 是           | 2                                | WhatsApp业务类型，取固定值“2”                      |
| action       | String       | 是           | getdataset                       | WhatsApp业务操作，取固定值“getdataset”            |
| sign         | String       | 是           | 6e9506557d1f289501d333ee2c365826 | API入参参数签名，[签名算法](https://github.com/nxtele/http-api-document/wiki/API接口调用约定) |

### body参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
**phone** | String | 是 | 86158xxx1795 | 商户的WhatsApp号码列表，需要带国码,如185xxx99
messaging_product | String | 是 | whatsapp | 发送消息的通道，应用于WhatsApp消息的发送时，值必须为“whatsapp”
version | String | 是 | v18.0 | 要调用的api版本
pageId  | String | 是 | 228279***1111 | 公共主页id

## 请求示例
body（application/json） 参数：
```
{
    "phone":"18506008399",
    "messaging_product":"whatsapp",
    "version":"v18.0",
    "pageId":"2282***693501"
}
```

## 响应参数

参数名 | 类型 | 说明
-- | -- | --
code | Integer | 结果编码
data | JsonObject | 请求结果
message | String | 请求结果说明

- data object参数：

参数名 | 类型 | 说明
-- | -- | --
data  | resultInfo object | 业务数据


- resultInfo object参数：

参数名 | 类型 | 说明
-- | -- | --
data| Array[datasetInfo]| 数据集列表


- datasetInfo bject参数：

参数名 | 类型 | 说明
-- | -- | --
id| String | 数据集id



## 响应示例
### 成功示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "data": [
      {
        "id": "7550****0826"
      }
    ]
  },
  "traceId": "a0385a44d8***8618a41438053e3"
}
```

### 失败示例
```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "error": {
      "message": "Unsupported get request. Object with ID '2282796436935012' does not exist, cannot be loaded due to missing permissions, or does not support this operation. Please read the Graph API documentation at https://developers.facebook.com/docs/graph-api",
      "type": "GraphMethodException",
      "code": 100.0,
      "error_subcode": 33.0,
      "fbtrace_id": "AruprN-fyPW5y8i13hstFDD"
    }
  },
  "traceId": "be00d0ad0cf2**2f3cf78e32f51"
}
```

## 响应码说明

code | message | 解决办法
-- | -- | --
0 | 请求成功 | 
400| 请求失败 | 请联系技术人员排除问题



