# 统计分析

- 模板统计分析的回溯期为90天
- 消息统计分析的回溯期为1年



## 功能

此 API 包含 2 个接口：

```
// 消息统计分析
/api/wa/messageAnalytics

// 模板统计分析
/api/wa/templateAnalytics
```

## 鉴权机制

鉴权规则请参考地址：[API接口调用约定](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A)

## 请求参数

### header参数：

| **参数名** | **类型** | **必选** | **示例值**                       | **说明**                                                     |
| ---------- | -------- | -------- | -------------------------------- | ------------------------------------------------------------ |
| accessKey  | String   | 是       | fme2na3kdi3ki                    | 用户身份标识                                                 |
| ts         | String   | 是       | 1655710885431                    | 当前请求的时间戳（单位是毫秒），牛信服务端允许用户端请求最大时间误差为60秒 |
| bizType    | String   | 是       | 2                                | WhatsApp业务类型，取固定值“2”                                |
| action     | String   | 是       | mt                               | WhatsApp业务操作，取固定值“mt”                               |
| sign       | String   | 是       | 6e9506557d1f289501d333ee2c365826 | API入参参数签名，[签名算法](https://github.com/nxtele/http-api-document/wiki/API接口调用约定) |





## 消息统计分析

提供与特定 WABA 关联的电话号码所发送和送达的消息数量


### 接口

- URL：`https://api2.nxcloud.com/api/wa/messageAnalytics`
- Method：`POST`
- Content-Type：`application/json`
- 需要鉴权：`是`

### body参数：

| 参数名            | 类型   | 必选 | 示例值     | 说明                                                         |
| ----------------- | ------ | ---- | ---------- | ------------------------------------------------------------ |
| appkey            | String | 是   | pem28kje   | 应用appkey                                                   |
| messaging_product | String | 是   | whatsapp   | 值必须为“whatsapp”                                           |
| business_phone    | String | 是   | 86133xxx   | 商户的WhatsApp号码，需要带国码。如86158xxxx1795              |
| start             | Long   | 是   | 1764547200 | 检索分析数据时所依日期范围的开始时间戳。(按照waba时区设置)   |
| end               | Long   | 是   | 1766275200 | 检索分析数据时所依日期范围的结束时间戳。(按照waba时区设置)   |
| granularity       | String | 否   | day        | 检索分析数据时依照的精细度。支持的选项：half_hour(半小时维度) day(日维度)  month(月维度) 如果此参数省略，系统将仅返回day的分析数据。 |

### 请求示例  

- day

```json
{
    "appkey": "nIqwJk8p",
    "business_phone": "5214429803155",
    "messaging_product": "whatsapp",
    "start": 1765987200,
    "end": 1766160000,
    "granularity":"day"
}
```

- month

```json
{
    "appkey": "nIqwJk8p",
    "business_phone": "5214429803155",
    "messaging_product": "whatsapp",
    "start": 1764547200,
    "end": 1766275200,
    "granularity":"month"
}
```

### 响应结果

| 参数    | 类型          | 描述     |
| ------- | ------------- | -------- |
| code    | Integer       |          |
| message | String        |          |
| `data`  | Array[Object] | 返回结构 |

#### data Array[Object]

| 参数      | 类型 | 描述                         |
| --------- | ---- | ---------------------------- |
| start     | Long | 开始时间戳(按照waba时区返回) |
| end       | Long | 结束时间戳(按照waba时区返回) |
| sent      | Long | 发送量                       |
| delivered | Long | 送达量                       |

#### 响应示例  SUCCESS

```json
{
    "code": 0,
    "data": {
        "data": [
            {
                "start": 1765987200,
                "end": 1766073600,
                "delivered": 4609,
                "sent": 4679
            },
            {
                "start": 1766073600,
                "end": 1766160000,
                "delivered": 4387,
                "sent": 4452
            }
        ],
        "granularity": "DAY"
    },
    "message": "请求成功"
}
```

#### 响应示例 FAIL

```json
{
    "code": 0,
    "data": {
        "error": {
            "error_user_title": "Insight Time Window For Monthly Data Invalid",
            "code": 100.0,
            "error_subcode": 2388087.0,
            "message": "Invalid parameter",
            "type": "OAuthException",
            "is_transient": false,
            "fbtrace_id": "ANC18rIMBcSBefSnVQSpdBO",
            "error_user_msg": "Too small time window to get monthly granularity data."
        }
    },
    "message": "请求成功"
}
```





## 模板成效分析

模板分析数据会描述模板已发送、已送达和已阅读的数量以及模板中网址按钮或快速回复按钮的点击量。此外，已接入Lite版营销消息的商家可以追踪站外转化指标。按照WABA 时区的默认时区，以每日的精细程度返回数据，回溯窗口期最长可达90天。

#### 限制

- 按钮点击量分析仅适用于归类为 `MARKETING` 或 `UTILITY` 的模板。

- WhatsApp 模板消息的已读和点击事件数据的追溯期最长为自消息发送当天起 7 天的时间。7 天的窗口期过后，相应的已读/点击量将重置为零，且系统不会再记录这些消息的后续更新。


### 接口

- URL：`https://api2.nxcloud.com/api/wa/templateAnalytics`
- Method：`POST`
- Content-Type：`application/json`
- 需要鉴权：`是`

### body参数：

| 参数名            | 类型          | 必选 | 示例值                      | 说明                                                         |
| ----------------- | ------------- | ---- | --------------------------- | ------------------------------------------------------------ |
| appkey            | String        | 是   | pem28kje                    | 应用appkey                                                   |
| messaging_product | String        | 是   | whatsapp                    | 值必须为“whatsapp”                                           |
| business_phone    | String        | 是   | 86133xxx                    | 商户的WhatsApp号码，需要带国码。如86158xxxx1795              |
| template_name     | Array[String] | 是   | ["marketing_en_w"]          | 模板名称数组，支持多个最多支持10个                           |
| language          | String        | 否   | en_US                       | 模板语言，如果存在同名模板，可以通过模板语言精确查询         |
| start             | String        | 是   | 2025-12-21                  | 检索分析数据时所依日期范围的开始时间。可以表示为YYYY-MM-DD 格式的日期字符串。由于模板分析数据在 UTC 时区是以每日的精细程度提供，未对应 0:00 UTC 的开始时间 Unix 时间戳将调整回当前日期的 00:00 UTC。 |
| end               | String        | 是   | 2025-12-23                  | 检索分析数据时所依日期范围的结束时间。可以表示为YYYY-MM-DD 格式的日期字符串。由于模板分析数据在 UTC 时区是以每日的精细程度提供，未对应 0:00 UTC 的结束时间 Unix 时间戳将调整回当前日期的 00:00 UTC。 |
| product_type      | String        | 否   | marketing_messages_lite_api | 如果此参数省略，系统将仅返回marketing_messages_lite_api 的分析数据。 `cloud_api`：验证和通知模板设置该值。`marketing_messages_lite_api`：营销模板设置该值 |

### 请求示例  

- marketing_messages_lite_api

```json
{
    "appkey": "nIqwJk8p",
    "business_phone": "5214429803155",
    "messaging_product": "whatsapp",
    "template_name": ["marketing_en_w"],
    "start": "2025-12-21",
    "end": "2025-12-23",
    "product_type": "marketing_messages_lite_api"
}
```

- cloud_api

```json
    "appkey": "nIqwJk8p",
    "business_phone": "5214429803155",
    "messaging_product": "whatsapp",
    "template_name": ["otp_en_w"],
    "start": "2025-12-21",
    "end": "2025-12-23",
    "product_type": "cloud_api"
}
```

### 响应结果

| 参数    | 类型          | 描述     |
| ------- | ------------- | -------- |
| code    | Integer       |          |
| message | String        |          |
| `data`  | Array[Object] | 返回结构 |

#### data Array[Object]

| 参数          | 类型          | 描述                         |
| ------------- | ------------- | ---------------------------- |
| template_id   | String        | 模板id                       |
| template_name | String        | 模板名称                     |
| start         | Long          | 开始时间戳(按照waba时区返回) |
| end           | Long          | 结束时间戳(按照waba时区返回) |
| sent          | Long          | 发送量                       |
| delivered     | Long          | 送达量                       |
| read          | Long          | 已读量                       |
| clicked       | Array[Object] | 点击量                       |

#### clicked Array[Object]

返回的**点击量指标**是一组 JSON 对象，每个 JSON 对象都包含一种类型和值。仅为 `MARKETING` 或 `UTILITY` 类模板返回网址按钮和快速回复按钮的点击量。

| 参数           | 类型   | 描述                                                         |
| -------------- | ------ | ------------------------------------------------------------ |
| button_content | String | 按钮内容                                                     |
| count          | Long   | 点击量                                                       |
| type           | 类型   | `url_button` — 网址按钮的点击量总数。`unique_url_button` — 点击的独立用户人数可追踪点击过某一按钮的不同 WhatsApp 账户数目。该指标能帮助您了解参与您行动号召的个人用户数量，同时消除同一收件人的重复点击数，提供准确的参与度衡量。 |

#### 响应示例  SUCCESS

```json
{
    "code": 0,
    "data": {
        "data": [
            {
                "template_name": "imc_106906050951096_1766395139000_5279_1_1766395165",
                "read": 0,
                "start": 1766246400,
                "template_id": "759755866417425",
                "end": 1766332800,
                "delivered": 0,
                "sent": 0,
                "clicked": [
                    {
                        "button_content": "Aprovechar la oportunidad",
                        "count": 0,
                        "type": "url_button"
                    },
                    {
                        "button_content": "Aprovechar la oportunidad",
                        "count": 0,
                        "type": "unique_url_button"
                    }
                ]
            },
            {
                "template_name": "imc_106906050951096_1766395139000_5279_1_1766395165",
                "read": 0,
                "start": 1766332800,
                "template_id": "759755866417425",
                "end": 1766419200,
                "delivered": 0,
                "sent": 0,
                "clicked": [
                    {
                        "button_content": "Aprovechar la oportunidad",
                        "count": 0,
                        "type": "url_button"
                    },
                    {
                        "button_content": "Aprovechar la oportunidad",
                        "count": 0,
                        "type": "unique_url_button"
                    }
                ]
            },
            {
                "template_name": "imc_106906050951096_1766395139000_5279_1_1766395165",
                "read": 20811,
                "start": 1766419200,
                "template_id": "759755866417425",
                "end": 1766505600,
                "delivered": 37480,
                "sent": 40816,
                "clicked": [
                    {
                        "button_content": "Aprovechar la oportunidad",
                        "count": 5965,
                        "type": "url_button"
                    },
                    {
                        "button_content": "Aprovechar la oportunidad",
                        "count": 5462,
                        "type": "unique_url_button"
                    }
                ]
            }
        ]
    },
    "message": "请求成功"
}
```

#### 响应示例 FAIL

```json
{
    "code": 0,
    "data": {
        "error": {
            "error_user_title": "Incorrect Start and End Times",
            "code": 100.0,
            "error_subcode": 4182001.0,
            "message": "Invalid parameter",
            "error_data": "End time must be within the query period of the last 90 days.",
            "error_user_msg": "Start time must be earlier than end time."
        }
    },
    "message": "请求成功"
}
```



## 获取数据集

使用此端点获取数据集。

### 接口

- URL：`https://api2.nxcloud.com/api/wa/getDataset`
- Method：`POST`
- Content-Type：`application/json`
- 需要鉴权：`是`

### body参数：

| 参数名            | 类型   | 必选 | 示例值   | 说明                                                         |
| ----------------- | ------ | ---- | -------- | ------------------------------------------------------------ |
| appkey            | String | 是   | pem28kje | 应用appkey                                                   |
| messaging_product | String | 是   | whatsapp | 发送消息的通道，应用于WhatsApp消息的发送时，值必须为“whatsapp” |
| business_phone    | String | 是   | 86133xxx | 商户的WhatsApp号码，需要带国码。如86158xxxx1795              |

### 请求示例

```json
{
    "appkey": "xxx",
    "messaging_product": "whatsapp",
    "business_phone": "xxx"
}
```

### 响应结果

| 参数   | 类型          | 描述             |
| ------ | ------------- | ---------------- |
| `data` | Array[Object] | 包含：数据集信息 |

#### data Array[Object]

| 参数 | 类型   | 描述       |
| ---- | ------ | ---------- |
| id   | String | 数据集id   |
| name | String | 数据集名称 |

#### 响应示例 SUCCESS

```json
{
    "code": 0,
    "data": {
        "data": [
            {
                "name": "capi_dataset",
                "id": "263073281065xxx"
            }
        ]
    },
    "message": "请求成功"
}
```

#### 响应示例 SUCCESS [未创建数据集]

```json
{
    "code": 0,
    "data": {
        "data": []
    },
    "message": "请求成功"
}
```



#### 响应示例 FAIL

```json
{
    "code": 9002,
    "data": null,
    "message": "Phone number error"
}
```



## 上报数据集事件

使用此端点上报数据集事件。

### 接口

- URL：`https://api2.nxcloud.com/api/wa/eventsByPhone`
- Method：`POST`
- Content-Type：`application/json`
- 需要鉴权：`是`

### body参数：

| 参数名            | 类型          | 必选 | 示例值   | 说明                                                         |
| ----------------- | ------------- | ---- | -------- | ------------------------------------------------------------ |
| appkey            | String        | 是   | pem28kje | 应用appkey                                                   |
| messaging_product | String        | 是   | whatsapp | 发送消息的通道，应用于WhatsApp消息的发送时，值必须为“whatsapp” |
| business_phone    | String        | 是   | 86133xxx | 商户的WhatsApp号码，需要带国码。如86158xxxx1795              |
| data              | Array[Object] | 是   |          | 自定义事件内容                                               |

#### data Array[Object]

| 参数名            | 类型          | 必选 | 示例值             | 说明                                                         |
| ----------------- | ------------- | ---- | ------------------ | ------------------------------------------------------------ |
| event_name        | String        | 是   | Purchase           | 标准事件或自定义事件的名称.。示例值ViewContent, Search, AddToCart, AddToWishlist, InitiateCheckout, AddPaymentInfo, Purchase, Lead, Other |
| event_time        | String        | 是   | 1764125989         | Unix 时间戳（以秒为单位），表示事件的实际发生时间，您必须以格林威治标准时间 (GMT) 时区格式发送该日期。 |
| action_source     | String        | 是   | business_messaging | 您可通过此字段指定转化发生的位置。了解事件发生的位置有助于确保将广告投放至正确的受众。您可在 `action_source` 字段中发送的值如下： `email` — 转化通过邮件发生。 `website` — 转化在网站上完成。 `app` — 转化在移动应用上完成。 `phone_call` — 转化通过电话完成。 `chat` — 转化通过消息应用、短信或在线消息功能完成。 `physical_store` — 转化在实体店面对面完成。 `system_generated` — 转化自动发生，例如将订阅续费设置为每月自动支付。 `business_messaging` — 转化是通过 Messenger、Instagram 或 WhatsApp 的直达广告产生的。 `other` — 转化通过本文未列出的其他方式完成。 |
| messaging_channel | Array[Object] | 是   | whatsapp           | 固定值 whatsapp                                              |
| user_data         | Object        | 是   |                    | 包含客户信息数据的映射                                       |
| custom_data       | Object        | 否   |                    | 包含事件其他企业数据的映射。                                 |

#### user_data  Object

| 参数名                       | 类型   | 必选 | 示例值 | 说明                                                         |
| ---------------------------- | ------ | ---- | ------ | ------------------------------------------------------------ |
| whatsapp_business_account_id | String | 是   |        | wabaId                                                       |
| ctwa_clid                    | String | 是   |        | Meta 为 WhatsApp 直达广告生成的编号。Click to WhatsApp ad click ID。WhatsApp 直达广告点击编号 (ctwa_clid) 是一个个人标识符，对每次点击而言都是唯一的。当用户进入来自 WhatsApp 直达广告所发起的对话时，该标识将提供给商家。该标识符需要通过上报事件 API 调用发回给 Meta。ctwa_clid 字段可从消息 Webhook 下的引用对象中获取。 |

### 请求示例

```json
{
    "appkey": "8eoKFyos",
    "messaging_product": "whatsapp",
    "business_phone": "xxx",
    "data": [
        {
            "event_name": "Purchase",
            "event_time": 1764125989,
            "action_source": "business_messaging",
            "messaging_channel": "whatsapp",
            "user_data": {
                "whatsapp_business_account_id": "xxx",
                "ctwa_clid": "DDDAfeg_NKU066K1Vaq0ymlzZyQB89i1g7z5i1MxOQmLcUC1DH_aBdTDItHj_fYNC_YyKKVph_S2c6dDsEC5PpMGB9XBaJn_xhmfobFaprPcP6O3xTXn8r-hs0h09erpF3XMWY3III8-g"
            },
            "custom_data": {
                "currency": "USD",
                "value": 123
            }
        }
    ]
}
```

### 响应结果

| 参数    | 类型    | 描述     |
| ------- | ------- | -------- |
| code    | Integer |          |
| message | String  |          |
| `data`  | Object  | 返回结构 |



#### 响应示例  SUCCESS [事件上报成功]

```json
{
    "code": 0,
    "data": {
        "events_received": 1.0,
        "messages": [],
        "fbtrace_id": "AJoWFO4juxSZdyGt3z1SdjC"
    },
    "message": "请求成功"
}
```



#### 响应示例  SUCCESS [未设置数据集 进行上报事件则无效]

```json
{
    "code": 0,
    "data": {},
    "message": "请求成功"
}
```



#### 响应示例  FAIL [ctwa_clid无效]

```json
{
    "code": 0,
    "data": {
        "error": {
            "error_user_title": "Messaging Event Invalid Ctwa Clid",
            "code": 100.0,
            "error_subcode": 2804087.0,
            "message": "Invalid parameter",
            "type": "OAuthException",
            "is_transient": false,
            "fbtrace_id": "ALcL1CqdOavWvME2aZqT7qo",
            "error_user_msg": "The ctwa_clid parameter is invalid, please provide a valid value for the ctwa_clid parameter in user data."
        }
    },
    "message": "请求成功"
}
```



#### 响应示例  FAIL [whatsapp_business_account_id无效]

```json
{
    "code": 0,
    "data": {
        "error": {
            "error_user_title": "Invalid WhatsApp Business Account ID",
            "code": 100.0,
            "error_subcode": 2804115.0,
            "message": "Invalid parameter",
            "type": "OAuthException",
            "is_transient": false,
            "fbtrace_id": "AN5FCwDtHuWzo06WCXXYnrG",
            "error_user_msg": "The whatsapp_business_account_id parameter provided for your Purchase events with business_messaging action source from whatsapp channel is invalid. Provide a valid value for the whatsapp_business_account_id parameter in user data."
        }
    },
    "message": "请求成功"
}
```

