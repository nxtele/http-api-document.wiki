# 发送消息
通过API发起WhatsApp号码消息发送服务
- URL：`https://api2.nxcloud.com/api/wa/mt`
- Method：`POST`
- Content-Type：`applicatin/json`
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
| action       | String       | 是           | mt                               | WhatsApp业务操作，取固定值“mt”                     |
| sign         | String       | 是           | 6e9506557d1f289501d333ee2c365826 | API入参参数签名，[签名算法](https://github.com/nxtele/http-api-document/wiki/API接口调用约定) |

### body参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
appkey | String | 是 | pem28kje | 应用appkey
business_phone | String | 是 | 86158xxxx1795 | 消息发送方的WhatsApp号码，需要带国码。如86158xxxx1795
messaging_product | String | 是 | whatsapp | 发送消息的通道，应用于WhatsApp消息的发送时，值必须为“whatsapp”
recipient_type | String | 是 | individual | 消息接收方类型，应用于WhatsApp消息的发送时，值必须为“individual”
to | String | 是 | 86158xxxx1795 | 消息接收方的WhatsApp号码，需要带国码。如86158xxxx1795
type | String | 是 | text | 支持以下消息类型的发送：<br> 1. text 文本<br> 2. image 图片<br> 3. video 视频<br> 4. audio 音频<br> 5. document 文档<br> 6. location 位置<br> 7. sticker 贴图表情<br> 8. template 模板<br>

#### 消息类型

1. 文本消息参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
text | JsonObject| 否 | - | 文本消息内容，type=text必填

- text object参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
body | String | 是 | Your total is | 文本消息体，可以包含 URL 或者格式化标 识。 格式化标识说明如下： 加粗：*需要加粗的文字*，如 Your total is *$10.50*. 斜体：_需要斜体的文字_，如 Your total is _$10.50_. 划线：~需要划线的文字~，如 Your total is ~$10.50~.
preview_url | boolean | 否 | false | 是否开启 URL 预览，`设置为 true 为开启预 览，设置为 false 为关闭预览。URL 需是以http://或者https://开头，后续以域名表达 的链接地址信息（不识别以 IP 地址表达的 链接地址）。URL 预览是 WhatsApp 客户端 支持的消息呈现功能`

***

2. 图片消息参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
image | JsonObject| 否 | - | 图片消息内容，type=image必填

- image object参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
link | String | 否（与id 二选一） | - | 图片的URL链接。必须是 HTTP/HTTPS URLs。
id | String | 否（与link 二选一） | - | 图片的存储ID，通过Media接口上传文件后获得。
caption | String | 否 | - | 图片描述

***

3. 视频消息参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
video | JsonObject| 否 | - | 视频消息内容，type=video必填

- video object参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
link | String | 否（与id 二选一） | - | 视频文件的URL链接。必须是 HTTP/HTTPS URLs。
id | String | 否（与link 二选一） | - | 视频文件的存储ID，通过Media接口上传文件后获得。
caption | String | 否 | - | 视频描述

***

4. 音频消息参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
audio | JsonObject| 否 | - | 音频消息内容，type=audio必填

- audio object参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
link | String | 否（与id 二选一） | - | 音频文件的URL链接。必须是 HTTP/HTTPS URLs。
id | String | 否（与link 二选一） | - | 音频文件的存储ID，通过Media接口上传文件后获得。

***

5. 文档消息参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
document | JsonObject| 否 | - | 文档消息内容，type=document必填

- document object参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
link | String | 否（与id 二选一） | - | 文档文件的URL链接。必须是 HTTP/HTTPS URLs。
id | String | 否（与link 二选一） | - | 文档文件的存储ID，通过Media接口上传文件后获得。
filename | String | 否 | - | 文档文件名称。

***

6. 位置消息参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
location | JsonObject| 否 | - | 位置消息内容，type=location必填

- location object参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
longitude | Double | 是 | - | 经度信息。
latitude | Double | 是 | - | 维度信息。
name | String | 否 | - | 位置的名称。
address | String | 否 | - | 位置的详细地址信息。

7. 贴图表情消息参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
sticker | JsonObject| 否 | - | 贴图表情消息内容，type=sticker必填

- sticker object参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
link | String | 否（与id 二选一） | - | 贴图表情文件的URL链接。必须是 HTTP/HTTPS URLs。
id | String | 否（与link 二选一） | - | 贴图表情文件的存储ID，通过Media接口上传文件后获得。

***

8. 模板消息参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
template | JsonObject| 否 | - | 模板消息内容，type=template必填

- template object参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
name | String | 是 | - | 模板名称。
language | JsonObject | 是 | - | 模板语言设置信息。
components | array[component JsonObject] | 否 | - | 模板内组件的变量设置信息序列。

- language object参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
code | String | 是 | - | 语言代码，参照支持的模板语言。
policy | String | 是 | deterministic | 固定值为deterministic。

- component object参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
type | String | 是 | - | 组件类型，可以是header，body，button <br> 1）当type=header时，设置模板头部的变量信息；
2）当type=body时，设置模板内容的变量信息；
3）当type=button时，设置模板按钮的变量信息
policy | String | 是 | deterministic | 固定值为deterministic。

请求示例

- 文本消息
```json
{
    "appkey": "f543xxx",
    "channel": "whatsApp",
    "from": "185xxxxxxxx",
    "to": "86176xxxxxxxx",
    "type": "text",
    "preview_url": false,
    "text": {
        "body": "text test[NXCloud]"
    }
}
```

- 模板消息
```json
{
    "appkey": "f543xxx",
    "channel": "whatsApp",
    "from": "185xxxxxxxx",
    "to": "86176xxxxxxxx",
    "type": "template",
    "template": {
        "name": "web_test1",
        "template_params": [
            {
                "value": "David"
            },
            {
                "value": "20220825"
            }
        ],
        "language_code": "en_US"
    }
}
```

返回参数说明

参数名 | 类型 | 说明
-- | -- | --
code | integer | 结果编码
data | json | 请求结果
message | string | 请求结果说明

data
参数名 | 类型 | 说明
-- | -- | --
message_id | string | 消息id

返回成功示例
```json
{
    "code": 0,
    "data": {
        "message_id": "gBGHhhdgYFCBnwIJgSKmYC98B1BD"
    },
    "message": "请求成功"
}
```

返回失败示例
```json
{
    "code": -1,
    "message": "请求失败",
    "data": null
}
```

错误码说明

code | message | 解决办法
-- | -- | --
0 | 请求成功 | 
-1 | 请求失败 | 请联系技术人员排除问题
1000~ | 鉴权问题 | 详情查看API鉴权部分
9000 | 参数异常 | 参数遗漏，请检查必须的参数
9001 | 系统业务错误 | 请联系技术人员排除问题
9002 | 商户手机号错误 | 请联系业务人员处理应用和手机号绑定操作
9003 | 应用不存在/不可用 | 联系业务人员处理云平台应用创建/禁用问题
9004 | 应用没有对应国家报价 | 联系业务人员处理应用报价问题
9005 | 账号余额不足 | 请联系业务人员充值




