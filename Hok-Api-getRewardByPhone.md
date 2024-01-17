# 查询消息模板
通过API查询WhatsApp应用下的单个号码绑定的消息模板
- URL：`https://whats-dev.nxtele.com:7771/hok/nx-hok/team/getRewardByPhone`
- Method：`POST`
- Content-Type：`application/json`
- 需要鉴权：`是`
## 鉴权机制
鉴权规则请参考地址：[API接口调用约定](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A)
## 请求参数
### header参数：
| **参数名** | **类型** | **必选** | **示例值**               | **说明**                                                 |
| ------------ | ------------ | ------------ | -------------------------------- | ------------------------------------------------------------ |
| accessKey    | String       | 是           | fmexxx3ki                    | 用户身份标识                                                 |
| ts           | String       | 是           | 1655710885431                    | 当前请求的时间戳（单位是毫秒），牛信服务端允许用户端请求最大时间误差为60秒 |
| bizType      | String       | 是           | 2                                | WhatsApp业务类型，取固定值“2”                      |
| action       | String       | 是           | getRewardByPhone                 | WhatsApp业务操作，取固定值“getRewardByPhone”                     |
| sign         | String       | 是           | 6e95xxx826 | API入参参数签名，[签名算法](https://github.com/nxtele/http-api-document/wiki/API接口调用约定) |

### body参数：
参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
appkey| String | 是 | | 牛信云WhatsApp应用的appkey
**phone** | String | 是 | 86158xxx1795 | 队长的手机号
####  
## 请求示例
body（application/json） 参数：
```json
{
    "phone": "185xxx99",
    "appkey": "jh42xxxd434"
}
```

## 响应参数

参数名 | 类型 | 说明
-- | -- | --
code | Integer | 结果编码
data | JsonObject | 请求结果
message | String | 请求结果说明

- data JsonObject参数：

参数名 | 类型 | 说明
-- | -- | --
code  | int | 响应码。0表示成功，其他表示失败
message| string | 异常提示，成功时返回success
data  | rewardData | 业务数据
traceId | 追踪标识

- rewardData object参数：

参数名 | 类型 | 说明
-- | -- | --
leader_phone| string | 队长手机号
code| string | 组队码
rank| string | 组队等级，1表示1档；2表示2档，...
dt_event_time| string | 队长发起组队的时间，utc0



## 响应示例
### 成功示例
```json
{
    "code": 0,
    "message": "success",
    "data": {
        "leader_phone": "8617770033771",
        "code": "FC889DB7fE",
        "rank": 5,
        "dt_event_time": "2024/01/16 09:42:09"
    },
    "traceId": "74536b7cd8e54b489d81a8f88ddbced5"
}
```

### 号码不存在
```json
{
    "code": 0,
    "message": "success",
    "data": null,
    "traceId": "40093389e5ab48feb8439d1a456ed9f2"
}
```

### 失败示例
```json
{
    "code": 400,
    "message": "lack param phone.",
    "data": null,
    "traceId": "cc78f981b03447299b1391fac586a833"
}
```


## 响应码说明
code | message | 解决办法
-- | -- | --
0 | 请求成功 | 
-1 | 请求失败 | 请联系技术人员排除问题
1000~100X | 鉴权问题 | 详情查看API鉴权部分
9000 | 参数异常 | 参数遗漏，请检查必须的参数
9001 | 系统业务错误 | 请联系技术人员排除问题
9002 | 商户手机号错误 | 请确认商户号码是否属于whatsapp号码
9006 | 该whatsapp号码未绑定应用 | 请联系业务人员处理应用和手机号绑定操作