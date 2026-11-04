# 编辑消息模板
在WhatsApp应用下的指定的单个号码编辑指定的消息模板。<br>
需要注意的是，如果创建模板时使用了富媒体交互模板，需要同时提交富媒体示例文件，富媒体示例文件通过“模板示例媒体上传”API接口上传。

- URL：`https://api2.nxcloud.com/api/wa/updateTemplate`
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
| action       | String       | 是           | updateTemplate                      | WhatsApp业务操作，取固定值“updateTemplate”                     |
| sign         | String       | 是           | 6e95xxx826 | API入参参数签名，[签名算法](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A) |

### body参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
appkey| String | 是 | | 牛信云WhatsApp应用的appkey
**business_phone** | String | 是 | 86158xxx1795 | 商户的WhatsApp号码列表，需要带国码,如185xxx99
messaging_product | String | 是 | whatsapp | 发送消息的通道，应用于WhatsApp消息的发送时，值必须为“whatsapp”
category| String | 否 |MARKETING| 模板类型，模板被拒时可修改类型 <br>枚举值: <br>"MARKETING" : "包括促销或优惠、信息更新或邀请客户回应/采取行动的信息。任何不符合效用或身份验证用途均为营销",<br>"UTILITY" : "促成商定的某个具体请求或交易，或向客户提供与进行中的交易相关的最新信息，包括售后通知和定期账单",<br>"AUTHENTICATION" ："使商家可以使用一次性密码验证用户身份，可能会在登录过程的多个步骤中出现（如帐号认证、帐号找回、诚信挑战）"
template_id| String | 是 | | 模板id
components| array[component object]| 是 | | 模板组件
optimization_spec | optimization_spec Object| 否 | | 设置竞价消息的最高价格

- component object参数:

参数名 | 类型 |是否必须| 说明
-- | -- | -- | --
type      | string |必须| 组件类型，取值包括：HEADER, BODY, FOOTER, BUTTONS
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
type| string | 必须/无 | 按钮类型，包括QUICK_REPLY, URL , PHONE_NUMBER,COPY_CODE，FLOW . <br>1. QUICK_REPLY即快速回复按钮；<br>2. URL即行动号召url按钮;<br>3. PHONE_NUMBER即行动号召phone_number按钮;<br> 4. COPY_CODE 复制优化码 <br> 5. FLOW
text| string | 必须 | 按钮的显示文字
url| string | 必须/无 | 行动号召按钮上配置的网址，仅type=URL时为必须项。如果是动态url，则需带上后缀变量{{1}}。
phone_number| string | 必须/无 | 行动号召按钮上配置的电话，仅type= PHONE_NUMBER时为必须项
example| array[string]| 必须/无 | 必须/无 | type=URL，且为动态url时为必须项，例如:https://www.baidu.com/user <br> type=COPY_CODE,为必填项，并且类型为String
otp_type | string | 必须/无 | 验证码按钮类型  固定值  ONE_TAP 或者 COPY_CODE ；ONE_TAP的含义是一键填充  COPY_CODE的含义是复制验证码
autofill_text | string | 必须/无 | 自动填充按钮文本，展示在按钮上的文案，仅otp_type = ONE_TAP 时为必须项
package_name| string | 必须/无 | 安卓包名，仅otp_type = ONE_TAP 时为必须项
signature_hash| string | 必须/无 | 应用hash，仅otp_type = ONE_TAP 时为必须项
flow_id| string | 必须/无 | 当type =Flow时有值, WhatsApp 提供的流程的唯一标识符。流程必须已发布
flow_action| string | 必须/无 | 当type =Flow时有值, navigate 或 data_exchange 默认：navigate
navigate_screen| string | 必须/无 | 当type =Flow时有值, 仅在 flow_action 为 navigate 时，此为必要项。流程的第一个屏幕的.

- optimization_spec object参数: 

参数名 | 类型 | 是否必须|说明
-- | --| -- | --
bid_amount | Integer | 必须 | 每 1,000 次消息送达的最高价格
bid_strategy | string | 必须 | 固定值LOWEST_COST_WITH_BID_CAP
bid_country_multiplier_overrides | Object | 非必须 | 目的地国家地图到竞价乘数,设置在optimization_spec内。键是 ISO 3166-1 alpha-2 国家/地区代码；每个值都是发送到该国家/地区的 bid_amount 应用的乘数。未列出的国家/地区使用 1.0 倍（未修改的 bid_amount）。关于bid_country_multiplier_overrides的限制最多 50 个条目。每个调整系数必须大于0，且最多为10。键必须是有效的 ISO 3166-1 alpha-2 国家/地区代码（例如 MX、IN、BR）。示例值 { "IN": 1.2, "MX": 0.8 }

## 请求示例
body（application/json） 参数：
```json
{
    "appkey": "8exxxs",
    "messaging_product": "whatsapp",
    "business_phone": "185xxx99",
    "template_id": "15125xxxx5168",
    "category": "MARKETING",
    "components": [
        {
            "type": "BODY",
            "text": "Your code is {{1}}.",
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


- 更新模板 并更新竞价消息配置
```json
{
    "messaging_product": "whatsapp",
    "appkey": "xxx",
    "business_phone": "xxx",
    "template_id": "181923977xxx16403",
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
    "optimization_spec": {
        "bid_amount": 96000,
        "bid_strategy": "LOWEST_COST_WITH_BID_CAP"
    }
}
```

- 更新模板 只更新竞价消息配置
1. 您可以对最初创建时已设置最高价格的模板更新 optimization_spec。适用相同的参数。
您不能向创建时没有设置最高价格的现有模板添加 optimization_spec。您必须创建包含 optimization_spec 的新模板。每小时最多编辑 100 次，每天最多 2,400 次
2. 移除最高出价：最高出价一旦设置后不可移除。若想按平台报价费率计费，请创建一个不带最高出价的新模板
```json
{
    "messaging_product": "whatsapp",
    "appkey": "xxx",
    "business_phone": "xxx",
    "template_id": "1819239772816403",
    "optimization_spec": {
        "bid_amount": 95000,
        "bid_strategy": "LOWEST_COST_WITH_BID_CAP"
    }
}
```

```json
{
    "messaging_product": "whatsapp",
    "appkey": "xxx",
    "business_phone": "xxx",
    "template_id": "1819239772816403",
    "optimization_spec": {
        "bid_amount": 95000,
        "bid_strategy": "LOWEST_COST_WITH_BID_CAP",
        "bid_country_multiplier_overrides": { "IN": 1.4, "MX": 0.9 }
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
success| Boolean| 修改结果

## 响应示例
### 成功示例
```json
{
    "code": 0,
    "data": {
        "success": true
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

