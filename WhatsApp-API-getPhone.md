# 号码信息查询
通过API查询WhatsApp的号码信息查询
- URL：`https://api2.nxcloud.com/api/wa/getPhone`
- Method：`POST`
- Content-Type：`multipart/form-data`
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
| action       | String       | 是           | getPhone                               | WhatsApp业务操作，取固定值“getPhone”                     |
| sign         | String       | 是           | 6e9506557d1f289501d333ee2c365826 | API入参参数签名，[签名算法](https://github.com/nxtele/http-api-document/wiki/API接口调用约定) |

### body参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
appkey| String | 是 | | 牛信云WhatsApp应用的appkey
business_phones | String | 是 | 86158xxxx1795 | 商户的WhatsApp号码列表，需要带国码，多个号码以“, ”分隔。如8613***000,8613***001
messaging_product | String | 是 | whatsapp | 发送消息的通道，应用于WhatsApp消息的发送时，值必须为“whatsapp”


## 请求示例
body（application/json） 参数：
```json
{
    "business_phones": "8613***000,8613***001",
    "appkey": "jh42**d434",
    "messaging_product": "whatsapp"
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
business_phones | array[business_phone object]| 号码信息序列，对于只有1个号码的响应消息，包含1个phone object。

- business_phone object参数：

参数名 | 类型 | 说明
-- | -- | --
display_phone_number | string | 注册WhatsApp的号码
quality_rating       | string | 号码质量枚举 枚举值: GREEN: 高质量；YELLOW:中质量；RED:低质量 ；UNKNOW:质量未知
verified_name        | string | 号码的显示名
name_status          | string | 名称审核状态枚举 枚举值: APPROVED: 名称尚未获得批准。 NONE: 没有可用证书 AVAILABLE_WITHOUT_REVIEW: 可下载电话号码的证书，而且无需进行审核，即可使用显示名 DECLINED: 名称尚未获得批准。您不能下载证书 EXPIRED: 您的证书已过期，不可再下载 PENDING_REVIEW: 您的名称请求正在审核中。您不能下载证书
status               | string | 号码状态枚举 枚举值: PENDING, DELETED, MIGRATED, BANNED, RESTRICTED, RATE_LIMITED, FLAGGED, CONNECTED,DISCONNECTED,UNKNOWN, UNVERIFIED
current_limit        | string | 商户发起会话24小时限制等级枚举 枚举值: TIER_1K: 1 千位客户/24 小时 TIER_10K: 1 万位客户/24 小时 TIER_100K: 10万位客户/24 小时TIER_50: 50 位客户/24 小时 TIER_250: 250 位客户/24 小时 TIER_UNLIMITED: 不适用
code_verification_status | string | 号码验证状态枚举 枚举值: NOT_VERIFIED: 未验证 VERIFIED: 已验证

## 响应示例
### 成功示例
```json
{
    "code": 0,
    "data": {
        "86***24": [
            {
                "display_phone_number": "+86 *** **** **24",
                "quality_rating": "GREEN",
                "name_status": "APPROVED",
                "verified_name": "GLORY JACK",
                "new_name_status": "APPROVED",
                "id": "11******81",
                "code_verification_status": "VERIFIED",
                "current_limit": "",
                "waba_id": "10*****6",
                "status": "CONNECTED",
                "register_status": 5
            }
        ],
        "1***99": [
            {
                "display_phone_number": "+1 ***99",
                "quality_rating": "GREEN",
                "name_status": "APPROVED",
                "verified_name": "Glory HK",
                "new_name_status": "NONE",
                "id": "100***131",
                "code_verification_status": "NOT_VERIFIED",
                "current_limit": "",
                "waba_id": "10***25",
                "status": "CONNECTED",
                "register_status": 5
            }
        ]
    },
    "message": "请求成功"
}
```

### 失败示例
```json
{
    "code": -1,
    "message": "请求失败",
    "data": null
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

## 媒体文件格式说明
媒体类型 | 支持的格式 | 最大文件大小限制
-- | -- | --
image | image/jpeg, image/png<br> * Images must be 8-bit, RGB or RGBA | 5MB
audio | audio/aac, audio/mp4, audio/mpeg, audio/amr, audio/ogg (only opus codecs, base audio/ogg is not supported) | 16MB
video | video/mp4, video/3gp<br> *only H.264 video codec and AAC audio codec is supported.<br> *support videos with a single audio stream or no audio stream. | 16MB
document | text/plain, application/pdf, application/vnd.ms-powerpoint, application/msword, application/vnd.ms-excel, application/vnd.openxmlformats-officedocument.wordprocessingml.document,application/vnd.openxmlformats-officedocument.presentationml.presentation,application/vnd.openxmlformats-officedocument.spreadsheetml.sheet | 100MB
sticker | image/webp | 100KB


