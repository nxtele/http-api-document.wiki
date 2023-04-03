# 发送消息
通过API发起WhatsApp号码消息发送服务
- URL：`https://api.nxcloud.com/saas/wa/send`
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
type | String | 是 | text | 支持以下消息类型的发送：<br> template 模板<br>

#### 消息类型

模板消息参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
template | JsonObject| 否 | [参照请求示例](#模板消息请求示例)  | 模板消息内容，type=template必填

- template object参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
name | String | 是 | - | 模板名称。
language | JsonObject | 是 | - | 模板语言设置信息。
components | array[component JsonObject] | 否 | - | 模板内组件的变量设置信息序列。

- language object参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
code | String | 是 | - | 语言代码，[参照支持的模板语言](#模板语言)。
policy | String | 是 | - | 固定值为deterministic。

- component object参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
type | String | 是 | - | 组件类型，可以是header，body，button <br> 1）当type=header时，设置模板头部的变量信息；<br>2）当type=body时，设置模板内容的变量信息；<br>3）当type=button时，设置模板按钮的变量信息
sub_type | String | 否 | - | 所创建的按钮类型，仅type=button时为必须，可以是url, quick_reply。type为其它类型时无该项。
index | String | 否 | - | 按钮的位置索引，仅type=button时为必须，仅type=button时为必须，按钮的序号，值域是0-2。
parameters | array[parameter JsonObject] | 否 | - | 组件参数列表。

- parameter object参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
type | String | 是 | - | 其中：<br>1）当component object的 type=header时，可以为text，image，video，document；<br>2）当component object的 type=body时，取值为text； <br>3）当component object的 type=button且sub_type=url时，取值为text；当component object的 type=button且sub_type= quick_reply时，取值为payload
text | String | 否 | - | 仅type= text时为必须，设置对应参数的文本内容。type为其它类型时无该项
payload | String | 否 | - | 仅type= payload时为必须，设置对应参数的负载内容，payload object定义参照视频消息。type为其它类型时无该项
image | JsonObject | 否 | - | 仅type= image时为必须，设置对应参数的图片内容，image object定义参照图片消息。type为其它类型时无该项
video | JsonObject | 否 | - | 仅type= video时为必须，设置对应参数的视频内容，video object定义参照视频消息。type为其它类型时无该项
document | JsonObject | 否 | - | 仅type= document时为必须，设置对应参数的文档内容，document object定义参照文档消息。type为其它类型时无该项

## 请求示例

### 模板消息请求示例
- 模板消息（参数模板消息）

body（application/json） 参数：
```json
{
    "appkey": "f543ertg",
    "business_phone": "185xxxx8399",
    "messaging_product": "whatsapp",
    "recipient_type": "individual",
    "to": "86136xxxx9759",
    "type": "template",
    "template": {
		"name": "text_template",
		"language": {
			"code": "en_US",
			"policy": "deterministic"
		},
		"components": [
			{
				"type": "body",
				"parameters": [
					{
						"type": "text",
						"text": "David"
					},
					{
						"type": "text",
						"text": "B520"
					}
				]
			}
		]
	}
}
```

- 模板消息（行动号召消息）

body（application/json） 参数：
```json
{
    "appkey": "f543ertg",
    "business_phone": "185xxxx8399",
    "messaging_product": "whatsapp",
    "recipient_type": "individual",
    "to": "86136xxxx9759",
    "type": "template",
    "template": {
		"name": "tempalte_media_button_1",
		"language": {
			"code": "en_US",
			"policy": "deterministic"
		},
		"components": [
			{
				"type": "body",
				"parameters": [
					{
						"type": "text",
						"text": "David"
					}
				]
			},
			{
				"type": "header",
				"parameters": [
					{
						"type": "image",
						"image":{
							"link": "http://www.yjz8.cn/xx/1.png"
						}
					}
				]
			},
			{
				"type": "button",
				"sub_type": "url",
				"index": "0",
				"parameters": [
					{
						"type": "text",
						"text": "a"
					}
				]
			}
		]
	}
}
```

- 模板消息（快速回复消息）

body（application/json） 参数：
```json
{
    "appkey": "f543ertg",
    "business_phone": "185xxxx8399",
    "messaging_product": "whatsapp",
    "recipient_type": "individual",
    "to": "86136xxxx9759",
    "type": "template",
    "template": {
		"name": "xy_button_tempalte",
		"language": {
			"code": "en_US",
			"policy": "deterministic"
		},
		"components": [
			{
				"type": "header",
				"parameters": [
					{
						"type": "text",
						"text": "header"
					}
				]
			},
			{
				"type": "button",
				"sub_type": "quick_reply",
				"index": "0",
				"parameters": [
					{
						"type": "payload",
						"payload": "text1"
					}
				]
			},
			{
				"type": "button",
				"sub_type": "quick_reply",
				"index": "1",
				"parameters": [
					{
						"type": "payload",
						"payload": "text2"
					}
				]
			},
			{
				"type": "button",
				"sub_type": "quick_reply",
				"index": "2",
				"parameters": [
					{
						"type": "payload",
						"payload": "text3"
					}
				]
			}
		]
	}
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
messaging_product | String | 通信通道类型
messages | array[message JsonObject] | 消息序列

- message object参数：

参数名 | 类型 | 说明
-- | -- | --
id | String | 系统生成的唯一的ID

## 响应示例

### 成功示例
```json
{
    "code": 0,
    "data": {
        "messaging_product": "whatsapp",
        "messages": [
            {
                "id": "gBGHhhdgYFCBnwIJ6QRYvhwQk7Nc"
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
9003 | 应用不存在/不可用 | 联系业务人员处理云平台应用创建/禁用问题
9004 | 应用没有对应国家报价 | 联系业务人员处理应用报价问题
9005 | 账号余额不足 | 请联系业务人员充值
9006 | 该whatsapp号码未绑定应用 | 请联系业务人员处理应用和手机号绑定操作
9007 | 下游通信端异常 | 请联系技术人员排除问题
9099 | WhatsApp error | meta官方错误提示

## 模板语言

语言 | 代码 |   | 语言 | 代码 |   | 语言 | 代码
-- | -- | -- | -- | -- | -- | -- | --
Afrikaans | af |   | Greek | el |   | Portuguese (BR) | pt_BR
Albanian | sq |   | Gujarati | gu |   | Portuguese (POR) | pt_PT
Arabic | ar |   | Hebrew | he |   | Punjabi | pa
Azerbaijani | az |   | Hindi | hi |   | Romanian | ro
Bengali | bn |   | Hungarian | hu |   | Russian | ru
Bulgarian | bg |   | Indonesian | id |   | Serbian | sr
Catalan | ca |   | Irish | ga |   | Slovak | sk
Chinese (CHN) | zh_CN |   | Italian | it |   | Slovenian | sl
Chinese (HKG) | zh_HK |   | Japanese | ja |   | Spanish | es
Chinese (TAI) | zh_TW |   | Kannada | kn |   | Spanish (ARG) | es_AR
Croatian | hr |   | Kazakh | kk |   | Spanish (SPA) | es_ES
Czech | cs |   | Korean | ko |   | Spanish (MEX) | es_MX
Danish | da |   | Lao | lo |   | Swahili | sw
Dutch | nl |   | Latvian | lv |   | Swedish | sv
English | en |   | Lithuanian | lt |   | Tamil | ta
English (UK) | en_GB |   | Macedonian | mk |   | Telugu | te
English (US) | en_US |   | Malay | ms |   | Thai | th
Estonian | et |   | Marathi | mr |   | Turkish | tr
Filipino | fil |   | Norwegian | nb |   | Ukrainian | uk
Finnish | fi |   | Persian | fa |   | Urdu | ur
French | fr |   | Polish | pl |   | Uzbek | uz
German | de |   |   |   |   | Vietnamese | vi























































































































































































































































































































































