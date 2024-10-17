## 接口说明: 解绑已经绑定过的隐私号绑定关系

### 请求方式
- URL: `https://api.nxcloud.com/v1/pns/bind/lift`
- Method: `POST`
- Content-Type: `application/json`
- 是否需要鉴权: `是`

### 鉴权机制
- 鉴权规则参考地址: [API接口调用约定](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A)

### 请求参数说明
- #### Header参数

| 参数名    | 类型   | 必填 | 说明                                                         | 示例值        |
| --------- | ------ | ---- | ------------------------------------------------------------ | ------------- |
| accessKey | string | 是   | 用户的accessKey                                              | fme2na3kdi3ki |
| action    | string | 是   | 请求方法                                                     | bindAXB      |
| bizType   | string | 是   | [业务类型] 固定值 用来标识隐私号服务                         | 5             |
| ts        | string | 是   | 当前请求的时间戳（单位是毫秒），牛信服务端允许用户端请求最大时间误差为60秒 | 1655710885431 |
| sign      | string | 是   | API入参参数签名，[签名算法](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A) |               |

- #### Body 参数

| 参数名                  | 必填 | 类型   | 说明                                            |
| ----------------------- |----| ------ |-----------------------------------------------|
| bindId                  | 是  | string | 绑定接口绑定成功后返回的bindId                           |


### 返回参数说明

| 参数名    | 类型   | 说明                        |
| --------- | ------ | --------------------------- |
| code      | int    | 返回码，0代表成功，其他失败 |
| msg       | string | 返回码描述                  |
| requestId | string | 请求id                      |
| data      | Object | null                  |

### 请求示例
- CURL 格式
```
curl --location --request POST 'https://api.nxcloud.com/v1/pns/bind/lift' \
--header 'action: bindAxb' \
--header 'bizType: 5' \
--header 'accessKey: yyds' \
--header 'Content-Type: application/json' \
--header 'ts: 1728359394964' \
--header 'sign: d73f48559784e6c8b8c54ec9aa85bc1b' \
--data-raw '{
    "bindId": "feg65er4g6r5t4g654g64fg4g8"
}'
```

## 返回示例

```json
{
  "code": 0,
  "msg": "string",
  "requestId": "string",
  "data": {}
}
```