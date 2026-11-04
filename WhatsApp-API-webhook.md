# WhatsApp Webhook

对提供的webhook地址，进行WhatsApp业务相关的推送信息（目前webhook支持推送[状态回复](#状态回复)，[消息回复](#消息回复)，[模板状态更新](#模板状态更新)，[WABA账号更新](#WABA账号更新)）

收到HTTP 200 OK代表已接受NXCLOUD的回执推送，NXCLOUD将本次请求视为已完成。
如果收到HTTP ERROR信息，NXCLOUD将在后续短时间内进行失败重试。最多重试10次。

- URL：`webhook_url`
- Method：`POST`
- Content-Type：`application/json`

## 状态回复

对调用WhatsApp-API发送消息的场景，提供消息的回执情况

### 验签说明

对于客户应用配置了`回执加签算法`，所有的回执请求服务端都会进行加签处理，客户端可自行对回执请求进行验签处理，验签算法请参照[签名算法](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A#yFiqL)

### 响应参数

body参数：

| 参数名            | 类型                  | 说明                                                         |
| ----------------- | --------------------- | ------------------------------------------------------------ |
| statuses          | array[statuses Object]  | 状态对象                                                     |
| contacts          | array[contact Object] | 仅针对“已发送”、“已送达”和“已读”状态消息返回。对于 `failed` 状态消息 Webhook，将被完全省略。 |
| business_phone    | String                | 商户电话                                                     |
| messaging_product | String                | 消息类型，固定值”whatsapp“                                   |

- statuses Object参数：

| 参数名                   | 类型                | 说明                                                         |
| ------------------------ | ------------------- | ------------------------------------------------------------ |
| conversation             | Object              | 会话信息                                                     |
| errors                   | array[error Object] | 错误信息                                                     |
| recipient_id             | String              | 用户的电话号码【用户采用匿名化后，该字段可能没有值】  或者是群组id       |
| recipient_user_id        | String              | 如果您将消息发送给用户的 BSUID 或父级 BSUID，此属性会被设为该用户的 BSUID 或父级 BSUID。否则，这会被省略。 |
| parent_recipient_user_id | String              | 如果您已启用父级 BSUID，此属性会被设为用户的父级BSUID。否则，这会被完全省略。 |
| timestamp                | String              | 回调时间戳                                                   |
| status                   | String              | 消息的状态，[sent（已发送）](#消息已发送)，[delivered（已送达)](#消息已送达)，[read（已读）](#消息已读)，[failed（发送失败）](#消息发送失败) |
| id                       | String              | 消息ID（发送消息时返回的ID）                                 |
| costs                    | array[cost Object]  | 费用信息                                                     |
| meta_message_id          | String              | meta原始消息ID, 该字段不一定存在；<br> 发送引用消息时可能用到该字段值，id与meta_message_id <br>并存时使用meta_message_id作为被引用的消息id，否则使用id |
| biz_opaque_callback_data | String              | 发送消息时携带的追踪参数                                     |
| pricing                  | Object              | 计费模式                                                     |
| template_id              | String              | 模板id，当使用Direct send特性，会返回实际使用的模板id                                           |
| is_bid_spec              | String              | 如果该回执属于竞价消息的状态回执(delivered/read)，则会包含该字段is_bid_spec=1              |
| recipient_participant_id             | String              | 群聊用户的电话号码【用户采用匿名化后，该字段可能没有值】         |
| recipient_participant_user_id        | String              | 如果您将消息发送给用户的 BSUID 或父级 BSUID，此属性会被设为该群聊用户的 BSUID 或父级 BSUID。否则，这会被省略。 |
| recipient_type             | String              | recipient_type=group表示是群聊消息的状态回执         |


- conversation Object参数：

| 参数名               | 类型       | 说明           |
| -------------------- | ---------- | -------------- |
| id                   | String     | 会话ID         |
| expiration_timestamp | String     | 会话过期时间戳 |
| origin               | JsonObject | 会话类型信息   |

- origin Object参数：

| 参数名 | 类型   | 说明                                                         |
| ------ | ------ | ------------------------------------------------------------ |
| type   | String | 会话类型，marketing（营销会话），utility（通知会话），authentication（验证会话），service（服务会话），referral_conversion（免费会话），marketing_lite（MM Lite API会话)  ● group_marketing — 表示群组营销对话。● group_utility — 表示群组实用型对话。● group_service — 表示群组服务对话 |

- pricing Object参数:

| 参数名        | 类型    | 说明                                                         |
| ------------- | ------- | ------------------------------------------------------------ |
| billable      | boolean | 指示给定消息或对话是否计费。值因定价模型而异。1. 如果对话是从自由入口点false发起的，则此标志设置为。从免费入口点发起的对话不计费2. 对于所有其他对话，它设置为true |
| category      | String  | authentication — 表示身份验证模板消息 authentication_international — 表示向具有身份验证国际价格的国家或地区境内的 WhatsApp 用户发送的身份验证模板消息。marketing — 表示营销模板消息utility — 表示交易相关模板消息service — 表示非模板消息 referral_conversion — 表示该消息是免费接入点对话的一部分 ● group_marketing — 表示群组营销对话。● group_utility — 表示群组实用型对话。● group_service — 表示群组服务对话|
| pricing_model | String  | CBP — 表示对话导向型定价适用 PMP — 表示单条消息定价适用      |
| type          | String  | regular — 表示消息需要付费 free_customer_service — 表示消息免费，因为该消息是在客户服务时间窗内发送的交易相关模板消息或非模板消 free_entry_point — 表示消息免费，因为该消息是免费接入点对话的一部分 |

- error Object参数：

| 参数名    | 类型    | 说明                                    |
| --------- | ------- | --------------------------------------- |
| code      | Integer | 平台错误码（[错误码说明](#错误码说明)） |
| meta_code | Integer | meta错误码                              |
| title     | String  | 错误信息                                |

- cost Object参数:

| 参数名        | 类型    | 说明                                                         |
| ------------- | ------- | ------------------------------------------------------------ |
| currency      | String  | 币种                                                         |
| foreign_price | number  | 客户售价                                                     |
| cdr_type      | Integer | cdr类型， 1（消息），4（营销会话），5（通知会话），6（验证会话），7（服务会话），8（免费会话），9（国际验证），10（MM Lite） |
| message_id    | String  | wa消息id                                                     |
| direction     | Integer | 方向，1（下行），2（上行）                                   |

- contact Object参数:

  | 参数名         | 类型   | 说明                                                         |
  | -------------- | ------ | ------------------------------------------------------------ |
  | profile        | Object |                                                              |
  | wa_id          | String | 用户的电话号码【用户采用匿名化后，该字段可能没有值】         |
  | user_id        | String | 将设置为 WhatsApp 用户的 BSUID。                             |
  | parent_user_id | String | 如果您已启用父级 BSUID，此属性会被设为用户的父级BSUID。否则，该属性会被完全省略。 |

- profile Object参数：

  | 参数名   | 类型   | 说明                                                         |
  | -------- | ------ | ------------------------------------------------------------ |
  | name     | String | 值将设为 WhatsApp 用户的显示名。                             |
  | username | String | 如果用户已启用匿名化功能，将设置为 WhatsApp 用户的匿名账户。对于 `sent` 状态消息 Webhook 或用户未启用匿名化功能的情况，此属性将被完全省略。 |

### 匿名化相关字段补充说明
<img width="875" height="332" alt="image" src="https://github.com/user-attachments/assets/c73ac662-5893-420d-a998-5b26f02e238e" />

### 响应示例


#### 消息已发送 sent
```json
{
    "app_id": "48",
    "business_phone": "xxx",
    "channel": 2,
    "merchant_phone": "xxx",
    "messaging_product": "whatsapp",
    "metadata": {
        "display_phone_number": "xxx",
        "phone_number_id": "xxx"
    },
    "contacts": [
        {
            "profile": {
                "name": "test user name"
            },
            "wa_id": "16315551111",
            "user_id": "US.13491208655302741918",
            "parent_user_id": "US.ENT.506847293015824"
        }
    ],
    "statuses": [
        {
            "conversation": {
                "expiration_timestamp": "1750644366",
                "id": "f9df70c0f6ec5413e57ff99d51792e41",
                "origin": {
                    "type": "marketing"
                }
            },
            "costs": [
                {
                    "cdr_type": 4,
                    "currency": "CNY",
                    "direction": 1,
                    "foreign_price": 11,
                    "message_id": "wamid.HBgNODYxMzMyMDIzNzQ0NhUCABEYEjA2RDk1OThCMkJGQ0FFRDJERQA="
                }
            ],
            "id": "wamid.b6caa84cad3c401090640edf0eff7fa3",
            "meta_message_id": "wamid.HBgNODYxMzMyMDIzNzQ0NhUCABEYEjA2RDk1OThCMkJGQ0FFRDJERQA=",
            "pricing": {
                "billable": true,
                "category": "marketing",
                "pricing_model": "PMP",
                "type": "regular"
            },
            "recipient_id": "16315551111",
            "recipient_user_id": "US.13491208655302741918",
            "parent_recipient_user_id": "US.ENT.506847293015824",
            "status": "sent",
            "timestamp": "1750644366"
        }
    ],
    "wabaId": "xxx"
}
```

#### 消息已送达  delivered

```json
{
    "app_id": "48",
    "business_phone": "xxx",
    "channel": 2,
    "merchant_phone": "xxx",
    "messaging_product": "whatsapp",
    "metadata": {
        "display_phone_number": "xxx",
        "phone_number_id": "xxx"
    },
    "contacts": [
        {
            "profile": {
                "name": "test user name"
            },
            "wa_id": "xxx",
            "user_id": "US.13491208655302741918",
            "parent_user_id": "US.ENT.506847293015824"
        }
    ],
    "statuses": [
        {
            "conversation": {
                "id": "e0eea618562a40f99211ea617241b784",
                "origin": {
                    "type": "marketing"
                }
            },
            "id": "wamid.b3316b3b6d7c4dfd8f1a077aa8787140",
            "meta_message_id": "wamid.HBgNODYxMzMyMDIzNzQ0NhUCABEYEjgwQ0Q4NTk1Q0I4RkZDMjlEMAA=",
            "pricing": {
                "billable": true,
                "category": "marketing",
                "pricing_model": "PMP",
                "type": "regular"
            },
            "recipient_id": "xxx",
            "recipient_user_id": "US.13491208655302741918",
            "parent_recipient_user_id": "US.ENT.506847293015824",
            "status": "delivered",
            "timestamp": "1750644491"
        }
    ],
    "wabaId": "xxx"
}
```


#### 消息已读  read

```json
{
    "app_id": "725",
    "business_phone": "xxx",
    "channel": 2,
    "merchant_phone": "xxx",
    "messaging_product": "whatsapp",
    "metadata": {
        "display_phone_number": "xxx",
        "phone_number_id": "xxx"
    },
    "contacts": [
        {
            "profile": {
                "name": "test user name"
            },
            "wa_id": "xxx",
            "user_id": "US.13491208655302741918",
            "parent_user_id": "US.ENT.506847293015824"
        }
    ],
    "statuses": [
        {
            "id": "wamid.HBgMOTIzMzEwMTU3ODg0FQIAERgSMDhCOEYzRjA5MUYyRDBGQTY0AA==",
            "meta_message_id": "wamid.HBgMOTIzMzEwMTU3ODg0FQIAERgSMDhCOEYzRjA5MUYyRDBGQTY0AA==",
            "recipient_id": "xxx",
            "recipient_user_id": "US.13491208655302741918",
            "parent_recipient_user_id": "US.ENT.506847293015824",
            "status": "read",
            "timestamp": "1773993327"
        }
    ],
    "wabaId": "xxx"
}
```

#### 群聊sent回执
```json
{
    "app_id": "6825",
    "business_phone": "xxx",
    "channel": 2,
    "merchant_phone": "xxx",
    "messaging_product": "whatsapp",
    "metadata": {
        "display_phone_number": "xxx",
        "phone_number_id": "xxx"
    },
    "statuses": [
        {
            "id": "wamid.4df8bb1a98f4447b8b122310e4122148",
            "meta_message_id": "wamid.HBgSMTIwMzYzNDI4NzgzMDg1MjgzFQgAERgSQURDQTdENjlDOUIyMDg2ODJDAA==",
            "pricing": {
                "billable": true,
                "category": "group_marketing",
                "pricing_model": "PMP",
                "type": "regular"
            },
            "recipient_id": "Y2FwaV9ncm91cDxxxMjAzNjM0Mjg3ODMwODUyODMZD",
            "recipient_type": "group",
            "status": "sent",
            "timestamp": "1787042170"
        }
    ],
    "wabaId": "xxx"
}
```

#### 群聊delivered回执
```json
{
    "app_id": "6825",
    "business_phone": "xxx",
    "channel": 2,
    "contacts": [
        {
            "user_id": "CN.xxx",
            "wa_id": "xxx"
        }
    ],
    "merchant_phone": "xxx",
    "messaging_product": "whatsapp",
    "metadata": {
        "display_phone_number": "xxx",
        "phone_number_id": "xxx"
    },
    "statuses": [
        {
            "conversation": {
                "id": "7f61ad1b07b84a99deec36b69e28b61b",
                "origin": {
                    "type": "group_marketing"
                }
            },
            "costs": [
                {
                    "cdr_type": 4,
                    "currency": "CNY",
                    "direction": 1,
                    "foreign_price": 11,
                    "message_id": "wamid.HBgSMTIwMzYzNDI4NzgzMDg1MjgzFQgAERgSQURDQTdENjlDOUIyMDg2ODJDAA==",
                    "price": 1.5444
                }
            ],
            "id": "wamid.4df8bb1a98f4447b8b122310e4122148",
            "meta_message_id": "wamid.HBgSMTIwMzYzNDI4NzgzMDg1MjgzFQgAERgSQURDQTdENjlDOUIyMDg2ODJDAA==",
            "pricing": {
                "billable": true,
                "category": "group_marketing",
                "pricing_model": "PMP",
                "type": "regular"
            },
            "recipient_id": "Y2FwaV9ncm91xxxjAzNjM0Mjg3ODMwODUyODMZD",
            "recipient_participant_id": "xxx",
            "recipient_participant_user_id": "CN.xxx",
            "recipient_type": "group",
            "status": "delivered",
            "timestamp": "1787042171"
        }
    ],
    "wabaId": "xxx"
}
```

#### 群聊read回执
```json
{
    "app_id": "6825",
    "business_phone": "xxx",
    "channel": 2,
    "contacts": [
        {
            "user_id": "CN.xxx",
            "wa_id": "xxx"
        }
    ],
    "merchant_phone": "xxx",
    "messaging_product": "whatsapp",
    "metadata": {
        "display_phone_number": "xxx",
        "phone_number_id": "xxx"
    },
    "statuses": [
        {
            "conversation": {
                "id": "7f61ad1b07b84a99deec36b69e28b61b",
                "origin": {
                    "type": "group_marketing"
                }
            },
            "id": "wamid.4df8bb1a98f4447b8b122310e4122148",
            "meta_message_id": "wamid.HBgSMTIwMzYzNDI4NzgzMDg1MjgzFQgAERgSQURDQTdENjlDOUIyMDg2ODJDAA==",
            "pricing": {
                "billable": true,
                "category": "group_marketing",
                "pricing_model": "PMP",
                "type": "regular"
            },
            "recipient_id": "Y2FwaV9ncm91xxxAzNjM0Mjg3ODMwODUyODMZD",
            "recipient_participant_id": "xxx",
            "recipient_participant_user_id": "CN.xxx",
            "recipient_type": "group",
            "status": "read",
            "timestamp": "1787042321"
        }
    ],
    "wabaId": "xxx"
}
```

如何处理 read 和 delivered 消息状态 Webhook
消息状态若要成为 read，其必须至少为 delivered。
在某些情况下，例如消息到达时用户正处于该聊天对话界面，消息会近乎同时被标记为 delivered 和 read。在此类和其他类似情况下，系统不会返回 delivered Webhook。这是因为，消息既然已被阅读，即暗示其已送达。
如果某条消息产生计费，那么应该有至少一个 Webhook（sent 或 delivered 或 read）包含定价信息cost。

#### 消息发送失败

##### 错误码说明

| code  | message                        | 解决办法                                       |
| ----- | ------------------------------ | ---------------------------------------------- |
| 9001  | System business error          | 平台错误，请联系相关人员排查                   |
| 10000 | Meta Error                     | WhatsApp官方发送错误，详情参见meta_code、title |
| 10001 | Wa Engine Error                | WhatsApp-Engine上游错误，请联系相关人员排查    |
| 10002 | Wa Engine Send Message Timeout | WhatsApp-Engine发送超时，请联系相关人员排查    |

##### 消息发送失败[提交给meta同步返回的异常]

```json
{
    "business_phone": "xxx",
    "messaging_product": "whatsapp",
    "statuses": [
        {
            "errors": [
                {
                    "code": 10000,
                    "meta_code": 132001,
                    "title": "Meta Error((#132001) Template name does not exist in the translation)"
                }
            ],
            "id": "wamid.e5d9f560d762417093b20632f959edaf",
            "recipient_id": "xxx",
            "recipient_user_id": "US.13491208655302741918",
            "parent_recipient_user_id": "US.ENT.506847293015824",
            "status": "failed",
            "timestamp": "1754379719"
        }
    ],
    "wabaId": "xxx"
}
```

```json
{
    "business_phone": "xxx",
    "messaging_product": "whatsapp",
    "statuses": [
        {
            "errors": [
                {
                    "code": 10000,
                    "meta_code": 132005,
                    "title": "Meta Error((#132005) Translated text too long)"
                }
            ],
            "id": "wamid.20250805065001002957",
            "recipient_id": "xxx",
            "recipient_user_id": "US.13491208655302741918",
            "parent_recipient_user_id": "US.ENT.506847293015824",
            "status": "failed",
            "timestamp": "1754347801"
        }
    ],
    "wabaId": "xxx"
}
```

```json
{
    "business_phone": "xxx",
    "messaging_product": "whatsapp",
    "statuses": [
        {
            "errors": [
                {
                    "code": 10000,
                    "meta_code": 131009,
                    "title": "Meta Error((#131009) Parameter value is not valid)"
                }
            ],
            "id": "wamid.aee91da808384646801081988e407f26",
            "recipient_id": "xxx",
            "recipient_user_id": "US.13491208655302741918",
            "parent_recipient_user_id": "US.ENT.506847293015824",
            "status": "failed",
            "timestamp": "1754373435"
        }
    ],
    "wabaId": "xxx"
}
```

```json
{
    "business_phone": "xxx",
    "messaging_product": "whatsapp",
    "statuses": [
        {
            "errors": [
                {
                    "code": 10000,
                    "meta_code": 100,
                    "title": "Meta Error((#100) Invalid parameter)"
                }
            ],
            "id": "wamid.519617086f75439885db384697910fb9",
            "recipient_id": "xxx",
            "recipient_user_id": "US.13491208655302741918",
            "parent_recipient_user_id": "US.ENT.506847293015824",
            "status": "failed",
            "timestamp": "1754379958"
        }
    ],
    "wabaId": "xxx"
}
```

```json
{
    "business_phone": "xxx",
    "messaging_product": "whatsapp",
    "statuses": [
        {
            "errors": [
                {
                    "code": 10000,
                    "meta_code": 131056,
                    "title": "Meta Error((#131056) (Business Account, Consumer Account) pair rate limit hit)"
                }
            ],
            "id": "wamid.6d848cd539254caf94feeae5baf186c0",
            "recipient_id": "xxx",
            "recipient_user_id": "US.13491208655302741918",
            "parent_recipient_user_id": "US.ENT.506847293015824",
            "status": "failed",
            "timestamp": "1754379592"
        }
    ],
    "wabaId": "xxx"
}
```


##### Meta回调失败[提交给meta成功后异步返回的异常信息]

```json
{
    "app_id": "1109",
    "business_phone": "xxx",
    "channel": 2,
    "merchant_phone": "xxx",
    "messaging_product": "whatsapp",
    "metadata": {
        "display_phone_number": "xxx",
        "phone_number_id": "xxx"
    },
    "statuses": [
        {
            "errors": [
                {
                    "code": 131026,
                    "title": "Message undeliverable"
                }
            ],
            "id": "wamid.9fd734dfdde54a14bcef35a907d36da5",
            "meta_message_id": "wamid.HBgNNjI4NTI1MDE2NTI1MxUCABEYEjFCNjQzNDc1NTA1NzY2QjVDMQA=",
            "recipient_id": "xxx",
            "recipient_user_id": "US.13491208655302741918",
            "parent_recipient_user_id": "US.ENT.506847293015824",
            "status": "failed",
            "timestamp": "1754380417"
        }
    ],
    "wabaId": "xxx"
}
```

```json
{
    "app_id": "547",
    "business_phone": "xxx",
    "channel": 2,
    "merchant_phone": "xxx",
    "messaging_product": "whatsapp",
    "metadata": {
        "display_phone_number": "xxx",
        "phone_number_id": "xxx"
    },
    "statuses": [
        {
            "errors": [
                {
                    "code": 131053,
                    "title": "Media upload error"
                }
            ],
            "id": "wamid.40ab29af312f4f8b8ba96c231d55a96e",
            "meta_message_id": "wamid.HBgLNDg2Njk5Njk4ODUVAgARGBJDQUNDQkQ2QTg4NjA1MEQxRUEA",
            "recipient_id": "xxx",
            "recipient_user_id": "US.13491208655302741918",
            "parent_recipient_user_id": "US.ENT.506847293015824",
            "status": "failed",
            "timestamp": "1754379976"
        }
    ],
    "wabaId": "xxx"
}
```

```json
{
    "app_id": "456",
    "business_phone": "xxx",
    "channel": 2,
    "merchant_phone": "xxx",
    "messaging_product": "whatsapp",
    "metadata": {
        "display_phone_number": "xxx",
        "phone_number_id": "xxx"
    },
    "statuses": [
        {
            "errors": [
                {
                    "code": 131047,
                    "href": "https://developers.facebook.com/docs/whatsapp/cloud-api/support/error-codes/",
                    "title": "Re-engagement message"
                }
            ],
            "id": "wamid.084034bfd79e42d1b97dc387c4abbcd0",
            "meta_message_id": "wamid.HBgLNjAxOTg1NTg5OTMVAgARGBI4RDFFMTM0MEE0MkUwNDdFM0QA",
            "recipient_id": "xxx",
            "recipient_user_id": "US.13491208655302741918",
            "parent_recipient_user_id": "US.ENT.506847293015824",
            "status": "failed",
            "timestamp": "1754380547"
        }
    ],
    "wabaId": "xxx"
}
```

#### 群聊消息 failed
```json
{
    "app_id": "6825",
    "business_phone": "xxx",
    "channel": 2,
    "merchant_phone": "xxx",
    "messaging_product": "whatsapp",
    "metadata": {
        "display_phone_number": "xxx",
        "phone_number_id": "xxx"
    },
    "statuses": [
        {
            "errors": [
                {
                    "code": 131047,
                    "href": "https://developers.facebook.com/docs/whatsapp/cloud-api/support/error-codes/",
                    "title": "Re-engagement message"
                }
            ],
            "id": "wamid.HBgSMTIwMzYzNDI2NzEyNzUyNDgyFQgAERgSQTUzNTAxNzk3NjYzRUU2ODU3AA==",
            "meta_message_id": "wamid.HBgSMTIwMzYzNDI2NzEyNzUyNDgyFQgAERgSQTUzNTAxNzk3NjYzRUU2ODU3AA==",
            "recipient_id": "Y2FwaV9ncxxxTI3NTI0ODIZD",
            "recipient_type": "group",
            "status": "failed",
            "timestamp": "1787223209"
        }
    ],
    "wabaId": "xxx"
}
```

## 消息回复 [上行消息 用户发送消息给商户]

对WhatsApp用户发送消息到商户号码的场景，提供入站消息的推送情况

### 响应参数

body参数：

| 参数名            | 类型                  | 说明                       |
| ----------------- | --------------------- | -------------------------- |
| contacts          | array[contact Object] | 提供联系人的信息           |
| messages          | array[message Object] | 入站消息                   |
| business_phone    | String                | 商户电话                   |
| messaging_product | String                | 消息类型，固定值”whatsapp“ |

- contact object参数：

| 参数名         | 类型   | 说明                                                         |
| -------------- | ------ | ------------------------------------------------------------ |
| profile        | Object | 配置文件对象                                                 |
| wa_id          | String | 用户的电话号码【用户采用匿名化后，该字段可能没有值】         |
| user_id        | String | 设置为用户的 BSUID。                                         |
| parent_user_id | String | 如果您已启用父级 BSUID，会被设为用户的父级 BSUID。否则，这会被省略。 |

- profile object参数：

| 参数名   | 类型   | 说明                                                         |
| -------- | ------ | ------------------------------------------------------------ |
| name     | String | 值将设为 WhatsApp 用户的显示名。                             |
| username | String | 如果用户已启用匿名化功能，将设置为 WhatsApp 用户的匿名账户。用户未启用匿名化功能的情况，此属性将被完全省略 |

- message object参数：

| 参数名              | 类型   | 说明                                                         |
| ------------------- | ------ | ------------------------------------------------------------ |
| from                | String | 用户的电话号码【用户采用匿名化后，该字段可能没有值】         |
| from_user_id        | String | 设置为用户的 BSUID                                           |
| from_parent_user_id | String | 如果您已启用父级 BSUID，则设为用户的父级 BSUID。否则，这会被省略。 |
| id                  | String | 消息标识，此 ID 可用于将消息标记为已读                       |
| timestamp           | String | 消息接收时间戳                                               |
| type                | String | 支持接收的消息类型<br>1. text 文本<br>2. image  图片<br>3. video  视频<br>4. voice  语音<br>5. audio  音频<br>6. document  文件<br>7. location 位置<br>8. sticker 贴图表情<br> 9. interactive 互动消息<br> 10. order 下单消息<br>11. referral 被广告引流来的客户消息<br>12. reaction 心情消息 <br>13. button 按钮 <br> 14. 引用context <br> 15. system 系统消息 <br> 16. edit 编辑消息 <br> 17. revoke 删除消息 <br> 18. contacts 联系人|
| context             | Object | 仅在用户回复或与您的消息之一互动时存在                       |
| cost                | Object | 费用信息                                                     |
| group_id                | String | 群组id                                                     |

- cost object参数:

| 参数名        | 类型    | 说明                                                 |
| ------------- | ------- | ---------------------------------------------------- |
| currency      | String  | 币种                                                 |
| foreign_price | number  | 客户售价                                             |
| cdr_type      | Integer | cdr类型，4营销 5通知 6验证 7服务 8广告推广这五个类型 |
| message_id    | String  | wa消息id                                             |
| direction     | Integer | 方向，1（下行），2（上行）                           |

- 消息类型

1. 文本消息参数：

| 参数名 | 类型   | 说明                                                         |
| ------ | ------ | ------------------------------------------------------------ |
| text   | Object | [参照响应示例](#文本消息响应示例) 文本消息内容，type=text时有值 |

- text object参数：

| 参数名 | 类型   | 说明     |
| ------ | ------ | -------- |
| body   | String | 消息文本 |

***

2. 图片消息参数：

| 参数名 | 类型       | 说明                                                         |
| ------ | ---------- | ------------------------------------------------------------ |
| image  | JsonObject | [参照响应示例](#图片消息响应示例) 图片消息内容，type=image时有值 |

- image object参数：

| 参数名    | 类型   | 说明                             |
| --------- | ------ | -------------------------------- |
| id        | String | 媒体存储的id，可用于获取媒体链接，Webhook 中的影音内容编号会在 7 天后过期。 |
| caption   | String | 图片的描述                       |
| mime_type | String | 媒体文件的MiME类型               |
| sha256    | String | 媒体文件的校验签名               |
| link      | String | 媒体文件的url,有效期48小时       |

***

3. 视频消息参数：

| 参数名 | 类型       | 说明                                                         |
| ------ | ---------- | ------------------------------------------------------------ |
| video  | JsonObject | [参照响应示例](#视频消息响应示例) 视频消息内容，type=video时有值 |

- video object参数：

| 参数名    | 类型   | 说明                             |
| --------- | ------ | -------------------------------- |
| id        | String | 媒体存储的id，可用于获取媒体链接，Webhook 中的影音内容编号会在 7 天后过期。 |
| caption   | String | 视频的描述                       |
| mime_type | String | 媒体文件的MiME类型               |
| sha256    | String | 媒体文件的校验签名               |
| link      | String | 媒体文件的url,有效期48小时       |

***

4. 语音消息参数：

| 参数名 | 类型       | 说明                                                         |
| ------ | ---------- | ------------------------------------------------------------ |
| voice  | JsonObject | [参照响应示例](#语音消息响应示例) 语音消息内容，type=voice时有值 |

- voice object参数：

| 参数名    | 类型   | 说明                             |
| --------- | ------ | -------------------------------- |
| id        | String | 媒体存储的id，可用于获取媒体链接，Webhook 中的影音内容编号会在 7 天后过期。 |
| mime_type | String | 媒体文件的MiME类型               |
| sha256    | String | 媒体文件的校验签名               |
| link      | String | 媒体文件的url,有效期48小时       |

***

5. 音频消息参数：

| 参数名 | 类型       | 说明                                                         |
| ------ | ---------- | ------------------------------------------------------------ |
| audio  | JsonObject | [参照响应示例](#音频消息响应示例) 音频消息内容，type=audio时有值 |

- audio object参数：

| 参数名    | 类型   | 说明                             |
| --------- | ------ | -------------------------------- |
| id        | String | 媒体存储的id，可用于获取媒体链接，Webhook 中的影音内容编号会在 7 天后过期。 |
| mime_type | String | 媒体文件的MiME类型               |
| sha256    | String | 媒体文件的校验签名               |
| link      | String | 媒体文件的url,有效期48小时       |

***

6. 文档消息参数：

| 参数名   | 类型       | 说明                                                         |
| -------- | ---------- | ------------------------------------------------------------ |
| document | JsonObject | [参照响应示例](#文档消息响应示例) 文档消息内容，type=document时有值 |

- document object参数：

| 参数名    | 类型   | 说明                             |
| --------- | ------ | -------------------------------- |
| id        | String | 媒体存储的id，可用于获取媒体链接，Webhook 中的影音内容编号会在 7 天后过期。 |
| mime_type | String | 媒体文件的MiME类型               |
| sha256    | String | 媒体文件的校验签名               |
| filename  | String | 文档文件名称                     |

***

7. 位置消息参数：

| 参数名   | 类型       | 说明                                                         |
| -------- | ---------- | ------------------------------------------------------------ |
| location | JsonObject | [参照响应示例](#位置消息响应示例) 位置消息内容，type=location时有值 |

- location object参数：

| 参数名    | 类型   | 说明               |
| --------- | ------ | ------------------ |
| longitude | String | 位置的经度信息     |
| latitude  | String | 位置的维度信息     |
| name      | String | 位置的名称         |
| address   | String | 位置的详细地址信息 |

***

8. 贴图表情消息参数：

| 参数名  | 类型       | 说明                                                         |
| ------- | ---------- | ------------------------------------------------------------ |
| sticker | JsonObject | [参照响应示例](#贴图表情消息响应示例) 贴图表情消息内容，type=sticker时有值 |

- sticker object参数：

| 参数名 | 类型   | 说明                             |
| ------ | ------ | -------------------------------- |
| id     | String | 媒体存储的id，可用于获取媒体链接 |
| link   | String | 媒体文件的url,有效期48小时       |

***


9. 互动消息参数：

| 参数名      | 类型   | 说明                                                         |
| ----------- | ------ | ------------------------------------------------------------ |
| interactive | Object | [参照响应示例1](#互动消息快速回复响应示例) <br>[参照响应示例2](#互动消息列表响应示例)<br>type=interactive时有值 |

- interactive object参数：

| 参数名                | 类型   | 说明                                                         |
| --------------------- | ------ | ------------------------------------------------------------ |
| type                  | String | button_reply (按钮回复)<br> list_reply（列表回复）<br> nfm_reply（表单提交） |
| button_reply          | Object | 当用户点击按钮时发送，具有该属性的对象。                     |
| list_reply            | Object | 当用户从列表中选择一个项目时发送，具有该属性的对象。         |
| nfm_reply             | Object | 当用户表单提交，具有该属性的对象。                           |
| call_permission_reply | Object | 当用户点击通话权限申请反馈，具有该属性的对象。               |

- button_reply 或者 list_reply object参数：

| 参数名      | 类型   | 说明                     |
| ----------- | ------ | ------------------------ |
| id          | String | 按钮id                   |
| title       | String | 标题                     |
| description | String | 选项描述，list_reply才有 |


- nfm_reply object参数：

| 参数名        | 类型   | 说明                                                         |
| ------------- | ------ | ------------------------------------------------------------ |
| name          | String | 固定为 flow                                                  |
| body          | String | 消息提交后的文案                                             |
| response_json | String | flow的json数据. The structure is either defined in flow JSON ([see Complete action]|


- call_permission_reply object参数：

| 参数名               | 类型   | 说明                                     |
| -------------------- | ------ | ---------------------------------------- |
| expiration_timestamp | Long   | 通话权限过期时间戳                       |
| response             | String | accept/reject   接受/拒绝                |
| response_source      | String | user_action/automatic  用户反馈/系统反馈 |


***


10. 下单消息参数：

| 参数名 | 类型   | 说明                                                   |
| ------ | ------ | ------------------------------------------------------ |
| order  | Object | [参照响应示例](#下单消息响应示例) <br>type=order时有值 |

- order object参数：

| 参数名        | 类型          | 说明                                                 |
| ------------- | ------------- | ---------------------------------------------------- |
| catalog_id    | String        | 目录id                                               |
| text          | String        | 当客户点击按钮时发送，具有该属性的对象。             |
| product_items | Array[Object] | 当客户从列表中选择一个项目时发送，具有该属性的对象。 |

- product_items object参数：

| 参数名              | 类型   | 说明                   |
| ------------------- | ------ | ---------------------- |
| product_retailer_id | String | 目录中产品的唯一标识符 |
| quantity            | Number | 物品数量               |
| item_price          | Number | 每个物品的价格         |
| currency            | String | 货币类型               |

***



11. 广告引入客户的消息参数：

| 参数名   | 类型   | 说明                                                         |
| -------- | ------ | ------------------------------------------------------------ |
| referral | Object | [消息响应示例](#广告引入客户的消息响应示例) <br> 当客户点击一个广告且该广告将他们重定向到WhatsApp时，<br> 此对象会包含在消息对象中 |

- referral object参数：

| 参数名        | 类型   | 说明                                                         |
| ------------- | ------ | ------------------------------------------------------------ |
| source_url    | String | 指向客户点击的广告或帖子的Meta URL。<br> 打开这个URL将会看到客户视角的广告 |
| source_type   | String | 广告或帖子的Meta ID                                          |
| headline      | String | 广告或帖子中使用的标题                                       |
| body          | String | 广告或帖子的正文                                             |
| media_type    | String | 广告或帖子中存在的媒体类型；图片或视频                       |
| image_url     | String | 当媒体类型为图片时的图片URL                                  |
| video_url     | String | 当媒体类型为视频时的视频URL                                  |
| thumbnail_url | String | 当媒体类型为视频时的缩略图URL                                |
| ctwa_clid     | String | 由Meta为点击至WhatsApp的广告生成的点击ID                     |


12. reaction消息参数：

| 参数名   | 类型   | 必选 | 示例值                        | 说明                            |
| -------- | ------ | ---- | ----------------------------- | ------------------------------- |
| reaction | Object | 否   | [参照请求示例](#心情消息示例) | 心情消息内容，type=reaction必填 |

- reaction object参数：

| 参数名          | 类型   | 必选 | 示例值 | 说明                                                         |
| --------------- | ------ | ---- | ------ | ------------------------------------------------------------ |
| meta_message_id | String | 是   | -      | meta消息id                                                   |
| message_id      | String | 是   | -      | 消息回复id,例如:wamid.HBgNODYxMzE2MzczMTQ2NxUCABIYEkVCQkE4NjdGRUE5RDgyQzg0RAA= |
| emoji           | String | 是   | -      | 表情 例如:"❤️"                                                |

13. button object 参数:

| 参数名        | 类型   | 说明                                                         |
| ------------- | ------ | ------------------------------------------------------------ |
| text    | String | 按钮预设文本 |
| payload   | String | 不可见特殊字符串                                          |

***

14. context 引用消息参数：

| 参数名  | 类型   | 说明                                                         |
| ------- | ------ | ------------------------------------------------------------ |
| context | Object | [商品消息响应示例](#商品消息响应示例) <br> [引用消息响应示例](#引用消息响应示例) <br>仅在用户回复或与您的消息之一互动时存在 |

- context object参数：

| 参数名               | 类型    | 说明                                                |
| -------------------- | ------- | --------------------------------------------------- |
| from                 | String  | 被引用消息来源号码                                  |
| id                   | String  | 消息id                                              |
| meta_message_id      | String  | meta消息id(不一定存在)                              |
| forwarded            | Boolean | 如果商家收到的该消息已被转发，则设置为true          |
| frequently_forwarded | Boolean | 如果商家收到的该消息已被转发超过5次，则设置为true。 |
| referred_product     | Object  | 引用回复商品消息时含有该对象                        |

- referred_product object参数：

| 参数名              | 类型   | 说明                   |
| ------------------- | ------ | ---------------------- |
| catalog_id          | String | 目录id                 |
| product_retailer_id | String | 目录中产品的唯一标识符 |

***

15. system object参数：

| 参数名        | 类型   | 说明                                                         |
| ------------- | ------ | ------------------------------------------------------------ |
| body    | String | 如果用户更改了其业务电话号码，将设置为 User <WHATSAPP_USER_PROFILE_NAME> changed from <OLD_BSUID> to <NEW_BSUID> |
| wa_id   | String | 用户的电话号码【用户采用匿名化后，该字段可能没有值】                                          |
| user_id      | String | 将设置为用户的新 BSUID。                                      |
| parent_user_id   | String | 如果您已启用父级 BSUID，此属性会被设为用户的父级BSUID。否则，该属性会被完全省略  |
| previous_user_id      | String | 将设置为用户更改之前拥有的 BSUID。更改电话号码还会重新生成 BSUID，因此您可通过此方式将新身份与您已有的身份进行关联。当之前的 BSUID 不可用时省略。                                      |
| previous_parent_user_id   | String | 如果您启用了父BSUID,则将设置为用户在更改之前拥有的父BSUID。否则，系统会省略此属性。 |
| type    | String | 如果 WhatsApp 用户更改了其电话号码，此属性将设为 user_changed_number  。同时也将更改其bsuid. 属性值为user_changed_user_id      |

18. contacts Object参数:

| 参数名        | 类型   | 说明                                                         |
| ------------- | ------ | ------------------------------------------------------------ |
| name    | Object | 联系人名称信息 |
| origin   | String | 来源 contact_request — 用户通过轻触 REQUEST_CONTACT_INFO 按钮分享了联系方式。
other — 用户直接在聊天中（而非通过 REQUEST_CONTACT_INFO 按钮）分享联系方式。                                          |
| phones      | Array[Object] | 联系人号码信息                                      |

name Object

| 参数名        | 类型   | 说明                                                         |
| ------------- | ------ | ------------------------------------------------------------ |
| first_name    | String | 联系人首部名称 |
| formatted_name   | String | 联系人完整名称                                         |
| last_name   | String | 联系人尾部名称                                         |
| middle_name   | String | 联系人中部名称                                         |

phones Arrary[Object] 参数:

| 参数名        | 类型   | 说明                                                         |
| ------------- | ------ | ------------------------------------------------------------ |
| phone    | String | 格式化号码 |
| type   | String | 号码类型  cell, mobile, main, iPhone, home, work等                                       |
| wa_id   | String | 号码                                         |

***

### 匿名化相关字段补充说明
<img width="882" height="344" alt="image" src="https://github.com/user-attachments/assets/535df896-f61f-4fdb-ae31-8f9571393c6a" />

### 响应示例

#### 文本消息响应示例 【可获得用户手机号】

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "from": "852xxxx705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "ABGHhhdgYFCBnwIQNkLO2ipL1_ZpZ41mwgMHEg",
      "text": {
        "body": "你好"
      },
      "timestamp": "1663053831",
      "type": "text",
      "cost": {
                "currency": "USD",
                "foreign_price": 0,
                "cdr_type": 4,
                "message_id": "ABGHhhdgYFCBnwIQNkLO2ipL1_ZpZ41mwgMHEg",
                "direction": 1
            }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```

#### 文本消息响应示例 【不可获得用户手机号】

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "ABGHhhdgYFCBnwIQNkLO2ipL1_ZpZ41mwgMHEg",
      "text": {
        "body": "你好"
      },
      "timestamp": "1663053831",
      "type": "text",
      "cost": {
                "currency": "USD",
                "foreign_price": 0,
                "cdr_type": 4,
                "message_id": "ABGHhhdgYFCBnwIQNkLO2ipL1_ZpZ41mwgMHEg",
                "direction": 1
            }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```

#### 图片消息响应示例

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "from": "852xxxx705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "ABGHhhdgYFCBnwIQk5kC-xMSoi3XpEwoF2ZkIg",
      "image": {
        "id": "2bc7102f-5491-40b1-a92f-338303eab9d3",
        "mime_type": "image/jpeg",
        "sha256": "0ed3d9d4db83ed7751314af5f2e9bf008edc49a101bebb9054a97f824cf2136b",
        "link": "https://dd.xx"
      },
      "timestamp": "1663053029",
      "type": "image",
      "cost": {
                "currency": "USD",
                "foreign_price": 0,
                "cdr_type": 4,
                "message_id": "ABGHhhdgYFCBnwIQk5kC-xMSoi3XpEwoF2ZkIg",
                "direction": 1
            }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```

#### 视频消息响应示例

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "from": "852xxxx705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "ABGHhhdgYFCBnwIQysyxXFholwoQ-lCwUTTWfw",
      "timestamp": "1663054466",
      "type": "video",
      "video": {
        "id": "bfc0619d-995e-49da-9869-e911a34c43b9",
        "mime_type": "video/mp4",
        "sha256": "e0ceec95f44fec6282ab02f947ee92dbe481dacf0478618a997580a822acc88b",
        "link": "https://dd.xx"
      },
      "cost": {
        "currency": "USD",
        "foreign_price": 0,
        "cdr_type": 4,
        "message_id": "ABGHhhdgYFCBnwIQysyxXFholwoQ-lCwUTTWfw",
        "direction": 1
      }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```

#### 语音消息响应示例

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "from": "852xxxx705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "ABGHhhdgYFCBnwIQyrJn0a5IBKlmHZqf_uAuFw",
      "timestamp": "1663055136",
      "type": "voice",
      "voice": {
        "id": "25fdf335-d846-4e6c-9aa8-35f25abc564c",
        "mime_type": "audio/ogg; codecs=opus",
        "sha256": "f321ac774459c50e376048d6f2c02fc2c14f13be85c5e52a67ec16a358b34de7",
        "link": "https://dd.xx"
      },
      "cost": {
        "currency": "USD",
        "foreign_price": 0,
        "cdr_type": 4,
        "message_id": "ABGHhhdgYFCBnwIQyrJn0a5IBKlmHZqf_uAuFw",
        "direction": 1
      }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```

#### 音频消息响应示例

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "audio": {
        "id": "aab95384-fc19-4136-a330-97e1f8a4cb02",
        "mime_type": "audio/mpeg",
        "sha256": "9a73ab6362694fba48a5027c8443ceb34838009601ce480d85f08c600cf520f1",
        "link": "https://dd.xx"
      },
      "from": "852xxxx705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "ABGHhhdgYFCBnwIQdSLi6R7UCDSsCqNkjrtczg",
      "timestamp": "1663053098",
      "type": "audio",
      "cost": {
        "currency": "USD",
        "foreign_price": 0,
        "cdr_type": 4,
        "message_id": "ABGHhhdgYFCBnwIQdSLi6R7UCDSsCqNkjrtczg",
        "direction": 1
      }
    }
  ],
  "merchant_phone": "86176xxxx819",
  "messaging_product": "whatsapp"
}
```

#### 文档消息响应示例

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "document": {
        "caption": "null.txt",
        "filename": "null.txt",
        "id": "806bb2f3-d8cc-4477-8b4d-d89df862f6c0",
        "mime_type": "text/plain",
        "sha256": "90c7bd7c509aa1d68c09a67b9ba2d17022a6861681fbd75c8845ee48193e8646",
        "link": "https://dd.xx"
      },
      "from": "852xxxx705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "ABGHhhdgYFCBnwIQGvyQjDNptdnjvjN0dkD90Q",
      "timestamp": "1663052759",
      "type": "document",
      "cost": {
        "currency": "USD",
        "foreign_price": 0,
        "cdr_type": 4,
        "message_id": "ABGHhhdgYFCBnwIQGvyQjDNptdnjvjN0dkD90Q",
        "direction": 1
      }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```

#### 位置消息响应示例

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "from": "852xxxx705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "ABGHhhdgYFCBnwIQO8HTCPOtJUZLNLRo2dPufw",
      "location": {
        "address": "深圳市, 广东",
        "latitude": 22.550802897696343,
        "longitude": 113.93844723701477,
        "name": "KFC (肯德基)",
        "url": "http://www.kfc.com.cn"
      },
      "timestamp": "1663053163",
      "type": "location",
      "cost": {
        "currency": "USD",
        "foreign_price": 0,
        "cdr_type": 4,
        "message_id": "ABGHhhdgYFCBnwIQO8HTCPOtJUZLNLRo2dPufw",
        "direction": 1
      }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```

#### 贴图表情消息响应示例

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "from": "852xxxx705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "ABGHhhdgYFCBnwIQ1kuKFSU5LfuDxSUPOjKIwA",
      "sticker": {
        "id": "1b0a4c77-c5e7-44fa-b2a3-b69941ed3c64",
        "metadata": {
          "emojis": [
            "☕",
            "🙂"
          ],
          "is-first-party-sticker": 1,
          "sticker-pack-id": "whatsappcuppy"
        },
        "mime_type": "image/webp",
        "sha256": "98267fedaeac67a4cc6b5e18a2444249fba5b6363a690115139675d53a63b0ff",
        "link": "https://dd.xx"
      },
      "timestamp": "1663054803",
      "type": "sticker",
      "cost": {
        "currency": "USD",
        "foreign_price": 0,
        "cdr_type": 4,
        "message_id": "ABGHhhdgYFCBnwIQ1kuKFSU5LfuDxSUPOjKIwA",
        "direction": 1
      }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```

#### 互动消息快速回复响应示例

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "context": {
        "from": "86176xxxx0819",
        "id": "wamid.HBgLODUyNTUzMTE3MDUVAgARGBJDNDI1ODA3QzE0NkEwMUY1NjQA"
      },
      "from": "852xxxx705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "wamid.HBgLODUyNTUzMTE3MDUVAgASGBQzQTc1OEVGOEFBQ0U4QkIwNzFCOQA=",
      "timestamp": "1701849537",
      "type": "interactive",
      "interactive": {
        "type": "button_reply",
        "button_reply": {
          "id": "2",
          "title": "不愿意"
        }
      },
      "cost": {
        "currency": "CNY",
        "foreign_price": 0,
        "cdr_type": 1,
        "message_id": "wamid.HBgLODUyNTUzMTE3MDUVAgASGBQzQTc1OEVGOEFBQ0U4QkIwNzFCOQA=",
        "direction": 2
      }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```

#### 互动消息列表响应示例

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "context": {
        "from": "86176xxxx0819",
        "id": "wamid.HBgLODUyNTUzMTE3MDUVAgARGBI2NDFBRDA4NzcyOUU3NUJDODIA"
      },
      "from": "852xxxx705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "wamid.HBgLODUyNTUzMTE3MDUVAgASGBQzQUVGMzA0MDM0QUZGRUJGOTRCMgA=",
      "timestamp": "1701850329",
      "type": "interactive",
      "interactive": {
        "type": "list_reply",
        "list_reply": {
          "id": "2",
          "title": "牛肉面",
          "description": "红烧牛肉面"
        }
      },
      "cost": {
        "currency": "CNY",
        "foreign_price": 0,
        "cdr_type": 1,
        "message_id": "wamid.HBgLODUyNTUzMTE3MDUVAgASGBQzQUVGMzA0MDM0QUZGRUJGOTRCMgA=",
        "direction": 2
      }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```


#### 商品消息响应示例

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "context": {
        "from": "86176xxxx0819",
        "id": "wamid.HBgLODUyNTUzMTE3MDUVAgARGA9wcm9kdWN0X2lucXVpcnkA",
        "referred_product": {
          "catalog_id": "310639698193384",
          "product_retailer_id": "qnp7xflxk9"
        }
      },
      "from": "852xxxx705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "wamid.HBgLODUyNTUzMTE3MDUVAgASGBQzQTQ0MEI2Rjc4MURCM0VFOTQwMwA=",
      "timestamp": "1701846846",
      "type": "text",
      "text": {
        "body": "我想要"
      },
      "cost": {
        "currency": "CNY",
        "foreign_price": 0,
        "cdr_type": 1,
        "message_id": "wamid.HBgLODUyNTUzMTE3MDUVAgASGBQzQTQ0MEI2Rjc4MURCM0VFOTQwMwA=",
        "direction": 2
      }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```


#### 下单消息响应示例

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "from": "852xxxx705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "wamid.HBgLODUyNTUzMTE3MDUVAgASGBQzQTJEQ0M5MEM0OURFNjZDQjY0MQA=",
      "timestamp": "1701847162",
      "type": "order",
      "order": {
        "catalog_id": "310639698193384",
        "text": "",
        "product_items": [
          {
            "product_retailer_id": "h0v6snwgg6",
            "quantity": 1.0,
            "item_price": 124.0,
            "currency": "CNY"
          },
          {
            "product_retailer_id": "qnp7xflxk9",
            "quantity": 1.0,
            "item_price": 1000.0,
            "currency": "CNY"
          }
        ]
      },
      "cost": {
        "currency": "CNY",
        "foreign_price": 0,
        "cdr_type": 1,
        "message_id": "wamid.HBgLODUyNTUzMTE3MDUVAgASGBQzQTJEQ0M5MEM0OURFNjZDQjY0MQA=",
        "direction": 2
      }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```


#### flow表单提交消息响应示例

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "context": {
        "from": "86176xxxx0819",
        "id": "wamid.HBgLODUyNTUzMTE3MDUVAgARGBJFRjIzOTZGNDhBOTRCQTIzNjcA"
      },
      "from": "852xxxx705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "wamid.HBgLODUyNTUzMTE3MDUVAgASGBQzQTkxRUFCRTc2QjJBRTZBQ0ZEMwA=",
      "timestamp": "1701847428",
      "type": "interactive",
      "interactive": {
        "type": "nfm_reply",
        "nfm_reply": {
          "response_json": "{\"screen_0_RadioButtonsGroup_0\":\"0_10分\",\"flow_token\":\"AQAAAAACS5FpgQ_cAAAAAD0QI3s\",\"screen_0_TextInput_1\":\"好评，满意\"}",
          "body": "已发送",
          "name": "flow"
        }
      },
      "cost": {
        "currency": "CNY",
        "foreign_price": 0,
        "cdr_type": 1,
        "message_id": "wamid.HBgLODUyNTUzMTE3MDUVAgASGBQzQTkxRUFCRTc2QjJBRTZBQ0ZEMwA=",
        "direction": 2
      }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```

#### 广告引入客户的消息响应示例

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "from": "852xxxx705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "wamid.HBgNODYxMzE2MzczMTQ2NxUCABIYIDM3REYzQUZEMzQ5MDY1RkYxQjg4NEY0NURBMjg3QUIxAA==",
      "timestamp": "1700222189",
      "type": "text",
      "text": {
        "body": "您好，我想多了解一些信息。"
      },
      "referral": {
        "headline": "与我们聊天",
        "source_type": "ad",
        "source_id": "120200744305620497",
        "source_url": "https://fb.me/6cf1tN8rT"
      },
      "cost": {
        "currency": "USD",
        "foreign_price": 0,
        "cdr_type": 1,
        "message_id": "wamid.HBgNODYxMzE2MzczMTQ2NxUCABIYIDM3REYzQUZEMzQ5MDY1RkYxQjg4NEY0NURBMjg3QUIxAA==",
        "direction": 2
      }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```


#### 引用消息响应示例

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "context": {
        "from": "86176xxxx0819",
        "id": "wamid.d148508dce0149c9aca912ea6fb6035d",
        "meta_message_id": "wamid.HBgLODUyNTUzMTE3MDUVAgARGBI3NEZGOTg5NDc5RkExRjg2RjUA"
      },
      "from": "85255311705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "wamid.HBgLODUyNTUzMTE3MDUVAgASGBQzQTkwNDhEMDQ0MEY2QzA1NDE4OAA=",
      "timestamp": "1701856516",
      "type": "text",
      "text": {
        "body": "OK you"
      },
      "cost": {
        "currency": "CNY",
        "foreign_price": 0,
        "cdr_type": 1,
        "message_id": "wamid.HBgLODUyNTUzMTE3MDUVAgASGBQzQTkwNDhEMDQ0MEY2QzA1NDE4OAA=",
        "direction": 2
      }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```

#### WhatsAppBusinessAPI账号不支持的消息响应示例

```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "wa_id": "852xxxx705",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "from": "852xxxx705",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "wamid.HBgLODUyNTUzMTE3MDUVAgASGBQzQUY3OTA5Mzg5MDU2NDU5RDg4NgA=",
      "timestamp": "1701861490",
      "type": "unsupported",
      "errors": [
        {
          "code": 131051,
          "title": "Message type is currently not supported."
        }
      ],
      "cost": {
        "currency": "CNY",
        "foreign_price": 0,
        "cdr_type": 1,
        "message_id": "wamid.HBgLODUyNTUzMTE3MDUVAgASGBQzQUY3OTA5Mzg5MDU2NDU5RDg4NgA=",
        "direction": 2
      }
    }
  ],
  "merchant_phone": "86176xxxx0819",
  "messaging_product": "whatsapp"
}
```

#### 心情消息示例

```json
{
  "messaging_product": "whatsapp",
  "contacts": [
    {
      "wa_id": "8617xxxx50819",
      "profile": {
        "name": "Jay",
        "username": "@realsheenanelson"
      },
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "messages": [
    {
      "from": "8617xxxx50819",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "wamid.HBgNODYxNzYwNjA1MDgxORUCABISVASBMzBDMjVFNkIxRUFGMzAzNTREAA==",
      "timestamp": "1724118060",
      "type": "reaction",
      "reaction": {
        "message_id": "wamid.4092fc1a7877448f8ec8c8d2216dfdd4",
        "meta_message_id": "wamid.HBgNODYxNzYwNjA1MDgxORUCABISVASBMzBDMjVFNkIxRUFGMzAzNTREAA=",
        "emoji": "👍"
      },
      "cost": {
        "currency": "CNY",
        "foreign_price": 0,
        "cdr_type": 1,
        "message_id": "wamid.HBgNODYxNzYwNjA1MDgxORUCABISVASBMzBDMjVFNkIxRUFGMzAzNTREAA==",
        "direction": 2
      }
    }
  ],
  "metadata": {
    "display_phone_number": "8523xxxx859",
    "phone_number_id": "12487xxxxx14609"
  },
  "app_id": "48",
  "business_phone": "8523xxxx859",
  "merchant_phone": "8523xxxx859",
  "channel": 2
}
```

#### 互动消息-通话权限申请反馈示例

```json
{
  "app_id": "48",
  "business_phone": "xxx",
  "channel": 2,
  "contacts": [
    {
      "profile": {
        "name": "xxx",
        "username": "@realsheenanelson"
      },
      "wa_id": "xxx",
      "user_id": "uUS.13491208655302741918",
      "parent_user_id": "US.11815799212886844830"
    }
  ],
  "merchant_phone": "xxx",
  "messages": [
    {
      "context": {
        "from": "xxx",
        "id": "wamid.3a5d01a5b5ce49279f3dcb9c3bd6341a",
        "meta_message_id": "wamid.HBgNODYxMzMyMDIzNzQ0NhUCABEYEkM3NUFFOUY4MDQ4Q0NCQUIzNQA="
      },
      "cost": {
        "cdr_type": 1,
        "currency": "USD",
        "direction": 2,
        "foreign_price": 0,
        "message_id": "wamid.HBgNODYxMzMyMDIzNzQ0NhUCABIYFDNBNUNEQjFBQURBRTk4OTY3REE5AA=="
      },
      "from": "xxx",
      "from_user_id": "US.13491208655302741918",
      "from_parent_user_id": "US.ENT.506847293015824",
      "id": "wamid.HBgNODYxMzMyMDIzNzQ0NhUCABIYFDNBNUNEQjFBQURBRTk4OTY3REE5AA==",
      "interactive": {
        "call_permission_reply": {
          "expiration_timestamp": 1756452996,
          "response": "accept",
          "response_source": "user_action"
        },
        "type": "call_permission_reply"
      },
      "timestamp": "1755848199",
      "type": "interactive"
    }
  ],
  "messaging_product": "whatsapp",
  "metadata": {
    "display_phone_number": "xxx",
    "phone_number_id": "xxx"
  },
  "wabaId": "xxx"
}
```

#### ctwa_clid

```json
{
    "app_id": "1247",
    "business_phone": "xxx",
    "channel": 2,
    "contacts": [
        {
            "profile": {
                "name": "xx"
            },
            "wa_id": "xxx"
        }
    ],
    "merchant_phone": "xxx",
    "messages": [
        {
            "cost": {
                "cdr_type": 1,
                "currency": "CNY",
                "direction": 2,
                "foreign_price": 0,
                "message_id": "wamid.HBgLODUyOTA1NjE2NDcVAgASGCBBQ0JGMUI5NzVBQkE5MzY4NkVEMDM3Q0I2QTQ4NTU0OQA=",
                "price": 0
            },
            "from": "xxx",
            "id": "wamid.HBgLODUyOTA1NjE2NDcVAgASGCBBQ0JGMUI5NzVBQkE5MzY4NkVEMDM3Q0I2QTQ4NTU0OQA=",
            "referral": {
                "source_url": "https://fb.me/xxx",
                "source_id": "12023493xxx0049",
                "source_type": "ad",
                "body": "🔥",
                "headline": "名額",
                "media_type": "image",
                "image_url": "https://xxx/xxx",
                "ctwa_clid": "Afd-zemhsx0OacUuxxx",
                "welcome_message": {
                    "text": "您好"
                }
            },
            "text": {
                "body": "諮詢"
            },
            "timestamp": "1762334856",
            "type": "text"
        }
    ],
    "messaging_product": "whatsapp",
    "metadata": {
        "display_phone_number": "xxx",
        "phone_number_id": "xxx"
    },
    "wabaId": "xxx"
}
```

### 系统消息   如果用户更改了其业务电话号码，则将触发系统消息回执
电话号码更改还会重新生成 BSUID，因此现在两个系统消息类型都将报告之前的值。

type=user_changed_user_id
```json
{
    "app_id": "224",
    "business_phone": "xxx",
    "channel": 2,
    "merchant_phone": "xxx",
    "messages": [
        {
            "cost": {
                "cdr_type": 1,
                "currency": "USD",
                "direction": 2,
                "foreign_price": 0,
                "message_id": "wamid.HBgLMTY1MDM4Nzk0MzkVAgASGBQzQUFERjg0NDEzNDdFODU3MUMxMAA=",
                "price": 0
            },
            "from": "xxx",
            "id": "wamid.HBgLMTY1MDM4Nzk0MzkVAgASGBQzQUFERjg0NDEzNDdFODU3MUMxMAA=",
            "system": {
                "body": "User Ooops changed from US.34534546553065465 to  US.13491208655302741918",
                "parent_user_id": "US.ENT.13491208342343918",
                "previous_parent_user_id": "US.ENT.1349434432340018",
                "type": "user_changed_user_id",
                "user_id": "US.13491208655302741918",
                "previous_user_id": "US.13491208465402741918",
                "wa_id": "xxx"
            },
            "timestamp": "1750030073",
            "type": "system"
        }
    ],
    "messaging_product": "whatsapp",
    "metadata": {
        "display_phone_number": "xxx",
        "phone_number_id": "xxx"
    },
    "wabaId": "xxx"
}
```

type=user_changed_number
```json
{
    "app_id": "224",
    "business_phone": "xxx",
    "channel": 2,
    "merchant_phone": "xxx",
    "messages": [
        {
            "cost": {
                "cdr_type": 1,
                "currency": "USD",
                "direction": 2,
                "foreign_price": 0,
                "message_id": "wamid.HBgMOTIzMDU1NTAxNzg2FQIAEhgKMTM0NzEyNjM2MQA=",
                "price": 0
            },
            "from": "923055501786",
            "from_user_id": "PK.27773938492239215",
            "from_parent_user_id": "US.ENT.506847293015824",
            "id": "wamid.HBgMOTIzMDU1NTAxNzg2FQIAEhgKMTM0NzEyNjM2MQA=",
            "system": {
                "body": "User A changed from 96650xxx930 to 96650xxx930",
                "type": "user_changed_number",
                "user_id": "SA.2118xxx38445",
                "parent_user_id": "US.ENT.13491208342343918",
                "previous_parent_user_id": "US.ENT.1349434432340018",
                "previous_user_id": "US.13491208465402741918",
                "wa_id": "96650xxx30"
            },
            "timestamp": "1784255642",
            "type": "system"
        }
    ],
    "messaging_product": "whatsapp",
    "metadata": {
        "display_phone_number": "xxx",
        "phone_number_id": "xxx"
    },
    "wabaId": "xxx"
}
```

### 删除消息
```json
{
    "app_id": "3205",
    "business_phone": "xxx",
    "channel": 2,
    "contacts": [
        {
            "profile": {
                "name": "xxx"
            },
            "user_id": "CN.1163458429160977",
            "wa_id": "xxx"
        }
    ],
    "merchant_phone": "xxx",
    "messages": [
        {
            "cost": {
                "cdr_type": 1,
                "currency": "EUR",
                "direction": 2,
                "foreign_price": 0,
                "message_id": "wamid.HBgNODYxNTgwNjA0NjI1NBUCABIYIEFDQUM2REI2NjM5QUJCNjZCQ0IyQjBBNzM4OUM0QjBFAA==",
                "price": 0
            },
            "from": "xxx",
            "from_user_id": "CN.1163458429160977",
            "id": "wamid.HBgNODYxNTgwNjA0NjI1NBUCABIYIEFDQUM2REI2NjM5QUJCNjZCQ0IyQjBBNzM4OUM0QjBFAA==",
            "revoke": {
                "original_message_id": "wamid.HBgNODYxNTgwNjA0NjI1NBUCABIYIEFDRDExNkEyNEIyQUVFRkNGRDUwNUU3RjU2ODQ1MjkxAA=="
            },
            "timestamp": "1776307550",
            "type": "revoke"
        }
    ],
    "messaging_product": "whatsapp",
    "metadata": {
        "display_phone_number": "xxx",
        "phone_number_id": "xxx"
    },
    "wabaId": "xxx"
}
```

### 编辑后的新消息
```json
{
    "app_id": "3205",
    "business_phone": "xxx",
    "channel": 2,
    "contacts": [
        {
            "profile": {
                "name": "xxx"
            },
            "user_id": "CN.1163458429160977",
            "wa_id": "xxx"
        }
    ],
    "merchant_phone": "xxx",
    "messages": [
        {
            "cost": {
                "cdr_type": 1,
                "currency": "EUR",
                "direction": 2,
                "foreign_price": 0,
                "message_id": "wamid.HBgNODYxNTgwNjA0NjI1NBUCABIYIEFDNTkyQUFBREU2MTFBRjM4QTQ3RDRFMzhBNjA0QUQ4AA==",
                "price": 0
            },
            "edit": {
                "original_message_id": "wamid.HBgNODYxNTgwNjA0NjI1NBUCABIYIEFDRDcyOUIzNUY4NjM2MkNCNTE1NjBCNUVGNDcxNERCAA==",
                "message": {
                    "type": "text",
                    "text": {
                        "body": "Ruuu UU and"
                    }
                }
            },
            "from": "xxx",
            "from_user_id": "CN.1163458429160977",
            "id": "wamid.HBgNODYxNTgwNjA0NjI1NBUCABIYIEFDNTkyQUFBREU2MTFBRjM4QTQ3RDRFMzhBNjA0QUQ4AA==",
            "timestamp": "1776307591",
            "type": "edit"
        }
    ],
    "messaging_product": "whatsapp",
    "metadata": {
        "display_phone_number": "xxx",
        "phone_number_id": "xxx"
    },
    "wabaId": "xxx"
}
```

### 编辑前的旧消息
```json
{
    "app_id": "3205",
    "business_phone": "xxx",
    "channel": 2,
    "contacts": [
        {
            "profile": {
                "name": "xxx"
            },
            "user_id": "CN.1163458429160977",
            "wa_id": "xxx"
        }
    ],
    "merchant_phone": "xxx",
    "messages": [
        {
            "cost": {
                "cdr_type": 1,
                "currency": "EUR",
                "direction": 2,
                "foreign_price": 0,
                "message_id": "wamid.HBgNODYxNTgwNjA0NjI1NBUCABIYIEFDRDcyOUIzNUY4NjM2MkNCNTE1NjBCNUVGNDcxNERCAA==",
                "price": 0
            },
            "from": "xxx",
            "from_user_id": "CN.1163458429160977",
            "id": "wamid.HBgNODYxNTgwNjA0NjI1NBUCABIYIEFDRDcyOUIzNUY4NjM2MkNCNTE1NjBCNUVGNDcxNERCAA==",
            "text": {
                "body": "Ruuu"
            },
            "timestamp": "1776307568",
            "type": "text"
        }
    ],
    "messaging_product": "whatsapp",
    "metadata": {
        "display_phone_number": "xxx",
        "phone_number_id": "xxx"
    },
    "wabaId": "xxx"
}
```

### 群聊上行消息回执
```json
{
    "app_id": "6825",
    "business_phone": "xxx",
    "channel": 2,
    "contacts": [
        {
            "profile": {
                "name": "Oops",
                "username": "OopsMy"
            },
            "user_id": "CN.xxx",
            "wa_id": "xxx"
        }
    ],
    "merchant_phone": "xxx",
    "messages": [
        {
            "cost": {
                "cdr_type": 1,
                "currency": "CNY",
                "direction": 2,
                "foreign_price": 0,
                "message_id": "wamid.HBgSMTIwMzYzNDI4NzgzMDg1MjgzFQgAEhgUMkE0N0FENDg4QjU4QzAwQTE3RDUcGBJDTi43MzY2NTc1MzYyMDAzOTAVFAAA",
                "price": 0
            },
            "from": "xxx",
            "from_user_id": "CN.xxx",
            "group_id": "Y2FwaV9ncm91cDo4NTIzODUzMzg1OToxMjAzNjM0Mjg3ODMwODUyODMZD",
            "id": "wamid.HBgSMTIwMzYzNDI4NzgzMDg1MjgzFQgAEhgUMkE0N0FENDg4QjU4QzAwQTE3RDUcGBJDTi43MzY2NTc1MzYyMDAzOTAVFAAA",
            "text": {
                "body": "2333"
            },
            "timestamp": "1787138619",
            "type": "text"
        }
    ],
    "messaging_product": "whatsapp",
    "metadata": {
        "display_phone_number": "xxx",
        "phone_number_id": "xxx"
    },
    "wabaId": "xxx"
}
```

## 号码质量更新
### 云端 API 支持的每秒收发消息总量 (mps) 最多为 80 条，但企业可通过自动升级将此上限提升至 1,000 条。
### 当你的号码升级到更高吞吐量时，系统会触发 phone_number_quality_update Webhook，其中 event 设为 THROUGHPUT_UPGRADE，max_daily_conversations_per_business 设为 TIER_UNLIMITED。
```json
{
    "field": "phone_number_quality_update",
    "value": {
        "business_phone": "xxx",
        "current_limit": "TIER_UNLIMITED",
        "display_phone_number": "xxx",
        "event": "THROUGHPUT_UPGRADE",
        "time": 1779143350,
        "wabaId": "xxx"
    }
}
```


### 分享联系方式
- 当用户分享其联系方式（通过轻触 REQUEST_CONTACT_INFO 按钮或直接在聊天中分享联系方式）时，将触发联系人 Webhook。
- origin — 新属性。表示联系方式的分享方式。值可以是：
- contact_request — 用户通过轻触 REQUEST_CONTACT_INFO 按钮分享了联系方式。
- other — 用户直接在聊天中（而非通过 REQUEST_CONTACT_INFO 按钮）分享联系方式。
- vcard — 用户的虚拟联系人卡片，采用 vCard 格式。

#### 用户通过轻触 REQUEST_CONTACT_INFO 按钮分享了联系方式。
【发送请求联系方式模板消息或者请求联系方式互动类消息】
```json
{
    "app_id": "6825",
    "business_phone": "xxx",
    "channel": 2,
    "contacts": [
        {
            "profile": {
                "name": "xxx"
            },
            "user_id": "CN.748718174994326",
            "wa_id": "xxx"
        }
    ],
    "merchant_phone": "xxx",
    "messages": [
        {
            "contacts": [
                {
                    "name": {
                        "first_name": "xxx",
                        "formatted_name": "xxx"
                    },
                    "origin": "contact_request",
                    "phones": [
                        {
                            "phone": "xxx",
                            "type": "mobile",
                            "wa_id": "xxx"
                        }
                    ]
                }
            ],
            "cost": {
                "cdr_type": 1,
                "currency": "CNY",
                "direction": 2,
                "foreign_price": 0,
                "message_id": "wamid.HBgNODYxNzgxNjU0NTExORUCABIYIEFDN0I4MkIxNEJBNUFDOUIxOTIxRTJGNkU2NTI1Qzk0AA==",
                "price": 0
            },
            "from": "xxx",
            "from_user_id": "CN.748718174994326",
            "id": "wamid.HBgNODYxNzgxNjU0NTExORUCABIYIEFDN0I4MkIxNEJBNUFDOUIxOTIxRTJGNkU2NTI1Qzk0AA==",
            "timestamp": "1779325957",
            "type": "contacts"
        }
    ],
    "messaging_product": "whatsapp",
    "metadata": {
        "display_phone_number": "xxx",
        "phone_number_id": "xxx"
    },
    "wabaId": "xxx"
}
```


#### 用户直接在聊天中（而非通过 REQUEST_CONTACT_INFO 按钮）分享联系方式。
```json
{
    "app_id": "547",
    "business_phone": "xxx",
    "channel": 2,
    "contacts": [
        {
            "profile": {
                "name": "Mohxxx xxx"
            },
            "user_id": "GB.3560462274116992",
            "wa_id": "xxx"
        }
    ],
    "merchant_phone": "xxx",
    "messages": [
        {
            "contacts": [
                {
                    "name": {
                        "formatted_name": "Oranxxx"
                    },
                    "origin": "other",
                    "phones": [
                        {
                            "phone": "+62 895-xxx-xxx",
                            "type": "MOBILE",
                            "wa_id": "xxx"
                        }
                    ],
                    "vcard": "QkVHSU46VkNBUkQKVkVSU0lPTjozLjAKTjxxxxx"
                }
            ],
            "cost": {
                "cdr_type": 1,
                "currency": "USD",
                "direction": 2,
                "foreign_price": 0,
                "message_id": "wamid.HBgMNDQ3MzQ5MzIwNDk3FQIAEhggQUM5QzMzQUUxQTdEOEYwOEVENkI4OUM1MjZEQTM1NkQA",
                "price": 0
            },
            "from": "xxx",
            "from_user_id": "GB.3560462274116992",
            "id": "wamid.HBgMNDQ3MzQ5MzIwNDk3FQIAEhggQUM5QzMzQUUxQTdEOEYwOEVENkI4OUM1MjZEQTM1NkQA",
            "timestamp": "1779264041",
            "type": "contacts"
        }
    ],
    "messaging_product": "whatsapp",
    "metadata": {
        "display_phone_number": "xxx",
        "phone_number_id": "xxxx"
    },
    "wabaId": "xxx"
}
```


## 模板状态更新

模板状态事件event。值可以是：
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

### 模板已批准

```json
{
	"value": {
		"wabaId": "1049513xxxx7327",
		"event": "APPROVED",
		"time": 1713313467,
		"message_template_id": "1370101990353470",
		"message_template_name": "lostgreethungarian20",
		"message_template_language": "hu",
		"reason": "NONE"
	},
	"field": "message_template_status_update"
}
```

### 模板被拒绝

```json
{
	"value": {
		"wabaId": "1049513xxxx7327",
		"event": "REJECTED",
		"time": 1713165587,
		"message_template_id": "1084366229523542",
		"message_template_name": "mulanfreeen",
		"message_template_language": "en",
		"reason": "INCORRECT_CATEGORY"
	},
	"field": "message_template_status_update"
}
```

### 计划禁用的模板

```json
{
  "field": "message_template_status_update",
  "value": {
    "wabaId": "1049513xxxx7327",
    "event": "FLAGGED",
    "message_template_id": "TEMPLATE-ID",
    "message_template_name": "My message template",
    "message_template_language": "en-US",
    "reason": null,
    "disable_info": {
      "disable_date": "DATE"
    }
  }
}
```

### 模板已暂停

```json
{
    "value": {
        "wabaId": "1049513xxxx7327",
        "event": "PAUSED",
        "message_template_id": 6048,
        "message_template_name": "welcome",
        "message_template_language": "en_US",
        "reason": "NONE",
        "other_info": {
            "title": "SECOND_PAUSE",
            "description": "Your WhatsApp message template has been paused for 6 hours until Aug 31 at 12:47 AM UTC because it continued to have issues."
        }
    },
    "field": "message_template_status_update"
}
```

### 模板待删除

```json
{
    "value": {
        "wabaId": "1049513xxxx7327",
        "event": "PENDING_DELETION",
        "message_template_id": 1137,
        "message_template_name": "<MY_TEMPLATE_NAME>",
        "message_template_language": "en_US",
        "reason": "NONE"
    },
    "field": "message_template_status_update"
}
```

## 模板质量变更

```json
{
    "value": {
        "time": 1730390145,
        "message_template_id": "301336xxxx511624",
        "message_template_name": "simon_def2",
        "message_template_language": "en_US",
        "previous_quality_score": "UNKNOWN",
        "new_quality_score": "YELLOW",
        "wabaId": "10903xxxxxx0925"
    },
    "field": "message_template_quality_update"
}
```

### 模板类型变更 

```json
{
	"field": "template_category_update",
	"value": {
		"message_template_id": "138641***878",
		"message_template_language": "zh_CN",
		"message_template_name": "test_service_1",
		"new_category": "MARKETING",
		"time": 1745385279,
		"wabaId": "1386417***78"
	}
}
```

```json
{
    "field": "template_category_update",
    "value": {
        "message_template_id": "13864****7878",
        "message_template_language": "zh_CN",
        "message_template_name": "test_service_1",
        "new_category": "MARKETING",
        "previous_category": "UTILITY",
        "time": 1745385279,
        "wabaId": "13864****878"
    }
}
```

## WABA账号更新

### 沙盒号码升级为验证帐户

```json
{
    "value": {
        "business_phone": "1669xxxx193",
        "wabaId": "1049513xxxx7327",
        "phone_number": "PHONE_NUMBER",
        "event": "VERIFIED_ACCOUNT"
    },
    "field": "account_update"
}
```

### WhatsApp 企业帐户被禁止

```json
{
    "value": {
        "business_phone": "1669xxxx193",
        "wabaId": "1049513xxxx7327",
        "event": "DISABLED_UPDATE",
        "ban_info": {
            "waba_ban_state": "REINSTATE",
            "waba_ban_date": "DATE"
        }
    },
    "field": "account_update"
}
```

### WhatsApp 企业帐户违反政策

```json
{
    "value": {
        "business_phone": "1669xxxx193",
        "wabaId": "1049513xxxx7327",
        "event": "ACCOUNT_VIOLATION",
        "violation_info": {
            "violation_type": "VIOLATION_TYPE"
        }
    },
    "field": "account_update"
}
```

### WhatsApp 企业帐户因违反政策而受到限制

-restriction_type  "RESTRICTED_BIZ_INITIATED_MESSAGING" | "RESTRICTION_ON_ADD_PHONE_NUMBER_ACTION"| "RESTRICTED_CUSTOMER_INITIATED_MESSAGING"

```json
{
    "value": {
        "business_phone": "1669xxxx193",
        "wabaId": "1049513xxxx7327",
        "event": "ACCOUNT_RESTRICTION",
        "restriction_info": [
            {
                "restriction_type": "RESTRICTED_BIZ_INITIATED_MESSAGING",
                "expiration": "TIMESTAMP"
            }
        ]
    },
    "field": "account_update"
}
```

### WhatsApp 企业帐户审核已完成

```json
{
    "value": {
        "business_phone": "1669xxxx193",
        "wabaId": "1049513xxxx7327",
        "decision": "APPROVED"
    },
    "field": "account_review_update"
}
```

### WhatsApp 企业帐户已删除

```json
{
    "value": {
        "business_phone": "1669xxxx193",
        "wabaId": "1049513xxxx7327",
        "phone_number": "1669xxxx193",
        "event": "ACCOUNT_DELETED"
    },
    "field": "account_update"
}
```

### WhatsApp 企业帐户已从合作伙伴中添加

```json
{
    "field": "account_update",
    "value": {
        "business_phone": "xxx",
        "event": "PARTNER_ADDED",
        "time": 1772521398,
        "wabaId": "xxx",
        "waba_info": {
            "owner_business_id": "xxx",
            "waba_id": "xxx"
        }
    }
}
```

### WhatsApp 企业帐户已从合作伙伴中删除 [USER主动解除关联]
- disconnection_info object  指明断连是由您的客户端还是系统发起的。仅当存在 disconnection_info 时，才会包含在 PARTNER_REMOVED 事件中。
- initiated_by 值可以是：
1. SYSTEM — 断连由系统发起（例如，由于设备处于非活跃状态或强制断开）。
2. USER — 断连由客户发起（例如，更改了电话号码、在新设备上重新注册、删除了 WhatsApp 账户或使用消费者 WhatsApp 应用注册了业务电话号码）。
- reason 断连的原因。仅在商家同时使用 WhatsApp Business 应用和云端 API 时，才会包含在 PARTNER_REMOVED 事件中。[即共存方式注册]
值可以是：
1. ACCOUNT_DISCONNECTED — 由于系统强制执行或明确删除了其 WhatsApp 账户，账户已解除关联。可由 USER 或 SYSTEM 发起。
2. BUSINESS_DOWNGRADE — 已通过消费者 WhatsApp 应用注册其业务电话号码。
3. CHANGE_NUMBER — 更改了其电话号码。
4. COMPANION_INACTIVITY — 配套设备约 30 天处于非活跃状态。
5. PRIMARY_INACTIVITY — 主要设备约 14 天处于非活跃状态。
6. USER_RE_REGISTERED — 在新设备上重新注册。
```json
{
    "field": "account_update",
    "value": {
        "business_phone": "xxx",
        "disconnection_info": {
            "reason": "ACCOUNT_DISCONNECTED",
            "initiated_by": "USER"
        },
        "event": "PARTNER_REMOVED",
        "time": 1779853772,
        "wabaId": "xxx",
        "waba_info": {
            "owner_business_id": "xxx",
            "waba_id": "xxx"
        }
    }
}
```

### WhatsApp 企业帐户已从合作伙伴中删除[已通过消费者 WhatsApp 应用注册其业务电话号码。]
```json
{
    "field": "account_update",
    "value": {
        "business_phone": "xxx",
        "disconnection_info": {
            "reason": "BUSINESS_DOWNGRADE",
            "initiated_by": "USER"
        },
        "event": "PARTNER_REMOVED",
        "time": 1779981862,
        "wabaId": "xxx",
        "waba_info": {
            "owner_business_id": "xxx",
            "waba_id": "xxx"
        }
    }
}
```
### WhatsApp 企业帐户已从合作伙伴中删除[主要设备约 14 天处于非活跃状态。]
```json
{
    "field": "account_update",
    "value": {
        "business_phone": "xxx",
        "disconnection_info": {
            "reason": "PRIMARY_INACTIVITY",
            "initiated_by": "SYSTEM"
        },
        "event": "PARTNER_REMOVED",
        "time": 1779839797,
        "wabaId": "xxx",
        "waba_info": {
            "owner_business_id": "xxx",
            "waba_id": "xxx"
        }
    }
}
```

### 账户已移除  当 WhatsApp Business 业务账户因设备更换或电话号码重新注册而停用时发送。
```json
{
    "field": "account_update",
    "value": {
        "business_phone": "xxx",
        "event": "ACCOUNT_OFFBOARDED",
        "time": 1779776412,
        "wabaId": "xxx"
    }
}
```

### 当业务账号状态更改时，会触发此 Webhook。
- username — 状态发生变更的账号。如果 status 设置为 deleted，则省略。
- status — 值可以是：
1. approved — 表示账号已通过审核并对 WhatsApp 用户可见。当账号的状态从 reserved 更改为 approved，或账号通过 WhatsApp Business 应用进行更改时触发。
2. deleted — 表示账号已通过 WhatsApp Business 应用被删除。
3. reserved — 表示账号是为业务电话号码预留的，但对 WhatsApp 用户不可见。账号功能对所有人开放后，该账号就会变为可见。
```json
{
    "field": "business_username_updates",
    "value": {
        "business_phone": "xxx",
        "display_phone_number": "xxx",
        "status": "approved",
        "time": 1780275371,
        "username": "xxx",
        "wabaId": "xxx"
    }
}
```

### 账户已重新关联  在更换设备或重新注册电话号码后重新关联 WhatsApp Business 业务账户时发送。
```json
{
    "field": "account_update",
    "value": {
        "business_phone": "xxx",
        "event": "ACCOUNT_RECONNECTED",
        "time": 1779776471,
        "wabaId": "xxx"
    }
}
```

### 用户恢复接收营销消息

```json
{
    "value": {
        "messaging_product": "whatsapp",
        "metadata": {
            "display_phone_number": "xxx",
            "phone_number_id": "xxx"
        },
        "contacts": [
            {
                "profile": {
                    "name": "test user name"
                },
                "wa_id": "16315551111",
                "user_id": "US.13491208655302741918",
                "parent_user_id": "US.ENT.506847293015824"
            }
        ],
        "user_preferences": [
            {
                "wa_id": "xxx",
                "user_id": "US.13491208655302741918",
                "parent_user_id": "US.ENT.506847293015824",
                "detail": "User requested to resume marketing messages",
                "category": "marketing_messages",
                "value": "resume",
                "timestamp": 1753865209
            }
        ]
    },
    "field": "user_preferences"
}
```

### 用户关闭接收营销消息

```json
{
    "value": {
        "messaging_product": "whatsapp",
        "metadata": {
            "display_phone_number": "xxx",
            "phone_number_id": "xxx"
        },
        "contacts": [
            {
                "profile": {
                    "name": "test user name"
                },
                "wa_id": "16315551111",
                "user_id": "US.13491208655302741918",
                "parent_user_id": "US.ENT.506847293015824"
            }
        ],
        "user_preferences": [
            {
                "wa_id": "xxx",
                "user_id": "US.13491208655302741918",
                "parent_user_id": "US.ENT.506847293015824",
                "detail": "User requested to stop marketing messages",
                "category": "marketing_messages",
                "value": "stop",
                "timestamp": 1753407219
            }
        ]
    },
    "field": "user_preferences"
}

```

## flows 

### FLOW_STATUS_CHANGE

```json
{
    "field": "flows",
    "value": {
        "business_phone": "xxx",
        "event": "FLOW_STATUS_CHANGE",
        "flow_id": "xxx",
        "message": "Flow zelin2 changed status from DRAFT to PUBLISHED",
        "new_status": "PUBLISHED",
        "old_status": "DRAFT",
        "time": 1754040220,
        "wabaId": "xxx"
    }
}
```



### flows  ACTIVATED

```json
{
    "field": "flows",
    "value": {
        "alert_state": "ACTIVATED",
        "business_phone": "xxx",
        "event": "ENDPOINT_AVAILABILITY",
        "flow_id": "xxx",
        "message": "Flow endpoint availability was below 90% threshold in the last 60 minutes. Users are unable to open or use the flow.",
        "threshold": 90,
        "time": 1754335811,
        "wabaId": "xxx"
    }
}
```



### flows DEACTIVATED

```json
{
    "field": "flows",
    "value": {
        "alert_state": "DEACTIVATED",
        "business_phone": "xx",
        "event": "ENDPOINT_AVAILABILITY",
        "flow_id": "xxx",
        "message": "Flow endpoint availability successfully recovered. Users will now be able to open and use the flow.",
        "threshold": 90,
        "time": 1754306033,
        "wabaId": "xxx"
    }
}
```

## call回执

- calls object参数：

| 参数名        | 类型    | 说明                                  |
| ------------- | ------- | ------------------------------------- |
| call_id       | String  | call_id                               |
| from          | String  | 拨打方号码                            |
| to            | String  | 接听方号码                            |
| costs         | Objects | 费用信息                              |
| start_time    | String  | 通话开始时间戳                        |
| end_time      | String  | 通话终止时间戳                        |
| record        | String  | 录音文件地址                          |
| call_duration | Integer | 通话时长                              |
| fee_duration  | Integer | 计费时长                              |
| bill_type     | String  | 计费方式6+6                           |
| end_direction | Integer | 挂断方：0主叫， 1被叫，2服务器,3 未知 |
| end_reason    | String  | 终止原因                              |


- costs object参数：

| 参数名    | 类型    | 说明           |
| --------- | ------- | -------------- |
| direction | Integer | 1-呼出 0-呼入  |
| currency  | String  | 币种           |
| price     | Double  | 币种对应的费用 |


```json
{
    "app_id": 277,
    "business_phone": "xxx",
    "channel": 2,
    "merchant_phone": "xxx",
    "messaging_product": "whatsapp",
    "wabaId": "xxx",
    "calls": [
        {
            "call_id": "ae5b182f-f37b-123e-dcb0-42010a34f811",
            "from": "xxx",
            "to": "xxx",
            "costs": [
                {
                    "direction": 1,
                    "currency": "EUR",
                    "price": 1.2948
                }
            ],
            "start_time": "1755153316",
            "end_time": "1755153319",
            "record": "https://xxx",
            "call_duration": 55,
            "fee_duration": 60,
            "bill_type": "6+6",
            "end_direction": 1,
            "end_reason": "Busy Here"
        }
    ]
}
```

### group_lifecycle_update
当创建或删除群组时，会触发 group_lifecycle_update Webhook。

#### 群组创建成功
```json
{
    "field": "group_lifecycle_update",
    "value": {
        "business_phone": "xxx",
        "groups": [
            {
                "timestamp": 1786954374,
                "group_id": "Y2FwaV9ncmxxxTA3MTc4NDI0MjgZD",
                "type": "group_create",
                "request_id": "6F46CB321E61EDA7F728BFE1FB335886",
                "subject": "Nxcloud & Nxai With Other",
                "description": "NXCLOUD provides cloud communication products and messaging channels for businesses, including SMS, WhatsApp Business, Viber, and Zalo. SMS can be used for verification codes, notifications, alerts, and marketing messages.",
                "invite_link": "https://chat.whatsapp.com/HTGKoVQxxx",
                "join_approval_mode": "auto_approve"
            }
        ],
        "messaging_product": "whatsapp",
        "metadata": {
            "display_phone_number": "xxx",
            "phone_number_id": "xxx"
        },
        "wabaId": "xxx"
    }
}
```

#### 群组创建失败
```json
{
  "field": "group_lifecycle_update",
  "value": {
    "business_phone": "xxx",
    "groups": [
      {
        "timestamp": 1785487983,
        "type": "group_create",
        "request_id": "4C468D3D8B2F152408B012A36FB26D97",
        "subject": "New Nxai Nxcloud",
        "description": "NXCLOUD provides cloud communication products and messaging channels for businesses, including SMS, WhatsApp Business, Viber, and Zalo. SMS can be used for verification codes, notifications, alerts, and marketing messages.",
        "errors": [
          {
            "code": 131000,
            "title": "Something went wrong",
            "message": "(#131000) Something went wrong",
            "error_data": {
              "details": "Something went wrong."
            }
          }
        ]
      }
    ],
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "wabaId": "xxx"
  }
}
```

#### 群组删除成功
```json
{
    "field": "group_lifecycle_update",
    "value": {
        "business_phone": "xxx",
        "groups": [
            {
                "timestamp": 1786947213,
                "group_id": "Y2FwaV9ncm91xxxxNDgZD",
                "type": "group_delete",
                "request_id": "C2483A87908C1436191026074771CC93"
            }
        ],
        "messaging_product": "whatsapp",
        "metadata": {
            "display_phone_number": "xxx",
            "phone_number_id": "xxx"
        },
        "wabaId": "xxx"
    }
}
```

#### 群组删除失败
```json
{
  "field": "group_lifecycle_update",
  "value": {
    "business_phone": "xxx",
    "groups": [
      {
        "timestamp": 1786947213,
        "group_id": "Y2FwaV9ncm9xxxMzEzNzYxNDgZD",
        "type": "group_delete",
        "request_id": "C2483A87908C1436191026074771CC93",
        "errors": [
          {
            "code": 131000,
            "title": "Something went wrong",
            "message": "(#131000) Something went wrong",
            "error_data": {
              "details": "Something went wrong."
            }
          }
        ]
      }
    ],
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "wabaId": "xxx"
  }
}
```


### group_participants_update
当 WhatsApp 用户通过邀请链接加入群组、请求加入群组、取消加入请求或者一个或多个加入请求获得批准时，将会触发 group_participants_update Webhook。

#### 用户通过邀请链接成功加入群组
```json
{
    "field": "group_participants_update",
    "value": {
        "business_phone": "xxx",
        "groups": [
            {
                "timestamp": 1786954414,
                "group_id": "Y2FwaV9ncm91cDxxxMjgZD",
                "type": "group_participants_add",
                "reason": "invite_link",
                "added_participants": [
                    {
                        "user_id": "CN.xxx",
                        "username": "xxx",
                        "wa_id": "xxx"
                    }
                ]
            }
        ],
        "messaging_product": "whatsapp",
        "metadata": {
            "display_phone_number": "xxx",
            "phone_number_id": "xxx"
        },
        "wabaId": "xxx"
    }
}
```

#### 用户同意提交或取消加入请求
对于加入请求：GROUP_REQUEST_TYPE 设为 group_join_request_created。
对于取消请求：GROUP_REQUEST_TYPE 设为 group_join_request_revoked。
```json
{
    "field": "group_participants_update",
    "value": {
        "business_phone": "xxx",
        "groups": [
            {
                "timestamp": 1786948795,
                "group_id": "Y2FwaV9ncm91cDo4NTIxxxMzAwMjUZD",
                "type": "group_join_request_created",
                "join_request_id": "Q04uNzM2NjU3NTM2MjAwMzkwOjEyMDM2MzQxMDE1NDYzMDAyNQZDZD",
                "wa_id": "xxx",
                "user_id": "CN.xxx",
                "username": "xxx"
            }
        ],
        "messaging_product": "whatsapp",
        "metadata": {
            "display_phone_number": "xxx",
            "phone_number_id": "xxx"
        },
        "wabaId": "xxx"
    }
}
```

#### 加入请求已获批准
```json
{
    "field": "group_participants_update",
    "value": {
        "business_phone": "xxx",
        "groups": [
            {
                "timestamp": 1786954414,
                "group_id": "Y2FwaV9ncmxxxTA3MTc4NDI0MjgZD",
                "type": "group_participants_add",
                "reason": "invite_link",
                "added_participants": [
                    {
                        "user_id": "CN.xxx",
                        "username": "xxx",
                        "wa_id": "xxx"
                    }
                ]
            }
        ],
        "messaging_product": "whatsapp",
        "metadata": {
            "display_phone_number": "xxx",
            "phone_number_id": "xxx"
        },
        "wabaId": "xxx"
    }
}
```

#### 群组互动者移除成功
```json
{
    "field": "group_participants_update",
    "value": {
        "business_phone": "xxx",
        "groups": [
            {
                "timestamp": 1786953042,
                "group_id": "Y2FwaV9ncm9xxxMTI3NTI0ODIZD",
                "type": "group_participants_remove",
                "request_id": "1642A058D69994DFC42814D01D5F10AE",
                "removed_participants": [
                    {
                        "input": "xxx",
                        "user_id": "CN.xxx",
                        "username": "xxx",
                        "wa_id": "xxx"
                    }
                ],
                "initiated_by": "business"
            }
        ],
        "messaging_product": "whatsapp",
        "metadata": {
            "display_phone_number": "xxx",
            "phone_number_id": "xxx"
        },
        "wabaId": "xxx"
    }
}
```

#### 部分群组成员移除失败
```json
{
    "field": "group_participants_update",
    "value": {
        "business_phone": "xxx",
        "groups": [
            {
                "timestamp": 1786953050,
                "group_id": "Y2FwaV9ncm91xxxjM0MjY3MTI3NTI0ODIZD",
                "type": "group_participants_remove",
                "request_id": "73432246F2615D2EE43E59214BE7ECA6",
                "removed_participants": [
                    {
                        "input": "xxx",
                        "user_id": "CN.xxx",
                        "username": "xxx",
                        "wa_id": "xxx"
                    }
                ],
                "failed_participants": [
                    {
                        "input": "xxx",
                        "errors": [
                            {
                                "code": 131212,
                                "title": "Participant is not a part of the group.",
                                "message": "(#131212) Participant is not a part of the group.",
                                "error_data": {
                                    "details": "Participant is not present in the group."
                                }
                            }
                        ]
                    }
                ],
                "initiated_by": "business",
                "errors": [
                    {
                        "code": 131201,
                        "title": "Not all participant-level operations in the request succeeded.",
                        "message": "(#131201) Not all participant-level operations in the request succeeded.",
                        "error_data": {
                            "details": "Failed to add some participants to the group"
                        }
                    }
                ]
            }
        ],
        "messaging_product": "whatsapp",
        "metadata": {
            "display_phone_number": "xxx",
            "phone_number_id": "xxx"
        },
        "wabaId": "xxx"
    }
}
```

#### 群组成员移除失败
```json
{
  "field": "group_participants_update",
  "value": {
    "business_phone": "xxx",
    "groups": [
      {
        "timestamp": 1786953050,
        "group_id": "Y2FwaV9ncm91xxxjM0MjY3MTI3NTI0ODIZD",
        "type": "group_participants_remove",
        "request_id": "73432246F2615D2EE43E59214BE7ECA6",
        "failed_participants": [
          {
            "input": "xxx",
            "errors": [
              {
                "code": 131212,
                "title": "Participant is not a part of the group.",
                "message": "(#131212) Participant is not a part of the group.",
                "error_data": {
                  "details": "Participant is not present in the group."
                }
              }
            ]
          }
        ],
        "initiated_by": "business",
        "errors": [
          {
            "code": 131201,
            "title": "Not all participant-level operations in the request succeeded.",
            "message": "(#131201) Not all participant-level operations in the request succeeded.",
            "error_data": {
              "details": "Failed to add some participants to the group"
            }
          }
        ]
      }
    ],
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "wabaId": "xxx"
  }
}
```

#### 群组成员主动退出
initiated_by = participant
当群组成员退出群组时，将会发送此 Webhook。initiated_by 字段以及仅 removed_participants 列表中的 wa_id 将指向退出群组的成员。
```json
{
    "field": "group_participants_update",
    "value": {
        "business_phone": "xxx",
        "groups": [
            {
                "timestamp": 1787017472,
                "group_id": "Y2FwaV9ncm91cDxxxI0MjgZD",
                "type": "group_participants_remove",
                "removed_participants": [
                    {
                        "user_id": "CN.xxx",
                        "username": "xxx",
                        "wa_id": "xxx"
                    }
                ],
                "initiated_by": "participant"
            }
        ],
        "messaging_product": "whatsapp",
        "metadata": {
            "display_phone_number": "xxx",
            "phone_number_id": "xxx"
        },
        "wabaId": "xxx"
    }
}
```

### group_settings_update
若你管理的群组被暂时停用，你可能会收到 Webhook 通知。若你管理的被暂停群组解除了暂时停用状态，你也可能会收到 Webhook。

#### 群组设置更新成功
- 更新头像
```json
{
    "field": "group_settings_update",
    "value": {
        "business_phone": "xxx",
        "groups": [
            {
                "timestamp": 1786954449,
                "group_id": "Y2FwaV9ncm91xxxDI0MjgZD",
                "type": "group_settings_update",
                "request_id": "7047903CDF6ACDA36B8E0BBDC4E0D4A7",
                "profile_picture": {
                    "mime_type": "image/jpeg",
                    "update_successful": true,
                    "sha256": "odX9hAVc3IDn4wX+HmLImeG6gekgWdCTG9/OxNPFV+c="
                }
            }
        ],
        "messaging_product": "whatsapp",
        "metadata": {
            "display_phone_number": "xxx",
            "phone_number_id": "xxx"
        },
        "wabaId": "xxx"
    }
}
```

- 更新群内容等其他信息
```json
{
    "field": "group_settings_update",
    "value": {
        "business_phone": "xxx",
        "groups": [
            {
                "timestamp": 1786951856,
                "group_id": "Y2FwaV9ncm91xxxTQ2MzAwMjUZD",
                "type": "group_settings_update",
                "request_id": "E7488624BCAE18048B51F2630EB519B3",
                "group_subject": {
                    "text": "NXCLOUD & NXAI PROJECT",
                    "update_successful": true
                },
                "group_description": {
                    "text": "Reach target consumers promptly and precisely through text, voice, video, files, and short links to promote company products or services, ensuring cost-effective customer acquisition.",
                    "update_successful": true
                }
            }
        ],
        "messaging_product": "whatsapp",
        "metadata": {
            "display_phone_number": "xxx",
            "phone_number_id": "xxx"
        },
        "wabaId": "xxx"
    }
}
```

#### 群组设置更新部分失败
```json
{
    "field": "group_settings_update",
    "value": {
        "business_phone": "xxx",
        "groups": [
            {
                "timestamp": 1786951856,
                "group_id": "Y2FwaV9ncm91xxxTQ2MzAwMjUZD",
                "type": "group_settings_update",
                "request_id": "E7488624BCAE18048B51F2630EB519B3",
                "group_subject": {
                    "text": "Test Subject",
                    "update_successful": false,
                    "errors": [
                        {
                            "code": "ERROR_CODE",
                            "message": "ERROR_MESSAGE",
                            "title": "ERROR_TITLE",
                            "error_data": {
                                "details": "ERROR_DETAILS"
                            }
                        }
                    ]
                },
                "group_description": {
                    "text": "Reach target consumers promptly and precisely through text, voice, video, files, and short links to promote company products or services, ensuring cost-effective customer acquisition.",
                    "update_successful": true
                },
                "errors": [
                    {
                        "code": "ERROR_CODE",
                        "message": "ERROR_MESSAGE",
                        "title": "ERROR_TITLE",
                        "error_data": {
                            "details": "ERROR_DETAILS"
                        }
                    }
                ]
            }
        ],
        "messaging_product": "whatsapp",
        "metadata": {
            "display_phone_number": "xxx",
            "phone_number_id": "xxx"
        },
        "wabaId": "xxx"
    }
}
```

### group_status_update

#### 群组暂时停用
"type": "group_suspend"
```json
{
    "field": "group_status_update",
    "value": {
        "business_phone": "xxx",
        "groups": [
            {
                "timestamp": "1786951856",
                "type": "group_suspend",
                "group_id": "xxx"
            }
        ],
        "messaging_product": "whatsapp",
        "metadata": {
            "display_phone_number": "xxx",
            "phone_number_id": "xxx"
        },
        "wabaId": "xxx"
    }
}
```

#### 群组暂时停用状态已解除
"type": "group_suspend_cleared"
```json
{
    "field": "group_status_update",
    "value": {
        "business_phone": "xxx",
        "groups": [
            {
                "timestamp": "1786951856",
                "type": "group_suspend_cleared",
                "group_id": "xxx"
            }
        ],
        "messaging_product": "whatsapp",
        "metadata": {
            "display_phone_number": "xxx",
            "phone_number_id": "xxx"
        },
        "wabaId": "xxx"
    }
}
```
