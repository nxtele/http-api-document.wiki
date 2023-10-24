# 发送消息
通过API发起多渠道的消息发送服务（目前支持渠道：SMS,VIBER）
- URL：`https://api2.nxcloud.com/message/mt`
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
| bizType      | String       | 是           | 7                                | Super API业务类型，取固定值“7”                      |
| action       | String       | 是           | mt                               | Super API业务操作，取固定值“mt”                     |
| sign         | String       | 是           | 6e9506557d1f289501d333ee2c365826 | API入参参数签名，[签名算法](https://github.com/nxtele/http-api-document/wiki/API接口调用约定) |

### body参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
appkey | String | 是 | pem28kje | 应用appkey
phones | Array| 是 | 86158xxxx1795 | 消息接收方的号码，需要带国码。如86158xxxx1795(目前最多支持批量发送2000个手机号)
message| JsonObject | 是 | [参照请求示例](#请求示例)| 消息类型，目前支持以下类型发送：<br> 1. `Text` 文本消息<br> 2. `Media` 媒体消息<br> 3. `Choice` 按钮选择消息<br> 4. `Card` 卡片消息<br> 5. `Carousel` 轮播消息<br> 6. `Location` 定位消息<br> 7. `List` 列表选择消息 <br> 
webhook| String| 否 | https://xxxx| 客户回调地址
priority| Array| 否 | SMS,VIBER,WHATSAPP | 渠道优先级，没有指定的话，默认推送所有开通的渠道。如果指定的话，按照指定的渠道逐个发送，直至发送成功。

#### 消息类型

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
message| Object| 是 | | 消息对象

- message object参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
[textMessage](#textMessage参数)| Object| 否 | [参照Text请求示例](#Text请求示例) | 文本消息，包含文本内容
[mediaMessage](#mediaMessage参数)| Object| 否 | [参照Media请求示例](#Media请求示例) | 媒体消息
[choiceMessage](#choiceMessage参数)| Object| 否 | [参照Choice请求示例](#Choice请求示例) | 按钮选择消息
[cardMessage](#cardMessage参数)| Object| 否 | [参照Card请求示例](#Card请求示例) | 卡片消息

- #### textMessage参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
text| String| 是 | Greetings from Super API. | 文本消息内容
***

- #### mediaMessage参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
[image](#image参数)| Object| 否 | - | 图片对象
[video ](#video参数)| Object| 否 | - | 视频对象
[file](#file参数)| Object| 否 | - | 文件对象

- #### image参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
url| String| 是 | - | 图片链接

- #### video参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
url| String| 是 | - | 视频链接
thumbnailUrl| String| 是 | - | 缩略图链接
videoSize| String| 是 | - | 视频大小
duration| String| 是 | - | 视频时长

- #### file参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
fileName| String| 是 | - | 文件名称
url| String| 是 | - | 文件链接
fileType| String| 是 | - | 文件类型

***

- #### choiceMessage参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
[textMessage](#textMessage参数)| Object| 是 | - | 文本对象，标题名称
[choices](#choices参数)| Object| 是 | - | Choice对象，包含按钮名称和按钮链接

- #### choices参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
[textMessage](#textMessage参数)| Object| 是 | - | 按钮文本对象
[urlMessage ](#urlMessage参数)| Object| 是 | - | 按钮链接对象

- #### urlMessage参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
title | String| 否 | - | 按钮title
url| String| 是 | - | 按钮链接

***

- #### cardMessage参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
title| String | 是 | - | 卡片标题
[mediaMessage ](#mediaMessage参数)| Object| 否 | - | 图片对象
[choices](#choices参数)| Object| 否 | - | Choice对象，包含按钮名称和按钮链接

***

## 请求示例

### Text请求示例

body（application/json） 参数：
```json
{
    "appkey": "bFzEKGAx",
    "phones": [
        "85298327630",
        "8618650810196"
    ],
    "message": {
        "textMessage": {
            "text": "Greetings from Super API."
        }
    }
}
```

### image请求示例

body（application/json） 参数：
```json
{
    "appkey": "TexxxP6",
    "phone": "791xxxxx730",
    "functionType": "image",
    "messageData": {
        "rateType": "Promotional",
        "image": "https://***.jpeg"
    }
}
```

### text_image请求示例

body（application/json） 参数：
```json
{
    "appkey": "TexxxP6",
    "phone": "791xxxxx730",
    "functionType": "text_image",
    "messageData": {
        "rateType": "Promotional",
        "text": "Your code is 989724.",
        "image": "https://***.jpeg"
    }
}
```

### text_image_button请求示例

body（application/json） 参数：
```json
{
    "appkey": "TexxxP6",
    "phone": "791xxxxx730",
    "functionType": "text_image_button",
    "messageData": {
        "rateType": "Promotional",
        "text": "Your code is 989724.",
        "image": "https://***.jpeg",
        "buttonText": "Click me",
        "buttonLink": "http://www.viber.com"
    }
}
```

### text_button请求示例

body（application/json） 参数：
```json
{
    "appkey": "TexxxP6",
    "phone": "791xxxxx730",
    "functionType": "text_button",
    "messageData": {
        "rateType": "Promotional",
        "text": "Your code is 989724.",
        "buttonText": "Click me",
        "buttonLink": "http://www.viber.com"
    }
}
```

### file请求示例

body（application/json） 参数：
```json
{
    "appkey": "TexxxP6",
    "phone": "791xxxxx730",
    "functionType": "file",
    "messageData": {
        "rateType": "Transactional",
        "fileType": "pdf",
        "fileName": "fileName.pdf",
        "fileLink": "https://***.pdf"
    }
}
```

### video请求示例

body（application/json） 参数：
```json
{
    "appkey": "TexxxP6",
    "phone": "791xxxxx730",
    "functionType": "video",
    "messageData": {
        "rateType": "Promotional",
        "thumbnail": "https://***.jpeg",
        "videoSize": 882472,
        "duration": 15,
        "videoLink": "https://***.mp4"
    }
}
```

### video_text请求示例

body（application/json） 参数：
```json
{
    "appkey": "TexxxP6",
    "phone": "791xxxxx730",
    "functionType": "video_text",
    "messageData": {
        "rateType": "Promotional",
        "thumbnail": "https://***.jpeg",
        "videoSize": 882472,
        "duration": 15,
        "videoLink": "https://***.mp4",
        "text": "Your code is 989724."
    }
}
```

### video_text_button请求示例

body（application/json） 参数：
```json
{
    "appkey": "TexxxP6",
    "phone": "791xxxxx730",
    "functionType": "video_text_button",
    "messageData": {
        "rateType": "Promotional",
        "thumbnail": "https://***.jpeg",
        "videoSize": 882472,
        "duration": 15,
        "videoLink": "https://***.mp4",
        "text": "Your code is 989724.",
        "buttonText": "button text"
    }
}
```

## 响应示例

### 成功示例
```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "requestId": "b81e8e9fcbbb422a813863e903de94bd"
    },
    "traceId": "77f8709b545f4fee93fd7f098be9df04"
}
```

### 失败示例
```json
{
    "code": -1,
    "message": "Failure",
    "traceId": "77f8709b545f4fee93fd7f098be9df04"
}
```

## 响应码说明

code | message | 解决办法
-- | -- | --
0 | Success | 
-1 | Failure | 请联系技术人员排除问题
1000~100X | Authentication failed | 详情查看API鉴权部分
1100 | Customer does not exist / Status is unavailable | 账号状态异常，联系业务人员处理账号问题
1102 | Insufficient balance | 账号余额不足，请联系业务人员充值
9000 | Request parameter error | 参数缺失，请检查必须的参数
9001 | System business error | 系统业务错误，请联系技术人员排除问题
9002 | Phone number error | 非法号码，请检查号码正确性
9003 | Customer APP does not exist / Status is unavailable | 应用状态异常，联系业务人员处理云平台应用创建/禁用问题
9004 | Customer APP does not have quotation | 应用报价缺失，联系业务人员处理应用报价问题
9005 | Missing customer APP routes | 应用路由缺失，请联系技术人员排查路由
9999 | Unknown error | 请联系技术人员排除问题

# 附录

## 文件类型列表
File Type | File Formats | Max File Size
-- | -- | --
Documents | .doc, .docx, .rtf, .dot, .dotx, .odt ,odf, .fodt, .txt, .info | 200MB
PDF | .pdf, .xps, .pdax, .eps  | 200MB
Spreadsheet | .xls, .xlsx, .ods, .fods, .csv, .xlsm, .xltx | 200MB

说明：`例如.doc格式，fileType填写doc；.xls格式，fileType填写xls`

## 模板说明
1. 强制模板发送国家：俄罗斯(`RU`)，乌克兰(`UK`)，白俄罗斯(`BY`)
2. 计费规则：对于`text`类型消息，必须匹配Viber注册审核成功的模板，匹配成功，`Transactional`计费；匹配失败，`Promotional`计费。

## 会话说明
1. 会话开启
- 当终端用户主动发起对话，此时您发送会话类型的消息，将触发一个24小时的会话窗口
2. 会话限制
- 在终端用户没有回应的情况下，最多连续发送5条会话类型消息。
- 单个会话限于向用户发送60条信息。
- 在达到60条信息的限制后，会话结束；如果用户回应，此时再发会话消息，一个新的会话将开始。
3. 会话计费
- 开启会话，第一条会话消息按`Session`计费，后续会话期内`Session`消息不计费。
- 没有开启会话的情况下，发会话消息统一都按`Promotional`计费。
