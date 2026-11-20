# 发送WhatsApp消息

通过同一个老架构接口发送已有的普通模板消息或Direct Send（DS）消息。发送号码和目标环境须已开通相应能力。

## 接口信息与公共鉴权
- 香港环境：`https://api-hk.nxlink.ai/saas/wa/send`
- 印尼环境：`https://api-idn.nxlink.ai/saas/wa/send`
- 智利环境：`https://chl-api.nxlink.ai/saas/wa/send`
- Method：`POST`
- Content-Type：`application/json`
- 需要鉴权：`是`

### 请求头参数

| **参数名** | **类型** | **必选** | **示例值**               | **说明**                                                 |
| ------------ | ------------ | ------------ | -------------------------------- | ------------------------------------------------------------ |
| accessKey    | String       | 是           | fme2na3kdi3ki                    | 用户身份标识                                                 |
| ts           | String       | 是           | 1655710885431                    | 当前请求的时间戳（单位是毫秒），牛信服务端允许用户端请求最大时间误差为60秒 |
| bizType      | String       | 是           | 2                                | WhatsApp业务类型，取固定值“2”                      |
| action       | String       | 是           | mt                               | WhatsApp业务操作，取固定值“mt”                     |
| sign         | String       | 是           | 6e9506557d1f289501d333ee2c365826 | API入参参数签名，公共约定 |

### 签名说明

AccessKey / AccessSecret来自“第三方集成 → API概览与设置 → API鉴权”；appkey来自“应用信息”的WhatsApp应用卡片，二者不是同一个参数。

默认签名沿用公共约定的MD5：按以下顺序拼接UTF-8字符串，再计算小写十六进制摘要作为sign。body必须是实际发送的原始JSON，不要签名后改变空格、换行、字段顺序或内容，也不要将body先做URL编码。

```text
accessKey=<AccessKey>&action=mt&bizType=2&ts=<毫秒时间戳>&body=<原始JSON请求体>&accessSecret=<AccessSecret>
```

## 发送WhatsApp普通模板消息

不传category，设置type=template，通过已有模板的名称、语言和变量发送消息。普通模板沿用现有规则：to与recipient至少传一个，同时传入时to优先。

### 请求参数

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

#### 模板参数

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
type | String | 是 | - | 其中：<br>1）当component object的 type=header时，可以为text、image、video、document；<br>2）当component object的 type=body时，取值为text； <br>3）当component object的 type=button且sub_type=URL时，取值为text； <br>4）当component object的 type=button且sub_type= COPY_CODE时，取值为coupon_code；<br>5）当component object的 type=button且sub_type=flow时，取值为action
text | String | 否 | - | 仅type= text时为必须，设置对应参数的文本内容。type为其它类型时无该项
image | JsonObject | 否 | - | 仅type= image时为必须，设置对应参数的图片内容，image object定义参照图片消息。type为其它类型时无该项
video | JsonObject | 否 | - | type=video时设置模板头部的视频内容，结构见下方video object参数。
document | JsonObject | 否 | - | type=document时设置模板头部的文档内容，结构见下方document object参数。
coupon_code | String | 否 | - | 仅type= coupon_code时为必须，设置对应参数的负载内容，coupon_code object定义COPY_CODE消息。type为其它类型时无该项
action | JsonObject | 否 | - | 当 button 组件 `sub_type=flow` 且本项 `type=action` 时必填，结构见下方 action object 参数。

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

- action object参数（仅 Flow 按钮）：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
flow_token | String | 是 | customer-order-20261022-001 | 由调用方自行生成的业务关联标识。不要求 UUID，不校验长度、格式、唯一性或生命周期；有效值原样透传，不 trim。缺失、null、空串或全空白时，接口在外部查询前返回业务码 23029。

- component  object参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
sub_type | String | 提供button组件时必填 | url、COPY_CODE、flow | 放在component对象中，与type、index同级，不放在parameters数组项中。Flow 按钮使用 `flow`（大小写不敏感）。
index | Integer | Flow 时必填；其他 button 按需填写 | 0 | 按模板 buttons 的排序填写，从 0 开始（第一个按钮为 0，第二个为 1，以此类推）。平台仅校验 Flow 的 index 非空且 `>= 0`，**不**校验是否与模板真实位置匹配；位置填错时请求可能仍被受理，但下游 Meta 可能失败（联调中见过 `131009 Components sub_type invalid`）。

仅当组件显式声明 `sub_type=flow` 时，增加本地校验（大小写不敏感）：`type` 必须为 `button`；`index` 必填且 `>= 0`；`parameters` 非空，每项非 null 且 `type=action`；`action` 与 `action.flow_token` 必填，且 token 不能为 null、空串或仅空白字符。校验失败统一返回业务码 `23029`，发生在查询号码配置、客户及发送请求之前。未声明 Flow 的组件不增加上述校验；平台不自动生成 token、不识别模板 Flow 绑定、不追加 Flow 组件，也不改写客户传入的 index / type / sub_type / flow_token（有效值原样透传，不 trim）。有效 Flow 字段沿现有 `template.components` 结构透传。

### 请求示例

<a name="mbqqsl"></a>

#### 普通模板消息示例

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


#### 视频模板消息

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

#### 文档模板消息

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

#### Flow 模板消息

在普通模板 `components` 中传入 Flow 按钮参数。客户自行按模板 buttons 排序填写真实 `index`（从 0 开始）与 `flow_token`；平台沿现有 components 结构透传，不新增顶层 token 字段。以下示例含图片头部，且 **Flow 为第 1 个按钮（`index=0`）**；若 Flow 在后续按钮位置，请改为对应序号。账号、模板、媒体链接与 token 请替换为实际值。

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
        "name": "image_flow_template",
        "language": {
            "code": "en_US",
            "policy": "deterministic"
        },
        "components": [
            {
                "type": "header",
                "parameters": [
                    {
                        "type": "image",
                        "image": {
                            "link": "https://example.com/image.png"
                        }
                    }
                ]
            },
            {
                "type": "button",
                "sub_type": "flow",
                "index": 0,
                "parameters": [
                    {
                        "type": "action",
                        "action": {
                            "flow_token": "customer-order-20261022-001"
                        }
                    }
                ]
            }
        ]
    }
}
```

## 发送WhatsApp Direct Send（DS）消息

与普通模板使用同一个接口、公共鉴权请求头和签名规则。调用方提交完整内容，由 NXCloud/Meta 创建或复用远端自动模板并发送，不需要预先在 NXLINK 创建模板。自动模板不会保存到 NXLINK 模板库，也不能按普通模板 ID 发送。

### 请求参数与模式区分

| 参数 | 类型 | 必填规则 | 说明 |
| --- | --- | --- | --- |
| tenant_id | Long | 是 | 必须与签名凭证所属租户一致，不需要另传租户请求头 |
| appkey | String | 是 | 当前租户、发送号码对应的有效应用 appkey，不是 AccessKey |
| business_phone | String | 是 | 当前租户的 WhatsApp 发送号码，带国家码 |
| messaging_product | String | 否 | 传入时必须为whatsapp，建议显式传入 |
| recipient_type | String | 否 | 传入时必须为individual，建议显式传入 |
| to | String | 与recipient二选一 | 带国家码的收件手机号；Authentication必须使用to |
| recipient | String | 与to二选一 | 仅Utility支持的上游收件人标识，不是NXLINK客户数据库ID |
| category | String | DS必填 | 小写 utility 或 authentication，不支持marketing |
| type | String | 是 | Utility支持text、interactive；Authentication仅支持text |
| text | Object | type=text时必填 | 仅包含body，完整正文1至1024个字符 |
| interactive | Object | type=interactive时必填 | 仅Utility支持，结构见下文 |
| ttl_seconds | Integer | 否 | Utility：30至43200秒；Authentication：30至900秒，不接受小数或数字字符串 |
| direct_send_config | Object | 否，仅Utility | 若传入，仅包含template_name，值为1至512个小写字母、数字或下划线 |
| dr_webhook | String | 否 | 本条消息的HTTP/HTTPS状态回调URL，最长700字符；空白值按未传处理 |

DS 不得混传普通模板 template；不能同时传 text 和 interactive。普通模板仍使用 type=template，不要为它附加 DS 参数。不得传入内部 source、cus_message_id、WABA 覆盖字段、api_type 或未列出的字段；不接受任意 JSON 透传。

DS中的to与recipient不能同时传入，与上面的普通模板规则不同。Authentication必须使用to，且不能传recipient或direct_send_config，即使字段值为null也应直接省略。验证码由调用方在text.body中提供，不由NXLINK自动生成。

### 通知类（Utility）

设置category=utility。文本使用type=text、text.body。text对象不支持preview_url字段，即使其值为false也不能传入。

交互消息设置 type=interactive，interactive 包含 type、body、action，以及可选 header/footer：

| interactive.type | action结构 | 限制 |
| --- | --- | --- |
| button | buttons数组，每项为type=reply、reply.id、reply.title | 1至3个按钮；id为1至256字符，title为1至20字符；id、title分别唯一 |
| cta_url | name=cta_url；parameters包含display_text和HTTP/HTTPS url | display_text为1至20字符 |
| voice_call | name=voice_call；可选parameters中包含display_text、ttl_minutes | display_text为1至20字符；ttl_minutes为整数1至43200；不支持footer或媒体header，号码须已启用Calling及对应权限 |

interactive.body.text 为1至1024字符。文本 header 和 footer 各不超过60字符。button/cta_url 的 header 支持 text、image、video、document；媒体对象仅提供 id 或 HTTP/HTTPS link 中的一项。媒体 header 和语音通话按钮还受账号权限限制。当前接口不接受混合 CTA/reply 按钮结构。

### 身份验证类（Authentication）

设置 category=authentication，仅支持 type=text、text.body。必须使用手机号 to，不能传 recipient、interactive 或 direct_send_config。没有独立 otp/code 字段，不要套用其他验证码接口参数。

发送号码须已开通Authentication能力；Utility可用不代表Authentication一定可用。实际展示内容由云平台和WhatsApp客户端处理。

### 有效期

省略ttl_seconds时，使用云平台默认有效期，NXLINK不在本地补默认值。显式传入时必须满足上表范围。请求受理后仍可能因有效期、账号能力或内容规则异步失败，以状态回调为准。

### 请求示例

#### 通知类（Utility）文本示例

以下为完整请求体。tenant_id、appkey、发送和收件号码必须替换；请为实际发送的原始 JSON 计算签名后提交。

```json
{
  "tenant_id": 123,
  "appkey": "<YOUR_APPKEY>",
  "business_phone": "12025550123",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "447700900123",
  "category": "utility",
  "type": "text",
  "ttl_seconds": 300,
  "text": {"body": "Your requested order update is ready."},
  "dr_webhook": "https://example.com/webhook"
}
```

#### 身份验证类（Authentication）文本示例

```json
{
  "tenant_id": 123,
  "appkey": "<YOUR_APPKEY>",
  "business_phone": "12025550123",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "447700900123",
  "category": "authentication",
  "type": "text",
  "ttl_seconds": 600,
  "text": {"body": "Your verification code is 123456."}
}
```

#### 通知类（Utility）回复按钮示例

```json
{
  "tenant_id": 123,
  "appkey": "<YOUR_APPKEY>",
  "business_phone": "12025550123",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "447700900123",
  "category": "utility",
  "type": "interactive",
  "interactive": {
    "type": "button",
    "body": {"text": "Your order update is ready. Confirm receipt?"},
    "action": {
      "buttons": [
        {"type": "reply", "reply": {"id": "order_received", "title": "Received"}}
      ]
    }
  }
}
```

#### 通知类（Utility）链接按钮示例

```json
{
  "tenant_id": 123,
  "appkey": "<YOUR_APPKEY>",
  "business_phone": "12025550123",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "447700900123",
  "category": "utility",
  "type": "interactive",
  "interactive": {
    "type": "cta_url",
    "body": {
      "text": "Your requested order update is ready."
    },
    "action": {
      "name": "cta_url",
      "parameters": {
        "display_text": "View order",
        "url": "https://example.com/orders/123"
      }
    }
  }
}
```

#### 通知类（Utility）通话按钮示例

需先开通WhatsApp Calling和相关账号权限。按钮可展示不等于通话一定接通，实际呼叫结果还取决于账号配置及客户端支持。

```json
{
  "tenant_id": 123,
  "appkey": "<YOUR_APPKEY>",
  "business_phone": "12025550123",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "447700900123",
  "category": "utility",
  "type": "interactive",
  "ttl_seconds": 300,
  "interactive": {
    "type": "voice_call",
    "body": {
      "text": "You can call us about your requested update."
    },
    "action": {
      "name": "voice_call",
      "parameters": {
        "display_text": "Call us",
        "ttl_minutes": 60
      }
    }
  }
}
```

#### 通知类（Utility）媒体头部示例

以下示例为带视频头部的回复按钮消息。图片、视频或文档头部分别使用image、video或document；媒体对象只允许id或link其中一个，不允许额外的filename、caption等字段。此规则适用于DS，不替代上方普通模板的媒体参数。

```json
{
  "tenant_id": 123,
  "appkey": "<YOUR_APPKEY>",
  "business_phone": "12025550123",
  "messaging_product": "whatsapp",
  "recipient_type": "individual",
  "to": "447700900123",
  "category": "utility",
  "type": "interactive",
  "interactive": {
    "type": "button",
    "header": {
      "type": "video",
      "video": {
        "link": "https://example.com/video.mp4"
      }
    },
    "body": {
      "text": "Your requested video confirmation is ready."
    },
    "action": {
      "buttons": [
        {
          "type": "reply",
          "reply": {
            "id": "video_received",
            "title": "Video received"
          }
        }
      ]
    }
  }
}
```


## 响应与回调说明

### Direct Send响应、回调与重试

code=0 仅表示已受理，不表示 sent、delivered 或 read。DS 返回的 data.message_id 是 NXLINK 业务关联 ID，不保证是 wamid，也不能替换为远端模板 ID。

明确拒绝返回对应业务错误。24060表示DS参数不合法；24061表示提交结果不确定，不等于明确发送失败。24061响应保留业务关联ID，后续真实回执继续更新状态：

```json
{
  "code": 24061,
  "message": "Direct Send submission outcome is unknown; await the status callback",
  "data": {
    "message_id": "NX_AI_SOURCE_DS-example",
    "status": "send_unknown"
  },
  "traceId": "<TRACE_ID>"
}
```

回调沿用现有 WhatsApp Webhook 结构和鉴权/订阅约定。优先使用本条请求的 dr_webhook，未传时使用“第三方集成 → API概览与设置 → 应用信息 → WhatsApp对应应用卡片 → Webhook”的租户默认地址。两者都未配置时，不发送外部 HTTP 通知，但内部仍处理消息状态。

NXLINK 不对 DS 不确定结果自动重新提交；重复调用可能重复发送。远端复用自动模板不等于消息不会重复发送。超时或24061时先查回调，不要自动重发；未配置回调时，请联系技术支持按 message_id/traceId 排查。

发送 DS 本身不主动创建、分配或激活“互动 → 数字渠道”会话。客户回复后才沿用现有会话处理流程。

dr_webhook优先用于本条DS的状态通知及与原消息关联的按钮回复通知。普通文本回复继续走现有消息通知流程，不会自动携带某条DS的dr_webhook。链接按钮的点击及通话按钮的呼叫不等同于回复按钮，不会生成同样的按钮回复通知。

### 响应参数

参数名 | 类型 | 说明
-- | -- | --
code | Integer | 结果编码
data | JsonObject | 请求结果
message | String | 请求结果说明
traceId | String | 链路追踪ID

- data object参数：

参数名 | 类型 | 说明
-- | -- | --
message_id | String | 消息ID；DS返回NXLINK业务关联ID，不保证为wamid
status | String | DS提交结果未知时返回send_unknown；成功响应不保证包含此字段

### 普通模板成功响应示例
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

### 响应码说明

code | message | 解决办法
-- | -- | --
0 | 请求成功 | 
-1 | 请求失败 | 请联系技术人员排除问题
1000~100X | 鉴权问题 | 详情查看API鉴权部分
21058 | 参数异常 | tenant_id 必填
21059 | 参数异常 | app_key 必填
21060 | 参数异常 | business_phone 必填
21061 | 参数异常 | 普通模板的to或recipient至少传一个
21062 | 参数异常 | 普通模板的type必须为template；DS参数错误参见24060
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
23029 | 参数异常 | Flow 按钮参数不合法：核对 sub_type=flow 时 type=button、index>=0、parameters 非空且每项 type=action，以及 action.flow_token 非空白
24060 | DS参数异常 | 核对category、消息结构、收件人和字段范围
24061 | DS提交结果未知 | 使用message_id和traceId核对回调，不要自动重发

<a name="mbyy"></a>
## 附录：普通模板支持的语言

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