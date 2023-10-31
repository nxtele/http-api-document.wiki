# webhook
对提供的webhook地址，进行WhatsApp业务相关的推送信息（目前webhook支持推送[状态回复](#状态回复)，[消息回复](#消息回复)）

- URL：`webhook_url`
- Method：`POST`
- Content-Type：`application/json`

## 状态回复
对调用WhatsApp-API发送消息的场景，提供消息的回执情况

### 响应参数
body参数：

参数名 | 类型 | 说明
-- | -- | --
statuses | array[status JsonObject] | 结果编码
business_phone | String | 商户电话
messaging_product | String | 消息类型，固定值”whatsapp“

- status object参数：

参数名 | 类型 | 说明
-- | -- | --
conversation | JsonObject | 会话信息
errors | array[error JsonObject] | 错误信息
recipient_id | String | 收件人WhatsApp_id
timestamp | String | 回调时间戳
status | String | 消息的状态，[sent（已发送）](#消息已发送)，[delivered（已送达)](#消息已送达)，[read（已读）](#消息已读)，[failed（发送失败）](#消息发送失败)，[deleted（已删除）](#消息已删除)
id | String | 消息ID
costs | array[cost object] | 费用信息

- conversation object参数：

参数名 | 类型 | 说明
-- | -- | --
id | String | 会话ID
expiration_timestamp | String | 会话过期时间戳
origin | JsonObject | 会话类型信息

- origin object参数：

参数名 | 类型 | 说明
-- | -- | --
type| String | 会话类型
```
"marketing": "(2023-06-01生效)商家使用划为 MARKETING 类的消息模板发起对话",对应direction=4营销
"utility": "(2023-06-01生效)商家使用划为 UTILITY 类的消息模板发起对话",对应direction=5通知
"authentication": "(2023-06-01生效)商家使用划为 AUTHENTICATION 类的消息模板发起对话", 对应direction=6验证
"service": "(2023-06-01生效)用户发起对话",对应direction=7服务
"referral_conversion": "(2023-06-01生效) (免费) 用户通过点击 WhatsApp 直达广告或 Facebook 公共主页行动号召按钮发起对话",对应direction=8免费会话
```

- error object参数：

参数名 | 类型 | 说明
-- | -- | --
code| Integer | 平台错误码（[错误码说明](#错误码说明)）
meta_code| Integer | meta错误码
title| String | 错误信息

- cost object参数:

参数名 | 类型 | 说明
-- | -- | --
currency| String | 币种
price| number | 客户售价（本币CNY）
foreign_price | number | 客户售价（外币）
cdr_type| Integer | cdr类型， 2023年6月1日起 采用 4营销 5通知 6验证 7服务 8免费会话 这五个类型。1（消息），2（商户会话），3（用户会话）将被废弃使用
message_id| String | wa消息id
direction| Integer | 方向，1（下行），2（上行）

### 响应示例
#### 消息已发送
```json
{
    "statuses":[
        {
            "id":"wamid.HBgNODYxNzYwNjA1MDgxORUCABEYEjI4RTcyNzFGRDVGQTQwQkQ1RAA=",
            "status":"sent",
            "timestamp":"1660019986",
            "recipient_id":"86176xxxx0819",
            "conversation":{
                "id":"72569257438b471cae074da84bed1b83",
                "expiration_timestamp":"1660106400",
                "origin":{
                    "type":"authentication"
                }
            },
            "costs":[
                {
                    "currency":"USD",
                    "price":0,
                    "foreign_price":0,
                    "cdr_type":1,
                    "message_id":"wamid.HBgNNjI4MTI4MTM3NTYwNBUCABEYEkMzODdBNTEzMTAxNDhFMEI5NQA=",
                    "direction":1
                },
                {
                    "currency":"USD",
                    "price":0.1381,
                    "foreign_price":0.02,
                    "cdr_type":4,
                    "message_id":"wamid.HBgNNjI4MTI4MTM3NTYwNBUCABEYEkMzODdBNTEzMTAxNDhFMEI5NQA=",
                    "direction":1
                }
            ]
        }
    ]
}
```

#### 消息已送达
```json
{
  "statuses": [
    {
      "id": "wamid.HBgNODYxNzYwNjA1MDgxORUCABEYEjI4RTcyNzFGRDVGQTQwQkQ1RAA=",
      "status": "delivered",
      "timestamp": "1660019987",
      "recipient_id": "86176xxxx0819",
      "conversation": {
        "id": "72569257438b471cae074da84bed1b83",
        "origin": {
          "type": "authentication"
        }
      }
    }
  ]
}
```

#### 消息已读
```json
{
  "statuses": [
    {
      "id": "wamid.HBgNODYxNzYwNjA1MDgxORUCABEYEjI4RTcyNzFGRDVGQTQwQkQ1RAA=",
      "status": "read",
      "timestamp": "1660019990",
      "recipient_id": "86176xxxx0819"
    }
  ]
}
```

#### 消息发送失败
##### 错误码说明

code | message | 解决办法
-- | -- | --
9001 | System business error | 平台错误，请联系相关人员排查
10000 | Meta Error | whatsapp官方发送错误，详情参见meta_code、title
10001 | Wa Engine Error | WhatsApp-Engine上游错误
10002 | Wa Engine Send Message Timeout | WhatsApp-Engine发送超时

```json
{
  "statuses": [
    {
      "errors": [
                {
                    "code": 10000,
                    "meta_code": 132001,
                    "title": "Meta Error((#132001) Template name does not exist in the translation)"
                }
            ],
      "id": "ID",
      "recipient_id": "WHATSAPP_ID",
      "status": "failed",
      "timestamp": "TIMESTAMP"
    }
  ]
}
```

#### 消息已删除
```json
{
  "statuses": [
    {
      "id": "ID",
      "recipient_id": "WHATSAPP_ID",
      "status": "deleted",
      "timestamp": "TIMESTAMP",
      "type": "message",
      "message": {
        "recipient_id": "WHATSAPP_ID"
      }
    }
  ]
}
```

## 消息回复
对WhatsApp用户发送消息到商户号码的场景，提供入站消息的推送情况

### 响应参数
body参数：

参数名 | 类型 | 说明
-- | -- | --
contacts | array[contact JsonObject] | 提供联系人的信息
messages | array[message JsonObject] | 入站消息
business_phone | String | 商户电话
messaging_product | String | 消息类型，固定值”whatsapp“

- contact object参数：

参数名 | 类型 | 说明
-- | -- | --
profile | JsonObject | 配置文件对象
wa_id | String | 联系人的 WhatsApp ID

- profile object参数：

参数名 | 类型 | 说明
-- | -- | --
name | String | 发件人的配置文件名称

- message object参数：

参数名 | 类型 | 说明
-- | -- | --
from | String | 发件人的 WhatsApp ID
id | String | 消息标识，此 ID 可用于将消息标记为已读
timestamp | String | 消息接收时间戳
type | String | 支持接收的消息类型<br>1. text 文本<br>2. image  图片<br>3. video  视频<br>4. voice  语音<br>5. audio  音频<br>6. document  文件<br>7. location 位置<br>8. sticker 贴图表情
cost | JsonObject | 费用信息

- cost object参数:

参数名 | 类型 | 说明
-- | -- | --
currency| String | 币种
price| number | 客户售价（本币CNY）
foreign_price | number | 客户售价（外币）
cdr_type | Integer | cdr类型，4营销 5通知 6验证 7服务 8广告推广这五个类型
message_id | String | wa消息id
direction | Integer | 方向，1（下行），2（上行）

- 消息类型
1. 文本消息参数：

参数名 | 类型 | 说明
-- | -- | --
text | JsonObject | [参照响应示例](#文本消息响应示例) 文本消息内容，type=text时有值

- text object参数：

参数名 | 类型 | 说明
-- | -- | --
body | String | 消息文本

***

2. 图片消息参数：

参数名 | 类型 | 说明
-- | -- | --
image | JsonObject | [参照响应示例](#图片消息响应示例) 图片消息内容，type=image时有值

- image object参数：

参数名 | 类型 | 说明
-- | -- | --
id | String | 媒体存储的id，可用于获取媒体链接
caption | String | 图片的描述
mime_type | String | 媒体文件的MiME类型
sha256 | String | 媒体文件的校验签名

***

3. 视频消息参数：

参数名 | 类型 | 说明
-- | -- | --
video | JsonObject | [参照响应示例](#视频消息响应示例) 视频消息内容，type=video时有值

- video object参数：

参数名 | 类型 | 说明
-- | -- | --
id | String | 媒体存储的id，可用于获取媒体链接
caption | String | 视频的描述
mime_type | String | 媒体文件的MiME类型
sha256 | String | 媒体文件的校验签名

***

4. 语音消息参数：

参数名 | 类型 | 说明
-- | -- | --
voice | JsonObject | [参照响应示例](#语音消息响应示例) 语音消息内容，type=voice时有值

- voice object参数：

参数名 | 类型 | 说明
-- | -- | --
id | String | 媒体存储的id，可用于获取媒体链接
mime_type | String | 媒体文件的MiME类型
sha256 | String | 媒体文件的校验签名

***

5. 音频消息参数：

参数名 | 类型 | 说明
-- | -- | --
audio | JsonObject | [参照响应示例](#音频消息响应示例) 音频消息内容，type=audio时有值

- audio object参数：

参数名 | 类型 | 说明
-- | -- | --
id | String | 媒体存储的id，可用于获取媒体链接
mime_type | String | 媒体文件的MiME类型
sha256 | String | 媒体文件的校验签名

***

6. 文档消息参数：

参数名 | 类型 | 说明
-- | -- | --
document | JsonObject | [参照响应示例](#文档消息响应示例) 文档消息内容，type=document时有值

- document object参数：

参数名 | 类型 | 说明
-- | -- | --
id | String | 媒体存储的id，可用于获取媒体链接
mime_type | String | 媒体文件的MiME类型
sha256 | String | 媒体文件的校验签名
filename | String | 文档文件名称

***

7. 位置消息参数：

参数名 | 类型 | 说明
-- | -- | --
location | JsonObject | [参照响应示例](#位置消息响应示例) 位置消息内容，type=location时有值

- location object参数：

参数名 | 类型 | 说明
-- | -- | --
longitude | String | 位置的经度信息
latitude | String | 位置的维度信息
name | String | 位置的名称
address | String | 位置的详细地址信息

***

8. 贴图表情消息参数：

参数名 | 类型 | 说明
-- | -- | --
sticker | JsonObject | [参照响应示例](#贴图表情消息响应示例) 贴图表情消息内容，type=sticker时有值

- sticker object参数：

参数名 | 类型 | 说明
-- | -- | --
id | String | 媒体存储的id，可用于获取媒体链接

***

### 响应示例
#### 文本消息响应示例
```json
{
  "contacts": [
    {
      "profile": {
        "name": "Jay"
      },
      "wa_id": "86176xxxx0819"
    }
  ],
  "messages": [
    {
      "from": "86176xxxx0819",
      "id": "ABGHhhdgYFCBnwIQNkLO2ipL1_ZpZ41mwgMHEg",
      "text": {
        "body": "你好"
      },
      "timestamp": "1663053831",
      "type": "text",
      "cost": {
                "currency": "USD",
                "price": 0,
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
        "name": "Jay"
      },
      "wa_id": "86176xxxx0819"
    }
  ],
  "messages": [
    {
      "from": "86176xxxx0819",
      "id": "ABGHhhdgYFCBnwIQk5kC-xMSoi3XpEwoF2ZkIg",
      "image": {
        "id": "2bc7102f-5491-40b1-a92f-338303eab9d3",
        "mime_type": "image/jpeg",
        "sha256": "0ed3d9d4db83ed7751314af5f2e9bf008edc49a101bebb9054a97f824cf2136b"
      },
      "timestamp": "1663053029",
      "type": "image",
      "cost": {
                "currency": "USD",
                "price": 0,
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
        "name": "Jay"
      },
      "wa_id": "86176xxxx0819"
    }
  ],
  "messages": [
    {
      "from": "86176xxxx0819",
      "id": "ABGHhhdgYFCBnwIQysyxXFholwoQ-lCwUTTWfw",
      "timestamp": "1663054466",
      "type": "video",
      "video": {
        "id": "bfc0619d-995e-49da-9869-e911a34c43b9",
        "mime_type": "video/mp4",
        "sha256": "e0ceec95f44fec6282ab02f947ee92dbe481dacf0478618a997580a822acc88b"
      },
      "cost": {
                "currency": "USD",
                "price": 0,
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
        "name": "Jay"
      },
      "wa_id": "86176xxxx0819"
    }
  ],
  "messages": [
    {
      "from": "86176xxxx0819",
      "id": "ABGHhhdgYFCBnwIQyrJn0a5IBKlmHZqf_uAuFw",
      "timestamp": "1663055136",
      "type": "voice",
      "voice": {
        "id": "25fdf335-d846-4e6c-9aa8-35f25abc564c",
        "mime_type": "audio/ogg; codecs=opus",
        "sha256": "f321ac774459c50e376048d6f2c02fc2c14f13be85c5e52a67ec16a358b34de7"
      },
      "cost": {
                "currency": "USD",
                "price": 0,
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
        "name": "Jay"
      },
      "wa_id": "86176xxxx0819"
    }
  ],
  "messages": [
    {
      "audio": {
        "id": "aab95384-fc19-4136-a330-97e1f8a4cb02",
        "mime_type": "audio/mpeg",
        "sha256": "9a73ab6362694fba48a5027c8443ceb34838009601ce480d85f08c600cf520f1"
      },
      "from": "86176xxxx0819",
      "id": "ABGHhhdgYFCBnwIQdSLi6R7UCDSsCqNkjrtczg",
      "timestamp": "1663053098",
      "type": "audio",
      "cost": {
                "currency": "USD",
                "price": 0,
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
        "name": "Jay"
      },
      "wa_id": "86176xxxx0819"
    }
  ],
  "messages": [
    {
      "document": {
        "caption": "null.txt",
        "filename": "null.txt",
        "id": "806bb2f3-d8cc-4477-8b4d-d89df862f6c0",
        "mime_type": "text/plain",
        "sha256": "90c7bd7c509aa1d68c09a67b9ba2d17022a6861681fbd75c8845ee48193e8646"
      },
      "from": "86176xxxx0819",
      "id": "ABGHhhdgYFCBnwIQGvyQjDNptdnjvjN0dkD90Q",
      "timestamp": "1663052759",
      "type": "document",
      "cost": {
                "currency": "USD",
                "price": 0,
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
        "name": "Jay"
      },
      "wa_id": "86176xxxx0819"
    }
  ],
  "messages": [
    {
      "from": "86176xxxx0819",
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
                "price": 0,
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
        "name": "Jay"
      },
      "wa_id": "86176xxxx0819"
    }
  ],
  "messages": [
    {
      "from": "86176xxxx0819",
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
        "sha256": "98267fedaeac67a4cc6b5e18a2444249fba5b6363a690115139675d53a63b0ff"
      },
      "timestamp": "1663054803",
      "type": "sticker",
      "cost": {
                "currency": "USD",
                "price": 0,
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
