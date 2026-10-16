# 发送消息
通过API发起WhatsApp号码消息发送服务
- 香港环境：`https://api-hk.nxlink.ai/saas/wa/send`
- 印尼环境：`https://api-idn.nxlink.ai/saas/wa/send`
- 智利环境：`https://chl-api.nxlink.ai/saas/wa/send`
- Method：`POST`
- Content-Type：`application/json`
- 需要鉴权：`是`

## 请求参数

### header参数：

| **参数名** | **类型** | **必选** | **示例值**               | **说明**                                                 |
| ------------ | ------------ | ------------ | -------------------------------- | ------------------------------------------------------------ |
| accessKey    | String       | 是           | fme2na3kdi3ki                    | 用户身份标识                                                 |
| ts           | String       | 是           | 1655710885431                    | 当前请求的时间戳（单位是毫秒），牛信服务端允许用户端请求最大时间误差为60秒 |
| bizType      | String       | 是           | 2                                | WhatsApp业务类型，取固定值“2”                      |
| action       | String       | 是           | mt                               | WhatsApp业务操作，取固定值“mt”                     |
| sign         | String       | 是           | 6e9506557d1f289501d333ee2c365826 | API入参参数签名，公共约定 |

### body参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
tenant_id | Long| 是 | 1| 租户ID
appkey | String | 是 | pem28kje | 应用appkey
business_phone | String | 是 | 86158xxxx1795 | 消息发送方的WhatsApp号码，需要带国码。如86158xxxx1795
messaging_product | String | 是 | whatsapp | 发送消息的通道，应用于WhatsApp消息的发送时，值必须为“whatsapp”
recipient_type | String | 是 | individual | 消息接收方类型，应用于WhatsApp消息的发送时，值必须为“individual”
to | String | 否 | 86158xxxx1795 | 消息接收方的WhatsApp号码，需要带国码。如86158xxxx1795。可以在请求中加入 to（电话号码）或 recipient（BSUID 或父级 BSUID）。如果同时包含，则 to（电话号码）优先。
recipient | String | 否 | HK.73374xxxx5265 | 消息接收方的BSUID，如HK.73374xxxx5265。可以在请求中加入 to（电话号码）或 recipient（BSUID 或父级 BSUID）。如果同时包含，则 to（电话号码）优先。
type | String | 是 | template | 支持以下消息类型的发送：<br> template 模板<br>
template | JsonObject | 是 | - | 仅type= template时为必须，模板消息内容<br>

#### 消息类型

模板消息参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
template | JsonObject| 否 | [参照请求示例](#mbqqsl)  | 模板消息内容，type=template必填

- template object参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
name | String | 是 | - | 模板名称。
language | JsonObject | 是 | - | 模板语言设置信息。
components | array[component JsonObject] | 否 | - | 模板内组件的变量设置信息序列。

- language object参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
code | String | 是 | - | 语言代码，[参照支持的模板语言](#mbyy)。
policy | String | 是 | - | 固定值为deterministic。

- component object参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
type | String | 是 | - | 组件类，可以是header，body，button, <br> 1）当type=header时，设置模板头部的变量信息；<br>2）当type=body时，设置模板内容的变量信息；<br>
parameters | array[parameter JsonObject] | 否 | - | 组件参数列表。

- parameter object参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
type | String | 是 | - | 其中：<br>1）当component object的 type=header时，可以为text、image、video、document；<br>2）当component object的 type=body时，取值为text； <br>3）当component object的 type=button且sub_type=URL时，取值为text； <br>4）当component object的 type=button且sub_type= COPY_CODE时，取值为coupon_code
sub_type | String | 否 | - | 所创建的按钮类型，type=button时必须，<br>可以是URL,COPY_CODE。<br> type为其它类型时无该项。
text | String | 否 | - | 仅type= text时为必须，设置对应参数的文本内容。type为其它类型时无该项
image | JsonObject | 否 | - | 仅type= image时为必须，设置对应参数的图片内容，image object定义参照图片消息。type为其它类型时无该项
video | JsonObject | 否 | - | type=video时设置模板头部的视频内容，结构见下方video object参数。
document | JsonObject | 否 | - | type=document时设置模板头部的文档内容，结构见下方document object参数。
coupon_code | String | 否 | - | 仅type= coupon_code时为必须，设置对应参数的负载内容，coupon_code object定义COPY_CODE消息。type为其它类型时无该项

- image object参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
link | String | 是 | - | 图片的URL链接。必须是 HTTP/HTTPS URLs。


- video object参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
link | String | 是 | https://example.com/video.mp4 | 视频的HTTP/HTTPS URL链接，沿用image.link的处理方式。

- document object参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
link | String | 是 | https://example.com/document.pdf | 文档的HTTP/HTTPS URL链接，沿用image.link的处理方式。
filename | String | 否 | document.pdf | 文档文件名，可省略。

image、video、document三类媒体均仅支持通过link传入，不支持媒体id。表中link为必选表示有效媒体请求应提供链接，不表示新增本地必填校验：媒体对象缺失、为null、为空对象，或link为null/空字符串时，沿用image的发送处理，不使用模板样例补齐；是否接受由下游判断，错误处理保持不变。

- component  object参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
index| int| 否 | - | type=button且sub_type=url时并且url带有变量时必填，位置必须要和创建模板的位置保持一致；
## 请求示例
<a name="mbqqsl"></a>
## 参照请求示例

- 模板消息1（参数模板消息）
![图片](https://user-images.githubusercontent.com/38368633/229672634-ffae93c0-f9e0-475e-a710-9873262d0af8.png)


body（application/json） 参数：
body参数须严格按照变量顺序填写，重复多次的变量也须多次赋值；以下依次为名字、国家、国家、手机号码。
```json
{
    "tenant_id" : 1,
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
				"type": "header",
				"parameters": [{
					"type": "image",
					"image": {
						"link": "https://imglink"
					}
				}]
			},
			{
				"type": "body",
				"parameters": [
					{
						"type": "text",  
						"text": "David"
					},
					{
						"type": "text",
						"text": "China"
					},
					{
						"type": "text",
						"text": "China"
					},
                                        {
						"type": "text",
						"text": "86138XXX"
					}
				]
			}
		]
	}
}
```
模板消息2（参数模板消息）
![image](https://github.com/user-attachments/assets/9e807632-4029-4e7a-afd4-4344f8c2bd1e)
body（application/json） 参数：
```json
{
    "tenant_id" : 1,
    "appkey": "f543ertg",
    "business_phone": "185xxxx8399",
    "messaging_product": "whatsapp",
    "recipient_type": "individual",
    "to": "86136xxxx9759",
    "type": "template",
    "template": {
        "name": "test_00045",
        "language": {
            "code": "pt_BR",
            "policy": "deterministic"
        },
        "components": [
            {
                "type": "button",
                "sub_type": "url",
                "index": 0,
                "parameters": [
                    {
                        "type": "text",
                        "text": "85xxxx"
                    }
                ]
            },
            {
                "type": "button",
                "sub_type": "url",
                "index": 1,
                "parameters": [
                    {
                        "type": "text",
                        "text": "Firstxxxx"
                    }
                ]
            }
        ]
    }
}

```
模板消息3（参数模板消息）
```
{
  "tenant_id": 123,
  "appkey": "8exxxxyos",
  "business_phone": "852xxxx867",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "86136xxxx759",
  "type": "template",
  "template": {
    "name": "ten_btn4",
    "language": {
      "code": "en_US",
      "policy": "deterministic"
    },
    "components": [
      {
        "type": "button",
        "sub_type": "COPY_CODE",
        "index": 3,
        "parameters": [
          {
            "type": "coupon_code",
            "coupon_code": "123123"
          }
        ]
      }
    ]
  }
}
```


### 视频模板消息

以下是完整请求体。沿用本页鉴权header，将租户、应用、发送号码、收件号码、模板名称、语言及媒体链接替换为实际值；模板及其余组件参数应与要发送的模板对应。

```json
{
    "tenant_id": 1,
    "appkey": "YOUR_APP_KEY",
    "business_phone": "YOUR_BUSINESS_PHONE",
    "messaging_product": "whatsapp",
    "recipient_type": "individual",
    "to": "RECIPIENT_PHONE",
    "type": "template",
    "template": {
        "name": "video_template",
        "language": {
            "code": "en_US",
            "policy": "deterministic"
        },
        "components": [
            {
                "type": "header",
                "parameters": [
                    {
                        "type": "video",
                        "video": {
                            "link": "https://example.com/video.mp4"
                        }
                    }
                ]
            }
        ]
    }
}
```

### 文档模板消息

以下是完整请求体，使用相同的鉴权方式和占位内容替换规则。filename可省略；省略时删除该字段即可。

```json
{
    "tenant_id": 1,
    "appkey": "YOUR_APP_KEY",
    "business_phone": "YOUR_BUSINESS_PHONE",
    "messaging_product": "whatsapp",
    "recipient_type": "individual",
    "to": "RECIPIENT_PHONE",
    "type": "template",
    "template": {
        "name": "document_template",
        "language": {
            "code": "en_US",
            "policy": "deterministic"
        },
        "components": [
            {
                "type": "header",
                "parameters": [
                    {
                        "type": "document",
                        "document": {
                            "link": "https://example.com/document.pdf",
                            "filename": "document.pdf"
                        }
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
traceId | String | 链路追踪ID

- data object参数：

参数名 | 类型 | 说明
-- | -- | --
message_id | String | 消息ID

## 响应示例

### 成功示例
```json
{
	"code": 0,
	"message": "",
	"data": {
		"message_id": "wamid.edcf691d49c04b939c8e3331f07f9cd1"
	},
	"traceId": "56bf81643292cd6a89ecde64ae00db13"
}
```

## 响应码说明

code | message | 解决办法
-- | -- | --
0 | 请求成功 | 
-1 | 请求失败 | 请联系技术人员排除问题
1000~100X | 鉴权问题 | 详情查看API鉴权部分
21058 | 参数异常 | tenant_id 必填
21059 | 参数异常 | app_key 必填
21060 | 参数异常 | business_phone 必填
21061 | 参数异常 | to (接受方号码) 必填
21062 | 参数异常 | type 必填,可选值[template]
21063 | 参数异常 | template 必填
22020 | 业务异常 | 客户不存在
22041 | 业务异常 | 云平台发送失败
22042 | 业务异常 | 发送WhatsApp信息失败
22049 | 业务异常 | business_phone={0}的商户不存在
22089 | 业务异常 | 号码不可用(No Core App)
22090 | 业务异常 | 非法的号码
22091 | 业务异常 | 非WhatsApp用户
22092 | 业务异常 | 不存在语言包: {0}
22093 | 业务异常 | 模板不存在
22123 | 业务异常 | 接收方手机号错误
22124 | 业务异常 | 应用不存在/不可用
22122 | 业务异常 | 应用没有对应国家报价
22125 | 业务异常 | 账号余额不足
22126 | 业务异常 | 该whatsapp号码未绑定应用
22141 | 业务异常 | WhatsApp发送失败，具体看message字段
23025 | 业务异常 | 模板不存在或者质量低

<a name="mbyy"></a>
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























































































































































































































































































































































