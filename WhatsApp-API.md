# WhatsApp-API

## 下发消息

接口描述：
- 通过API发起WhatsApp号码消息发送服务

请求URL：http://api2.nxcloud.com/api/wa/mtSend

请求方式： ｜Method: POST ｜ Content-Type: application/json |

鉴权机制

鉴权规则请参考地址：[API接口调用约定](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A)

![image](https://user-images.githubusercontent.com/44224906/189085487-d2f1eb39-0952-49e6-85c5-72da7a1cc614.png)

调用API接口时请求头Header中必须传入的参数：

| **参数名称** | **参数类型** | **是否必填** | **示例值**                       | **参数描述**                                                 |
| ------------ | ------------ | ------------ | -------------------------------- | ------------------------------------------------------------ |
| accessKey    | String       | 是           | fme2na3kdi3ki                    | 用户身份标识                                                 |
| ts           | String       | 是           | 1655710885431                    | 当前请求的时间戳（单位是毫秒），牛信服务端允许用户端请求最大时间误差为60秒 |
| bizType      | String       | 是           | 2                                | [业务类型] 固定值 whatsapp业务                          |
| action       | String       | 是           | mtSend                      | 固定值 用来标识下发消息                                   |
| sign         | String       | 是           | 6e9506557d1f289501d333ee2c365826 | API入参参数签名，[签名算法](https://github.com/nxtele/http-api-document/wiki/API接口调用约定) |

请求Body：

参数名 | 必选 | 类型 | 说明
-- | -- | -- | --
appkey | 是 | string | 应用appkey
channel | 是 | string | 发送消息的通道，应用于 WhatsApp 消息的发送时，值必须为“whatsApp”
from | 是 | string | 消息发送方 WhatsApp 号码，比如通道号码 18506008399
to | 是 | string | 消息接收方的 WhatsApp 号码，需要带国码。 如 8615820431795
type | 是 | string | 消息类型：text，template，不同的消息类型，按各自参数设置

消息类型：

- 文本消息，type=text

参数名 | 必选 | 类型 | 说明
-- | -- | -- | --
preview_url | 否 | boolean | 是否开启 URL 预览，设置为 true 为开启预 览，设置为 false 为关闭预览。URL 需是以 http://或者https://开头，后续以域名表达 的链接地址信息（不识别以 IP 地址表达的 链接地址）。URL 预览是 WhatsApp 客户端 支持的消息呈现功能
text | 否 | json | 发送消息的通道，应用于 WhatsApp 消息的发送时，值必须为“whatsApp”

text：

参数名 | 必选 | 类型 | 说明
-- | -- | -- | --
body | 是 | string | 文本消息体，可以包含 URL 或者格式化标 识。 格式化标识说明如下： 加粗：*需要加粗的文字*，如 Your total is *$10.50*. 斜体：_需要斜体的文字_，如 Your total is _$10.50_. 划线：~需要划线的文字~，如 Your total is ~$10.50~.

- 模板消息，type=template

参数名 | 必选 | 类型 | 说明
-- | -- | -- | --
template | 否 | json | 模板消息内容

template：

参数名 | 必选 | 类型 | 说明
-- | -- | -- | --
name | 是 | string | 模板名称
language_code | 否 | string | 语言代码，默认值：en_US
template_params | 否 | array | 对应模板中的可替换参数序列的值序列

template_params：

参数名 | 必选 | 类型 | 说明
-- | -- | -- | --
value | 否 | string | 对应占位符内容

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




