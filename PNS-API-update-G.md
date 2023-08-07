## 接口说明，更新号码组

https://number.nxcloud.com/api/pns/

### 请求头

| 参数名    | 类型   | 必填 | 说明                                                         | 示例值        |
| --------- | ------ | ---- | ------------------------------------------------------------ | ------------- |
| accessKey | string | 是   | 用户的accessKey                                              | fme2na3kdi3ki |
| action    | string | 是   | 请求方法                                                     | updateGroup |
| bizType   | string | 是   | [业务类型] 固定值 用来标识隐私号服务                         | 5             |
| ts        | string | 是   | 当前请求的时间戳（单位是毫秒），牛信服务端允许用户端请求最大时间误差为60秒 | 1655710885431 |
| sign      | string | 是   | API入参参数签名，[签名算法](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A) |               |

### 请求体

| 参数名                  | 必填 | 类型   | 说明                                                   |
| ----------------------- | ---- | ------ | ------------------------------------------------------ |
| groupId | 是 | string | 号码组id |
| operateType | 是 | uint | 对G号码组的操作类型；0：添加号码，1：删除号码，2：全量替换号码 |
| phones | 是 | string | 电话号码，多个号码之间用英文逗号（,）分隔                    |



## 返回参数

| 参数名    | 类型   | 说明                        |
| --------- | ------ | --------------------------- |
| code      | int    | 返回码，0代表成功，其他失败 |
| msg       | string | 返回码描述                  |
| requestId | string | 请求id                      |



## 请求示例

### 请求url
https://number.nxcloud.com/api/pns/

### Header

| KEY       | VALUE                            |
| --------- | -------------------------------- |
| accessKey | sixgqophrnv4                     |
| ts        | 1670479632933                    |
| bizType   | 5                                |
| action    | updateGroup |
| sign      | faxxxxxxxxxxxxxxxxxxxxxxxxxxxxd4 |

### Body

```json
{
    "groupId": "6a7sd3402px21429s04",
    "operateType": 1,
    "phones": "85211111114,85235753351,85235753311"
}
```

## 返回示例

```json
{
  "code": 0,
  "msg": "success",
  "requestId": "1602248485121429504"
}
```