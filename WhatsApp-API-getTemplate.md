# 查询消息模板
通过API查询WhatsApp应用下的单个号码绑定的消息模板
- URL：`https://api2.nxcloud.com/api/wa/getTemplate`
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
| action       | String       | 是           | getTemplate                      | WhatsApp业务操作，取固定值“getTemplate”                     |
| sign         | String       | 是           | 6e95xxx826 | API入参参数签名，[签名算法](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A) |

### body参数：
参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
appkey| String | 是 | | 牛信云WhatsApp应用的appkey
**business_phone** | String | 是 | 86158xxx1795 | 商户的WhatsApp号码列表，需要带国码,如185xxx99
messaging_product | String | 是 | whatsapp | 发送消息的通道，应用于WhatsApp消息的发送时，值必须为“whatsapp”
after| String | 否 | | 向后分页游标值
before| String | 否 | | 向前分页游标值
limit| integer| 否 | | 每页模板数量 (为空 limit则默认值为20)
name| String | 否 | | 模板名称(会返回同名的不同语言模板)
source| String | 否 | | 模板来源  source=AUTO_GENERATED 表示查询自动创建的模板，自动创建的模板不支持删除和编辑；source=MANUAL 手动创建的模板
optimization_spec| Integer | 否 | 1 | 如果想要获得竞价消息的竞价数据配置。则传入参数optimization_spec=1,查询结果或返回竞价数据配置
####  同一名称下的多个不同语言版本，视为1个模板
## 请求示例
body（application/json） 参数：
```json
{
    "business_phone": "185xxx99",
    "appkey": "jh42xxxd434",
    "messaging_product": "whatsapp"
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
data  | array[templateInfo object] | 模板信息数组
paging| object                     | 分页信息

- templateInfo object参数：

参数名 | 类型 | 说明
-- | -- | --
id      | string | 模板ID
category| string | 模板类型
language| string | 模板语言
name    | string | 模板名称
library_template_name    | string | 模板库名称【通过模板库创建的模板】
status  | string | 审核状态枚举 <br>枚举值: <br>APPROVED: 使用中 IN_APPEAL: 已提出上诉 <br>PENDING: 待处理 REJECTED: 已拒绝 <br>PENDING_DELETION: 待删除 DELETED: 已删除 <br>DISABLED: 不可用 PAUSED: 暂时停用 LIMIT_EXCEEDED: 超出限制
rejected_reason| string | 拒绝原因
quality_score| object| 模板质量
components| array[component object] | 模板组件
parameter_format|  string| 变量类型  POSITIONAL(数字)/NAMED(名称)

- quality_score object参数:

参数名 | 类型 | 说明
-- | -- | --
score| string | 模板质量枚举 <br>枚举值: <br>GREEN: 高 YELLOW: 中 <br>RED: 低 UNKNOWN: 质量待定

- component object参数:

参数名 | 类型 | 说明
-- | -- | --
type      | string | 组件类型,取值包括：HEADER, BODY, FOOTER, BUTTONS
format    | string | 仅type= HEADER时有此项，描述HEADER里内容的类型，类型包括TEXT，DOCUMENT，IMAGE， VIDEO
text      | string | type= HEADER且format=text时，为HEADER文本内容；<br>type=BODY时，为BODY的文本内容；<br>type=FOOTER时，为FOOTER的文本内容。
example   | object | 变量示例，当HEADER或者BODY内容中配置了变量及示例值时，有此项
buttons   | array[button object]| 仅type=BUTTONS时有此项，描述模板按钮的配置信息

- example object参数:

参数名 | 类型 | 说明
-- | -- | --
header_handle| string | 头部媒体资源链接
custom_header_handle_url| string | 自定义头部媒体资源链接，当创建/编辑时选择custom_header_handle_url 有值
header_text| array[string]| 头部文本变量示例，数组中仅有1个值
body_text| array[array[string]]| 内容文本变量示例，根据模板BODY的内容配置，数组中可能有1个或多个值

- button object参数: 

参数名 | 类型 | 说明
-- | -- | --
type| string | 按钮类型，包括QUICK_REPLY, URL , PHONE_NUMBER,COPY_CODE，FLOW . <br>1. QUICK_REPLY即快速回复按钮；<br>2. URL即行动号召url按钮;<br>3. PHONE_NUMBER即行动号召phone_number按钮;<br> 4. COPY_CODE 复制优化码 <br> 5. FLOW
text| string | 按钮上的显示文字
url| string | 行动号召按钮上配置的网址，仅type=URL时有此项
phone_number| string | 行动号召按钮上配置的电话，仅type= PHONE_NUMBER时有此项
example| array[string]| 示例的URL,例如:https://www.baidu.com/user
flow_id| string | 当type =Flow时有值, WhatsApp 提供的流程的唯一标识符。流程必须已发布
flow_action| string | 当type =Flow时有值, navigate 或 data_exchange 默认：navigate
navigate_screen| string | 当type =Flow时有值, 仅在 flow_action 为 navigate 时，此为必要项。流程的第一个屏幕的.

- optimization_spec object参数: 

参数名 | 类型 | 是否必须|说明
-- | --| -- | --
bid_amount | Integer | 必须 | 每 1,000 次消息送达的最高价格
bid_strategy | string | 必须 | 固定值LOWEST_COST_WITH_BID_CAP
bid_country_multiplier_overrides | Object | 非必须 | 目的地国家地图到竞价乘数,设置在optimization_spec内。键是 ISO 3166-1 alpha-2 国家/地区代码；每个值都是发送到该国家/地区的 bid_amount 应用的乘数。未列出的国家/地区使用 1.0 倍（未修改的 bid_amount）。关于bid_country_multiplier_overrides的限制最多 50 个条目。每个调整系数必须大于0，且最多为10。键必须是有效的 ISO 3166-1 alpha-2 国家/地区代码（例如 MX、IN、BR）。示例值 { "IN": 1.2, "MX": 0.8 }

- paging object参数:

参数名 | 类型 | 说明
-- | -- | --
cursors| object | 游标
next| string| next 不为空可向后翻页
previous| string| previous不为空可向前翻页

- cursors object参数:

参数名 | 类型 | 说明
-- | -- | --
before| string| 游标值(上一页)
after| string| 游标值(下一页)

## 响应示例
### 成功示例
```json
{
    "code": 0,
    "data": {
        "data": [
            {
                "components": [
                    {
                        "format": "TEXT",
                        "text": "ni{{1}}hao",
                        "type": "HEADER",
                        "example": {
                            "header_text": [
                                "AA"
                            ]
                        }
                    },
                    {
                        "text": "hello{{1}}world{{2}}hahah",
                        "type": "BODY",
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
                        "text": "I am footer",
                        "type": "FOOTER"
                    },
                    {
                        "buttons": [
                            {
                                "text": "I am QR1",
                                "type": "QUICK_REPLY"
                            },
                            {
                                "text": "I am QR2",
                                "type": "QUICK_REPLY"
                            }
                        ],
                        "type": "BUTTONS"
                    }
                ],
                "rejected_reason": "INVALID_FORMAT",
                "quality_score": {
                    "score": "UNKNOWN"
                },
                "parameter_format": "POSITIONAL",
                "name": "normal_text3",
                "language": "en_US",
                "id": "15xxxx67",
                "category": "OTP",
                "status": "REJECTED"
            }
        ],
        "paging": {
            "next": "https://graph.facebook.com/v15.0/10xxx925/message_templates?fields=id%2Ccategory%2Clanguage%2Cname%2Cstatus%2Ccomponents%2Crejected_reason%2Cquality_score&limit=20&after=MTkZD",
            "cursors": {
                "before": "MAZDZD",
                "after": "MTkZD"
            }
        }
    },
    "message": "请求成功"
}
```

### 竞价消息数据
```json
{
    "code": 0,
    "data": {
        "data": [
            {
                "components": [
                    {
                        "format": "TEXT",
                        "text": "this is my question",
                        "type": "HEADER"
                    },
                    {
                        "text": "what is you answer?",
                        "type": "BODY"
                    },
                    {
                        "text": "thank you faceback",
                        "type": "FOOTER"
                    },
                    {
                        "buttons": [
                            {
                                "text": "happy answer",
                                "type": "QUICK_REPLY"
                            }
                        ],
                        "type": "BUTTONS"
                    }
                ],
                "rejected_reason": "NONE",
                "parameter_format": "POSITIONAL",
                "name": "bid_spec",
                "language": "en",
                "id": "1819239772816403",
                "optimization_spec": {
                    "bid_amount": 95000.0,
                    "bid_strategy": "LOWEST_COST_WITH_BID_CAP"
                },
                "category": "MARKETING",
                "status": "APPROVED"
            }
        ],
        "paging": {
            "cursors": {
                "before": "QVFIU0tsV3BNQS1Icmp5dTJ2T3pGaEQtWHlvQjV6dlZAyUUE4UWFqVm53ZADNVWGY1VDBlMkxRdGs2ZAGp5bkZAHeTdkQnd0ODBmaV80WVVNX2NhRDQ0azQyOENB",
                "after": "QVFIU0tsV3BNQS1Icmp5dTJ2T3pGaEQtWHlvQjV6dlZAyUUE4UWFqVm53ZADNVWGY1VDBlMkxRdGs2ZAGp5bkZAHeTdkQnd0ODBmaV80WVVNX2NhRDQ0azQyOENB"
            }
        }
    },
    "message": "success"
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
