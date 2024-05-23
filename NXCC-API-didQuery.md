

查询坐席组和坐席的绑定关系 

-   URL：`https://api2.nxcloud.com/saas/cc/openapi/did/myUsefulNumber`
-   Method：`POST`
-   Content-Type：`application/json`
-   Required：`yes`



## 鉴权机制

鉴权规则请参考地址：[API 接口调用约定](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A)

## 请求参数

### header：

| **参数名** | **类型** | **必选** | **示例值**                       | **说明**                                                     |
| ---------- | -------- | -------- | -------------------------------- | ------------------------------------------------------------ |
| accessKey  | String   | Y        | fme2na3kdi3ki                    | 用户身份标识                                                 |
| ts         | String   | Y        | 1655710885431                    | 当前请求的时间戳（单位是毫秒），牛信服务端允许用户端请求最大时间误差为 60 秒 |
| bizType    | String   | Y        | 8                                | 业务类型，取固定值“8”                                        |
| action     | String   | Y        | cc                               | 业务操作，取固定值“cc”                                       |
| sign       | String   | Y        | 6e9506557d1f289501d333ee2c365826 | API 入参参数签名，[签名算法](https://github.com/nxtele/http-api-document/wiki/API) |

### body ：

| **参数名** | **类型** | **必选** | **示例值** | **说明**                       |
| ---------- | -------- | -------- | ---------- | ------------------------------ |
| tenantId   | Integer  | Y        | 144        | 团队ID, 从牛信页面查询到并配置 |
| sipNumber  | string   | Y        | NX10000001 | 坐席编号(唯一值)               |

## 请求示例

body（application/json）：

```json
{
    "tenantId": 144,
    "sipNumber": "NX10000001"
}
```

## 响应参数

| 参数名 | 类型    | 说明         |
| ------ | ------- | ------------ |
| code   | Integer | code         |
| data   | Object  | reponse data |
| msg    | String  | message      |



### 请求成功

- data 参数：

| 名称          | 类型           | 必选  | 约束 | 中文名 | 说明                                   |
| ------------- | -------------- | ----- | ---- | ------ | -------------------------------------- |
| callOutPrefix | string         | false | none |        | 呼出前缀                               |
| countryId     | integer(int64) | false | none |        | cc_country.id                          |
| countryName   | string         | false | none |        | cc_country.cname                       |
| gatewayId     | integer(int64) | false | none |        | 外部网关ID                             |
| number        | string         | false | none |        | 号码                                   |
| remark        | string         | false | none |        | 备注                                   |
| remoteIp      | string         | false | none |        | IP地址                                 |
| routerId      | string         | false | none |        | 路由id                                 |
| routerName    | string         | false | none |        | 路由名称                               |
| type          | integer(int32) | false | none |        | 号码类型 0 DID号码,-1 随机号码，1-路由 |



## 响应示例

### 成功示例

```json
{
    "reqId": "a23738fb613d889026fa2c8f4e4378f1",
    "code": 0,
    "msg": "Success",
    "data": [
        {
      		"callOutPrefix": "string",
      		"countryId": 0,
      		"countryName": "string",
      		"gatewayId": 0,
      		"number": "string",
      		"remark": "string",
      		"remoteIp": "string",
      		"routerId": "string",
      		"routerName": "string",
      		"type": 0
    	},
        {
            "callOutPrefix": "string",
      		"countryId": 0,
      		"countryName": "string",
      		"gatewayId": 0,
      		"number": "string",
      		"remark": "string",
      		"remoteIp": "string",
      		"routerId": "string",
      		"routerName": "string",
      		"type": 1
        }
    ]
}
```

### 失败示例

```json
{
  "reqId": "FFDD1791E22F4D9DBA967C245C58E544",
  "code": 1001,
  "msg": "Authorization Failed",
  "data": {}
}
```

## 响应码说明

| code      | message  | Resolution             |
| --------- | -------- | ---------------------- |
| 0         | 请求成功 |                        |
| 88        | 请求失败 | 请联系技术人员排除问题 |
| 99        | 系统错误 | 请联系技术人员排除问题 |
| 1000~100X | 鉴权失败 | 详情查看 API 鉴权部分  |
