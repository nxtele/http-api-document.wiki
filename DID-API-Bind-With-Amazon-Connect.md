## 绑定Amazon Connect坐席，Connect did，被叫did，被叫号码

-   URL：`https://api2.nxcloud.com/did/openapi/amazon/bind`
-   Method：`POST`
-   Content-Type：`application/json`
-   需要鉴权：`是`

## 鉴权机制

鉴权规则请参考地址：[API 接口调用约定](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A)

## 请求参数

### header 参数：

| **参数名** | **类型** | **必选** | **示例值**                       | **说明**                                                                                       |
| ---------- | -------- | -------- | -------------------------------- | ---------------------------------------------------------------------------------------------- |
| accessKey  | String   | 是       | fme2na3kdi3ki                    | 用户身份标识                                                                                   |
| ts         | String   | 是       | 1655710885431                    | 当前请求的时间戳（单位是毫秒），牛信服务端允许用户端请求最大时间误差为 60 秒                   |
| bizType    | String   | 是       | 9                               | 业务类型，取固定值“9”                                                                         |
| action     | String   | 是       | didaws                        | 业务操作，取固定值“didaws”                                                                        |
| sign       | String   | 是       | 6e9506557d1f289501d333ee2c365826 | API 入参参数签名，[签名算法](https://github.com/nxtele/http-api-document/wiki/API接口调用约定) |

### body 参数：

| **参数名**      | **类型**        | **必选** | **示例值**         | **说明**                                   |
| --------------- | --------------- | -------- | ------------------ | ------------------------------------------ |
| connectNumber | String          | 是       | "62xxxxxxxxx"               | Amazon Connect 号码                |
| connectDid | String          | 是       | "62xxxxxxx"         | 牛信的DID，绑定Amazon Connect 号码         |
| callerDid | String          | 是       | "62xxxxxxxxx" | 牛信的DID，绑定终端被叫  |
| callee | String          | 是    | "62xxxxxxxxx" | 终端被叫 |
| expired | int | 否 | 120 | 过期时间（单位为秒）；60<expired<300；为空则默认300秒 |


## 请求示例

body（application/json） 参数：

```json
{
    "connectNumber": "6569651800",
    "connectDid": "6569651801",
    "callerDid": "6569651802",
    "Callee": "6569651803",
    "expired": 120
}
```

## 响应参数

| 参数名 | 类型       | 说明         |
| ------ | ---------- | ------------ |
| reqId | String     | 请求Id |
| code   | Integer    | 结果编码     |
| msg    | String     | 请求结果说明 |

## 响应示例

### 成功示例

```json
{
    "reqId": "dc20f2d0-1899-4541-9e94-15d164221c03",
    "code": 0,
    "msg": "OK"
}
```

### 失败示例

```json
{
    "reqId": "add6339f-cec1-4b19-b208-62dfaf9c8d48",
    "code": 2001,
    "msg": "请求的值不合法"
}
```

## 响应码说明

| code      | message        | 解决办法               |
| --------- | -------------- | ---------------------- |
| 0         | 请求成功       |                        |
| 1000~100X | 鉴权问题       | 详情查看 API 鉴权部分  |
| 2001      | 请求的值不合法 | 检查请求               |
| 2002~200X | 请求失败       | 请联系技术人员排除问题 |