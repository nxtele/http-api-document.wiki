# webhook
对提供的webhook地址，进行WhatsApp业务相关的推送信息

- URL：`webhook_url`
- Method：`POST`
- Content-Type：`applicatin/json`

## 状态回复
对调用WhatsApp-API发送消息的场景，提供消息的回执情况

### 请求参数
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
conversation | String | 收件人WhatsApp_id
timestamp | String | 回调时间戳
status | String | 消息的状态，[sent（已发送）](#消息已发送)，[delivered（已送达)](#消息已送达)，[read（已读）](#消息已读)，[failed（发送失败）](#消息发送失败)
id | String | 消息ID

- conversation object参数：

参数名 | 类型 | 说明
-- | -- | --
id | String | 会话ID
expiration_timestamp | String | 会话过期时间戳
origin | JsonObject | 

- origin object参数：

参数名 | 类型 | 说明
-- | -- | --
type| String | 会话类型

- error object参数：

参数名 | 类型 | 说明
-- | -- | --
code| Integer | 错误码
title| String | 错误信息

### 请求示例
#### 消息已发送
```json
{
  "statuses": [
    {
      "id": "wamid.HBgNODYxNzYwNjA1MDgxORUCABEYEjI4RTcyNzFGRDVGQTQwQkQ1RAA=",
      "status": "sent",
      "timestamp": "1660019986",
      "recipient_id": "8617606050819",
      "conversation": {
        "id": "72569257438b471cae074da84bed1b83",
        "expiration_timestamp": "1660106400",
        "origin": {
          "type": "business_initiated"
        }
      },
      "pricing": {
        "billable": true,
        "pricing_model": "CBP",
        "category": "business_initiated"
      }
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
      "recipient_id": "8617606050819",
      "conversation": {
        "id": "72569257438b471cae074da84bed1b83",
        "origin": {
          "type": "business_initiated"
        }
      },
      "pricing": {
        "billable": true,
        "pricing_model": "CBP",
        "category": "business_initiated"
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
      "recipient_id": "8617606050819"
    }
  ]
}
```

#### 消息发送失败
```json
{
  "statuses": [
    {
      "errors": [
        {
          "code": 470,
          "title": "Failed to send message because you are outside the support window for freeform messages to this user. Please use a valid HSM notification or reconsider."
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

## 消息回复
对WhatsApp用户发送消息到商户号码的场景，提供入站消息的推送情况


