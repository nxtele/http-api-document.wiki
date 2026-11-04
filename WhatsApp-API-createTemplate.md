# 创建消息模板
在WhatsApp应用下的指定的单个号码创建新的消息模板。<br>
需要注意的是，如果创建模板时使用了富媒体交互模板，需要同时提交富媒体示例文件，富媒体示例文件通过“模板示例媒体上传”API接口上传。

- URL：`https://api2.nxcloud.com/api/wa/createTemplate`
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
| action       | String       | 是           | createTemplate                      | WhatsApp业务操作，取固定值“createTemplate”                     |
| sign         | String       | 是           | 6e95xxx826 | API入参参数签名，[签名算法](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A) |

### body参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
appkey| String | 是 | | 牛信云WhatsApp应用的appkey
**business_phone** | String | 是 | 86158xxx1795 | 商户的WhatsApp号码列表，需要带国码,如185xxx99
messaging_product | String | 是 | whatsapp | 发送消息的通道，应用于WhatsApp消息的发送时，值必须为“whatsapp”
category| String | 是 |MARKETING| 模板类型 <br>枚举值: <br>"MARKETING" : "包括促销或优惠、信息更新或邀请客户回应/采取行动的信息。任何不符合效用或身份验证用途均为营销",<br>"UTILITY" : "促成商定的某个具体请求或交易，或向客户提供与进行中的交易相关的最新信息，包括售后通知和定期账单",<br>"AUTHENTICATION" ："使商家可以使用一次性密码验证用户身份，可能会在登录过程的多个步骤中出现（如帐号认证、帐号找回、诚信挑战）"
language| String | 是 |zh_CN | 语言编码，例如zh_CN
name| String | 是 | | 模板名称
message_send_ttl_seconds| int | 否 | | 模板发送的过期时间.<br>针对身份验证模板，将该参数设为 30 到 900 秒(即 30秒 到 15 分钟)；<br>针对交易相关模板，将该参数设为 30 至 43200 秒(30 秒至 12 小时);<br>针对营销相关模板，将该参数设为 43200 至 2592000 秒(12 小时至 30 天) |
components| array[component object]| 是 | | 模板组件
parameter_format| String| 否 | | 变量类型 POSITIONAL(数字)/NAMED(名称)  为空则默认是POSITIONAL
optimization_spec | optimization_spec Object| 否 | | 设置竞价消息的最高价格

- component object参数:

参数名 | 类型 |是否必须| 说明
-- | -- | -- | --
type      | string |必须| 组件类型，取值包括：HEADER, BODY, FOOTER, BUTTONS,CAROUSEL,CALL_PERMISSION_REQUEST,REQUEST_CONTACT_INFO
format    | string |必须/无| 仅type= HEADER时有此项且为必须项，type!=HEADER时，无此项。<br>描述HEADER里内容的类型。取值范围包括：TEXT，DOCUMENT，IMAGE， VIDEO
text      | string | 必须/无| type= HEADER且format=text时，为必须项；type=BODY时，为必须项；<br>type=FOOTER时，为必须项；type=BUTTONS时，无此项。
example   | object | 必须/无| 变量示例，当HEADER或者BODY内容中配置了变量时，为必须项。否则无此项。
buttons   | array[button object]| 必须/无| 仅type=BUTTONS时，为必须项，否则无此项。
add_security_recommendation | boolean |必须/无| 添加安全建议  身份验证模板 type = BODY 时可选  值为 true/false。 
code_expiration_minutes | integer |必须/无| 验证码的失效时间 身份验证模板 type = FOOTER 时可选 值的可填范围是 1-90。
cards| array[card object]| 必须/无 | 仅type=CAROUSEL 必填,轮播模板卡片.

- card object参数:

参数名 | 类型 |是否必须| 说明
-- | -- | -- | --
components | array[component object]| 必须/无 | 轮播模板组件. 且component的type取值为HEADER, BODY, BUTTONS.

- example object参数:

参数名 | 类型 |是否必须| 说明
-- | -- | -- | --
header_handle| string |必须/无 | 当HEADER中 format=DOCUMENT或format=IMAGE或format=VIDEO时，与custom_header_handle_url二选一，否则无此项，如果与custom_header_handle_url同时存在时，以custom_header_handle_url为准。[上传文件模板示例 获取 header_handle 值](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-uploadTemplateFile)
custom_header_handle_url| string |必须/无 | 当HEADER中 format=DOCUMENT或format=IMAGE或format=VIDEO时，与header_handle二选一，否则无此项,示例媒体url建议小于1M，否则会超时。如果与header_handle同时存在时，以custom_header_handle_url为准
header_text| array[string]| 必须/无 |当HEADER中 format=TEXT时为必须项，否则无此项
body_text| array[array[string]]| 必须/无 |当BODY内容文本中配置了变量时为必须项，根据变量配置，数组中可能有1个或多个值。当BODY内容文本中未配置变量则无此项。

- button object参数: 

参数名 | 类型 | 是否必须|说明
-- | --| -- | --
type| string | 必须/无 | 按钮类型，包括QUICK_REPLY, URL , PHONE_NUMBER,COPY_CODE，FLOW . <br>1. QUICK_REPLY即快速回复按钮；<br>2. URL即行动号召url按钮;<br>3. PHONE_NUMBER即行动号召phone_number按钮;<br> 4. COPY_CODE 复制优惠码 <br> 5. FLOW
text| string | 必须/无 | 按钮的显示文字
url| string | 必须/无 | 行动号召按钮上配置的网址，仅type=URL时为必须项。如果是动态url，则需带上后缀变量{{1}}。
phone_number| string | 必须/无 | 行动号召按钮上配置的电话，仅type= PHONE_NUMBER时为必须项
example| array[string]| 必须/无 | 
otp_type | string | 必须/无 | 验证码按钮类型  固定值  ONE_TAP 或者 COPY_CODE ,ZERO_TAP；ONE_TAP的含义是一键填充  COPY_CODE的含义是复制验证码 ZERO_TAP的含义是零触式验证码
supported_apps| array[string]| 必须/无 | 一个或者多个，最多支持5个
flow_id| string | 必须/无 | 当type =Flow时有值, WhatsApp 提供的流程的唯一标识符。流程必须已发布
flow_action| string | 必须/无 | 当type =Flow时有值, navigate 或 data_exchange 默认：navigate
navigate_screen| string | 必须/无 | 当type =Flow时有值, 仅在 flow_action 为 navigate 时，此为必要项。流程的第一个屏幕的.

- supported_apps object参数: 

参数名 | 类型 | 是否必须|说明
-- | --| -- | --
package_name| string | 必须/无 | 安卓包名，
signature_hash| string | 必须/无 | 应用hash


- optimization_spec object参数: 

参数名 | 类型 | 是否必须|说明
-- | --| -- | --
bid_amount | Integer | 必须 | 每 1,000 次消息送达的最高价格 [货币的最小单位（对于美元为美分，对于印度卢比为派萨）表示]
bid_strategy | string | 必须 | 固定值LOWEST_COST_WITH_BID_CAP
bid_country_multiplier_overrides | Object | 非必须 | 目的地国家地图到竞价乘数,设置在optimization_spec内。键是 ISO 3166-1 alpha-2 国家/地区代码；每个值都是发送到该国家/地区的 bid_amount 应用的乘数。未列出的国家/地区使用 1.0 倍（未修改的 bid_amount）。关于bid_country_multiplier_overrides的限制最多 50 个条目。每个调整系数必须大于0，且最多为10。键必须是有效的 ISO 3166-1 alpha-2 国家/地区代码（例如 MX、IN、BR）。示例值 { "IN": 1.2, "MX": 0.8 }

bid_amount 示例：如要设置每次送达的最高价格为 0.05 美元：
转换为美分：$0.05 = 5 美分
乘以 1,000：5 x 1,000 = 5,000

示例
模板的 bid_amount = 1000（每 1,000 次送达，以 WABA 货币的最小单位计）为 0.01 美元，并且具有以下覆盖规则：
"bid_country_multiplier_overrides": { "IN": 1.2, "MX": 0.8 }
有效出价取决于每条消息发送的地方：

| 接受国 | 应用的乘数 | 有效出价（每送达1,000条消息） |
|---|---:|---:|
| 印度（IN） | 1.2 | 1000 x 1.2 = 1,200 |
| 墨西哥（MX） | 0.8 | 1000 x 0.8 = 800 |
| 巴西（BR）— 未列出 | 1.0（默认） | 1000 x 1.0 = 1,000 |

## 请求示例

- 请求用户提供电话号码 
- 为了更方便地向 WhatsApp 用户请求电话号码，新增了一种按钮 REQUEST_CONTACT_INFO，可以添加到 utility 和 marketing 模板中。
如果用户轻触此按钮，他们的虚拟联系人卡片和 WhatsApp 电话号码将在消息对话中共享，并将触发联系人 Webhook，其中包含用户的电话号码和虚拟联系人卡片 (vcard)。
如果您使用通讯录功能，他们的电话号码还会自动添加到您的通讯录中
“请求联系方式”按钮无法自定义，因此您在发送模板时无需添加其他任何参数值。
该按钮不能和其他按钮混合使用，且buttons.text固定值=Share Contact Info
body（application/json） 参数：
```json
{
    "appkey": "xxx",
    "business_phone": "xxx",
    "messaging_product": "whatsapp",
    "category": "MARKETING",
    "name": "provide_info",
    "language": "en",
    "components": [
        {
            "type": "BODY",
            "text": "Please provide your phone number so we can continue our conversation."
        },
        {
            "type": "BUTTONS",
            "buttons": [
                {
                    "type": "REQUEST_CONTACT_INFO"
                }
            ]
        }
    ]
}
```

- 普通文本模板
body（application/json） 参数：
```json
{
    "appkey": "xxx",
    "messaging_product": "whatsapp",
    "business_phone": "xxx",
    "name": "normal_text",
    "category": "MARKETING",
    "language": "zh_CN",
    "components": [
        {
            "type": "BODY",
            "text": "hello world"
        }
    ]
}
```

- 丰富模板
body（application/json） 参数：
```json
{
    "appkey": "xxx",
    "messaging_product": "whatsapp",
    "business_phone": "xxx",
    "name": "normal_text3",
    "category": "MARKETING",
    "language": "en_US",
    "components": [
        {
            "type": "HEADER",
            "format": "TEXT",
            "text": "ni{{1}}hao",
            "example": {
                "header_text": [
                    "AA"
                ]
            }
        },
        {
            "type": "BODY",
            "text": "hello{{1}}world{{2}}hahah",
            "example": {
                "body_text": [
                    [
                        "BB",
                        "CC"
                    ]
                ]
            }
        },
        {
            "type": "FOOTER",
            "text": "I am footer"
        },
        {
            "type": "BUTTONS",
            "buttons": [
                {
                    "type": "QUICK_REPLY",
                    "text": "I am QR1"
                },
                {
                    "type": "QUICK_REPLY",
                    "text": "I am QR2"
                }
            ]
        }
    ]
}
```

- header带有媒体模板
body（application/json） 参数：
```json
{
	"appkey": "xxx",
	"messaging_product": "whatsapp",
	"business_phone": "xxx",
	"name": "otp_1",
	"category": "MARKETING",
	"language": "en_US",
	"components": [{
			"type": "HEADER",
			"format": "IMAGE",
			"example": {
				"header_handle": "4:ZG93bl93YS5xxxg"
			}
		},
		{
			"type": "BODY",
			"text": "hello{{1}}world{{2}}hahah",
			"example": {
				"body_text": [
					[
                        "BB",
                        "CC"
                    ]
				]
			}
		},
		{
			"type": "FOOTER",
			"text": "I am footer"
		},
		{
			"type": "BUTTONS",
			"buttons": [{
					"type": "QUICK_REPLY",
					"text": "I am QR1"
				},
				{
					"type": "QUICK_REPLY",
					"text": "I am QR2"
				}
			]
		}
	]
}
```
- 自定义命名参数(body)
```json
{
    "appkey": "xxx",
    "messaging_product": "whatsapp",
    "business_phone": "xxx",
    "category": "UTILITY",
    "name": "auth_param_next",
    "language": "en",
    "parameter_format": "NAMED",
    "components": [
        {
            "text": "Hello,my homeie {{name}},nice to see you again,today is {{week}},how busy and happy",
            "type": "BODY",
            "example": {
                "body_text_named_params": [
                    {
                        "param_name": "name",
                        "example": "jack"
                    },
                    {
                        "param_name": "week",
                        "example": "Monday"
                    }
                ]
            }
        }
    ]
}
```

- 自定义命名参数(header & body)
```json
{
    "appkey": "xxx",
    "messaging_product": "whatsapp",
    "business_phone": "xxx",
    "category": "UTILITY",
    "name": "xxx",
    "language": "en",
    "parameter_format": "NAMED",
    "components": [
        {
            "text": "Hello,my homeie {{name}},nice to see you again,today is {{week}},how busy and happy",
            "type": "BODY",
            "example": {
                "body_text_named_params": [
                    {
                        "param_name": "name",
                        "example": "jack"
                    },
                    {
                        "param_name": "week",
                        "example": "Monday"
                    }
                ]
            }
        },
        {
            "type": "HEADER",
            "format": "TEXT",
            "text": "Our new sale starts {{sale_start_date}}! and next",
            "example": {
                "header_text_named_params": [
                    {
                        "param_name": "sale_start_date",
                        "example": "December 1st"
                    }
                ]
            }
        }
    ]
}
```
- 复制优惠码[券码]
```json
{
    "appkey": "xxx",
    "messaging_product": "whatsapp",
    "business_phone": "xxx",
    "category": "MARKETING",
    "name": "mkt_cpoy_code",
    "language": "zh_CN",
    "components": [
        {
            "type": "BODY",
            "text": "hello world"
        },
        {
            "type": "BUTTONS",
            "buttons": [
                {
                "type": "COPY_CODE",
                "example": "250FF"
                }
            ]
        }
    ]
}
```

- 限时优惠模板
```json
{
    "appkey": "xxx",
    "business_phone": "xxx",
    "messaging_product": "whatsapp",
    "name": "limited_time_offer_caribbean_pkg_2023",
    "language": "en_US",
    "category": "MARKETING",
    "components": [
        {
            "type": "limited_time_offer",
            "limited_time_offer": {
                "text": "Expiring offer!",
                "has_expiration": true
            }
        },
        {
            "type": "body",
            "text": "Good news, {{1}}! Use code {{2}} to get 25% off all Caribbean Destination packages!",
            "example": {
                "body_text": [
                    [
                        "Pablo",
                        "CARIBE25"
                    ]
                ]
            }
        },
        {
            "type": "buttons",
            "buttons": [
                {
                    "type": "copy_code",
                    "example": "CARIBE25"
                },
                {
                    "type": "url",
                    "text": "Book now!",
                    "url": "https://awesomedestinations.com/offers?code={{1}}",
                    "example": [
                        "https://awesomedestinations.com/offers?ref=n3mtql"
                    ]
                }
            ]
        }
    ]
}
```

- Flow
```json
{
    "appkey": "xxx",
    "messaging_product": "whatsapp",
    "business_phone": "xxx",
    "category": "MARKETING",
    "name": "mkt_flow",
    "language": "zh_CN",
    "components": [
        {
            "type": "BODY",
            "text": "hello world"
        },
        {
            "type": "BUTTONS",
            "buttons": [
                {
                    "type": "FLOW",
                    "text": "Flow Demo",
                    "flow_id": "1090xxxxxx438317",
                    "flow_action": "navigate",
                    "navigate_screen": "WELCOME_SCREEN"
                }
            ]
        }
    ]
}
```

- 位置标头模板
位置标头会以通用地图的形式显示在模板顶部，可用于追踪订单、更新配送信息、叫车接送以及定位实体店等。当应用用户轻触位置标头时，系统会打开该用户的默认地图应用，并加载指定的位置。 发送模板消息，系统会指定位置。
```json
{
    "appkey": "xxx",
    "messaging_product": "whatsapp",
    "business_phone": "xxx",
    "category": "UTILITY",
    "name": "location",
    "language": "en",
    "components": [
        {
            "text": "Hello,my homeie ,this is my postition",
            "type": "BODY"
        },
        {
            "type": "header",
            "format": "location"
        }
    ]
}
```

- 简单MARKETING模板
body（application/json） 参数：
```json
{
	"appkey": "xxx",
	"messaging_product": "whatsapp",
	"business_phone": "xxx",
	"name": "otp_test",
	"category": "MARKETING",
	"language": "en",
	"components": [
		{
			"type": "BODY",
			"text": "Your code is {{1}},  please do not share with others.",
			"example": {
				"body_text": [
					[
                        "10086"
                    ]
				]
			}
		}
	]
}
```

- 身份验证-复制验证码
```json
{
    "appkey": "xxx",
    "messaging_product": "whatsapp",
    "business_phone": "xxx",
    "category": "AUTHENTICATION",
    "name": "otp_test_01",
    "language": "zh_CN",
    "components": [
        {
            "type": "BODY",
            "add_security_recommendation": true
        },
        {
            "type": "FOOTER",
            "code_expiration_minutes": 5
        },
        {
            "type": "BUTTONS",
            "buttons": [
                {
                    "type": "OTP",
                    "otp_type": "COPY_CODE"
                }
            ]
        }
    ]
}
```
- 身份验证-一键自动填写
```json
{
    "appkey": "xxx",
    "messaging_product": "whatsapp",
    "business_phone": "xxx",
    "category": "AUTHENTICATION",
    "name": "otp_test_02",
    "language": "zh_CN",
    "components": [
        {
            "type": "BODY",
            "add_security_recommendation": true
        },
        {
            "type": "FOOTER",
            "code_expiration_minutes": 5
        },
        {
            "type": "BUTTONS",
            "buttons": [
                {
                    "type": "OTP",
                    "otp_type": "ONE_TAP",
                    "supported_apps": [
                        {
                            "package_name": "com.example.myapplication",
                            "signature_hash": "K8a/AINcGX8"
                        },
                        {
                            "package_name": "com.example.myapplication",
                            "signature_hash": "K8a/AINcGX9"
                        },
                        {
                            "package_name": "com.example.myapplication",
                            "signature_hash": "K8a/AINcGX0"
                        }
                    ]
                }
            ]
        }
    ]
}
```

- 零触式验证模板
```json
{
    "appkey": "xxx",
    "messaging_product": "whatsapp",
    "business_phone": "xxx",
    "category": "AUTHENTICATION",
    "name": "otp_test_03",
    "language": "zh_CN",
    "components": [
        {
            "type": "BODY",
            "add_security_recommendation": true
        },
        {
            "type": "FOOTER",
            "code_expiration_minutes": 5
        },
        {
            "type": "BUTTONS",
            "buttons": [
                {
                    "type": "OTP",
                    "otp_type": "ZERO_TAP",
                    "zero_tap_terms_accepted": true,
                    "supported_apps": [
                        {
                            "package_name": "com.example.myapplication",
                            "signature_hash": "K8a/AINcGX8"
                        },
                        {
                            "package_name": "com.example.myapplication",
                            "signature_hash": "K8a/AINcGX9"
                        }
                    ]
                }
            ]
        }
    ]
}

```

- 创建动态网址
```json
{
    "appkey": "xxx",
    "messaging_product": "whatsapp",
    "business_phone": "xxx",
    "name": "website_url_demo",
    "category": "UTILITY",
    "language": "en",
    "components": [
        {
            "type": "body",
            "text": "Hello, this is website url demo."
        },
        {
            "type": "buttons",
            "buttons": [
                {
                    "type": "URL",
                    "text": "Visit website",
                    "url": "https://www.nxcloud.com?data={{1}}",
                    "example": [
                        "9090"
                    ]
                }
            ]
        }
    ]
}
```

- 创建动态网址
```json
{
    "appkey": "xxx",
    "messaging_product": "whatsapp",
    "business_phone": "xxx",
    "name": "website_url_demo",
    "category": "UTILITY",
    "language": "en",
    "components": [
        {
            "type": "body",
            "text": "Hello, this is website url demo."
        },
        {
            "type": "buttons",
            "buttons": [
                {
                    "type": "URL",
                    "text": "Visit website to me",
                    "url": "https://www.nxcloud.com/"
                },
                {
                    "type": "URL",
                    "text": "Visit website",
                    "url": "https://www.nxcloud.com/{{1}}",
                    "example": [
                        "login"
                    ]
                }
            ]
        }
    ]
}
```

- 拨打电话 [唤起WhatsApp应用外通话软件]

```json
{
    "appkey": "xxx",
    "messaging_product": "whatsapp",
    "business_phone": "xxx",
    "name": "call_demo",
    "category": "UTILITY",
    "language": "en",
    "components": [
        {
            "type": "body",
            "text": "Hello, this is call me demo."
        },
        {
            "type": "buttons",
            "buttons": [
                {
                    "type": "PHONE_NUMBER",
                    "text": "call me",
                    "phone_number": "13320xxx6"
                }
            ]
        }
    ]
}
```

- 通过Whatsapp通话 [WhatsApp应用内通话]

```json
{
    "appkey": "xxx",
    "messaging_product": "whatsapp",
    "business_phone": "xxx",
    "name": "whatsapp_phone_ttl",
    "category": "MARKETING",
    "language": "en",
    "components": [
        {
            "text": "Hello, this is call by whatsapp demo.",
            "type": "BODY"
        },
        {
            "buttons": [
                {
                    "text": "Call on WhatsApp",
                    "type": "VOICE_CALL"
                }
            ],
            "type": "BUTTONS"
        }
    ]
}
```

## 通话权限申请

```json
{
   "appkey": "xxx",
    "messaging_product": "whatsapp",
    "business_phone": "xxx",
    "name": "call_permission",
    "category": "MARKETING",
    "language": "en",
    "components": [
        {
            "text": "Would you like to receive a call from one of our representatives?",
            "type": "BODY"
        },
        {
            "type": "CALL_PERMISSION_REQUEST"
        }
    ]
}
```

- Android 深度链接
```json
{
    "components": [
        {
            "type": "BODY",
            "text": "Test app id"
        },
        {
            "buttons": [
                {
                    "type": "URL",
                    "url": "https://xxx",
                    "app_deep_link": {
                        "android_deep_link": "website://xxx",
                        "meta_app_id": 12345678909234892
                    },
                    "text": "Learn More"
                }
            ],
            "type": "BUTTONS"
        }
    ],
    "messaging_product": "whatsapp",
    "language": "en",
    "business_phone": "xxx",
    "name": "tuuur",
    "appkey": "xxx",
    "category": "MARKETING"
}
```


- 轮播模板示例，对应发送API中的轮播模板示例
```json
{
    "appkey": "xxx",
    "messaging_product": "whatsapp",
    "business_phone": "xxx",
    "name": "carousel_template_media_cards_v1",
    "language": "en_US",
    "category": "marketing",
    "components": [
        {
            "type": "body",
            "text": "Rare succulents for sale! {{1}}, add these unique plants to your collection. Each of these rare succulents are {{2}} if you checkout using code {{3}}. Shop now and add some unique and beautiful plants to your collection!",
            "example": {
                "body_text": [
                    [
                        "Pablo",
                        "30%",
                        "30OFF"
                    ]
                ]
            }
        },
        {
            "type": "carousel",
            "cards": [
                {
                    "components": [
                        {
                            "type": "header",
                            "format": "image",
                            "example": {
                                "header_handle": [
                                    "4:bWtsLmpwZWc=:aW1hZ2UvanBlZw==:--_2A:e:1740735962::"
                                ]
                            }
                        },
                        {
                            "type": "body",
                            "text": "Add a touch of elegance to your collection with the beautiful Aloe 'Blue Elf' succulent. Its deep blue-green leaves have a hint of pink around the edges."
                        },
                        {
                            "type": "buttons",
                            "buttons": [
                                {
                                    "type": "quick_reply",
                                    "text": "Send me more like this!"
                                },
                                {
                                    "type": "url",
                                    "text": "Shop",
                                    "url": "https://www.luckyshrub.com/rare-succulents/{{1}}",
                                    "example": [
                                        "BLUE_ELF"
                                    ]
                                }
                            ]
                        }
                    ]
                },
                {
                    "components": [
                        {
                            "type": "header",
                            "format": "image",
                            "example": {
                                "header_handle": [
                                    "4:bWtsLmpwZWc=:aW1hZ2UvanBlZw==:--_2A:e:1740735962::"
                                ]
                            }
                        },
                        {
                            "type": "body",
                            "text": "The Crassula Buddha's Temple is sure to be a conversation starter with its tiny temple shaped leaves, intricate details, and lacy texture."
                        },
                        {
                            "type": "buttons",
                            "buttons": [
                                {
                                    "type": "quick_reply",
                                    "text": "Send me more like this!"
                                },
                                {
                                    "type": "url",
                                    "text": "Shop",
                                    "url": "https://www.luckyshrub.com/rare-succulents{{1}}",
                                    "example": [
                                        "BUDDHA"
                                    ]
                                }
                            ]
                        }
                    ]
                },
                {
                    "components": [
                        {
                            "type": "header",
                            "format": "image",
                            "example": {
                                "header_handle": [
                                    "4:bWtsLmpwZWc=:aW1hZ2UvanBlZw==:--_2A:e:1740735962::"
                                ]
                            }
                        },
                        {
                            "type": "body",
                            "text": "The Echeveria 'Black Prince' is a stunning succulent, with near-black leaves, adorned with a hint of green around the edges, giving it its striking appearance."
                        },
                        {
                            "type": "buttons",
                            "buttons": [
                                {
                                    "type": "quick_reply",
                                    "text": "Send me more like this!"
                                },
                                {
                                    "type": "url",
                                    "text": "Shop",
                                    "url": "https://www.luckyshrub.com/rare-succulents{{1}}",
                                    "example": [
                                        "BLACK_PRINCE"
                                    ]
                                }
                            ]
                        }
                    ]
                }
            ]
        }
    ]
}
```

- 竞价消息模板
1. 在创建模板时设置最高出价（max-price）。  
2. 在发送消息时，你还可以通过添加最高出价乘数（per_message_bid_multiplier，可选）进一步细化每条消息的最高出价。
3. 移除最高出价：最高出价一旦设置后不可移除。若想按平台报价费率计费，请创建一个不带最高出价的新模板。
body（application/json） 参数：
```json
{
    "appkey": "xxx",
    "business_phone": "xxx",
    "messaging_product": "whatsapp",
    "category": "MARKETING",
    "name": "bid_spec",
    "language": "en",
    "components": [
        {
            "type": "BODY",
            "text": "what is you answer?"
        },
        {
            "type": "HEADER",
            "text": "this is my question",
            "format": "TEXT"
        },
        {
            "type": "FOOTER",
            "text": "thank you faceback"
        },
        {
            "type": "BUTTONS",
            "buttons": [
                {
                    "type": "QUICK_REPLY",
                    "text": "happy answer"
                }
            ]
        }
    ],
    "optimization_spec": {
        "bid_amount": 86000,
        "bid_strategy": "LOWEST_COST_WITH_BID_CAP",
        "bid_country_multiplier_overrides": { "IN": 1.2, "MX": 0.8 }
    }
}
```

## 响应参数

参数名 | 类型 | 说明
-- | -- | --
code | Integer | 结果编码
data | JsonObject | 请求结果
message | String | 请求结果说明

- data JsonObject 参数：

参数名 | 类型 | 说明
-- | -- | --
id| String| 模板id
status  | String | 一般为APPROVED，REJECTED，PENDING<br>审核状态枚举枚举值: <br>APPROVED: 使用中 IN_APPEAL: 已提出上诉 <br>PENDING: 待处理 REJECTED: 已拒绝 <br>PENDING_DELETION: 待删除 DELETED: 已删除 <br>DISABLED: 不可用 PAUSED: 暂时停用 LIMIT_EXCEEDED: 超出限制
category|String| 枚举值：MARKETING,UTILITY,AUTHENTICATION

模板状态更新事件webhook.event。值可以是：
APPROVED — 表示模板已获批准，现可在模板消息中发送。
ARCHIVED — 表示模板因不再使用而被归档。除非取消归档，否则已归档的模板预定将在 28 天后删除。
UNARCHIVED — 表示模板已取消归档并恢复到之前的状态。
DELETED — 表示模板已被删除。
DISABLED — 表示模板因用户反馈而被禁用。
FLAGGED — 表示模板收到了负面反馈，有被禁用的风险。
IN_APPEAL — 表示模板处于申诉流程。
LIMIT_EXCEEDED — 表示 WhatsApp Business 业务账户模板已达到其模板限制。
LOCKED — 表示模板已被锁定，无法编辑。
PAUSED — 表示模板已被暂停。
PENDING — 表示模板正在接受模板审核。
REINSTATED — 表示模板不再被标记或禁用，可以再次通过模板消息发送。
PENDING_DELETION — 表示模板已通过 WhatsApp 管理工具被删除。
REJECTED — 表示模板已被拒。您可以编辑模板以重新提交模板审核，或者针对未通过审核的模板提出申诉。

## 响应示例
### 成功示例
```json
{
    "code": 0,
    "data": {
        "id": "3160xxxxxxx3536",
        "category": "MARKETING",
        "status": "APPROVED"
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

### 支持的模板语言

语言 | 代码 |   | 语言 | 代码 |   | 语言 | 代码
-- | -- | -- | -- | -- | -- | -- | --
Afrikaans | af |   | Greek | el |   | Portuguese   (BR) | pt_BR
Albanian | sq |   | Gujarati | gu |   | Portuguese   (POR) | pt_PT
Arabic | ar |   | Hebrew | he |   | Punjabi | pa
Azerbaijani | az |   | Hindi | hi |   | Romanian | ro
Bengali | bn |   | Hungarian | hu |   | Russian | ru
Bulgarian | bg |   | Indonesian | id |   | Serbian | sr
Catalan | ca |   | Irish | ga |   | Slovak | sk
Chinese (CHN) | zh_CN |   | Italian | it |   | Slovenian | sl
Chinese   (HKG) | zh_HK |   | Japanese | ja |   | Spanish | es
Chinese   (TAI) | zh_TW |   | Kannada | kn |   | Spanish   (ARG) | es_AR
Croatian | hr |   | Kazakh | kk |   | Spanish   (SPA) | es_ES
Czech | cs |   | Korean | ko |   | Spanish   (MEX) | es_MX
Danish | da |   | Lao | lo |   | Swahili | sw
Dutch | nl |   | Latvian | lv |   | Swedish | sv
English | en |   | Lithuanian | lt |   | Tamil | ta
English   (UK) | en_GB |   | Macedonian | mk |   | Telugu | te
English   (US) | en_US |   | Malay | ms |   | Thai | th
Estonian | et |   | Marathi | mr |   | Turkish | tr
Filipino | fil |   | Norwegian | nb |   | Ukrainian | uk
Finnish | fi |   | Persian | fa |   | Urdu | ur
French | fr |   | Polish | pl |   | Uzbek | uz
German | de |   |   |   |   | Vietnamese | vi