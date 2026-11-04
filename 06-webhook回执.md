# 06 Webhook 回执

本文档说明 Meta Business Agent 场景下的 WhatsApp `standby` Webhook 回执。
当 Meta Business Agent 或该号码上的其他发送方正在处理会话时，业务系统作为被动监听方，通过 `standby` 字段接收实时会话事件。

参考文档：[WhatsApp Webhooks - standby]()

## 1. 使用场景

启用 Meta Business Agent 后，同一个 WhatsApp Business Phone Number 会由多个发送方共享。
对任意消费者会话，当前只有一个发送方是主动处理方，其他发送方处于 standby 状态。

当业务系统处于 standby 状态时，系统仍需接收 Webhook，以便：

- 维护完整会话上下文：即使消息由 Meta Business Agent 处理，业务系统也能同步消费者消息、Agent 回复和状态回执。
- 支持人工接管：当业务系统通过 Thread Control 取得会话控制权时，客服或业务流程可以基于完整上下文继续处理。
- 监控 Agent 行为：业务系统可以记录 Meta Business Agent 代表商户发送的内容。
- 跟踪送达结果：业务系统可以观察 Agent 出站消息的 `sent`、`delivered`、`read` 等状态。

`standby` Webhook 是监听事件。业务系统收到该事件后通常只做同步、记录、分析或触发内部通知，不应因为收到 `standby.messages` 就自动回复用户。需要接管会话时，应先通过会话控制能力取得主动处理权。

## 2. 事件类型

| 触发场景 | 事件含义 | 字段路径 |
| --- | --- | --- |
| WhatsApp 用户发送消息，且业务系统不是当前主动处理方 | 入站待命消息 | `value.standby.messages` |
| Meta Business Agent 或其他发送方向 WhatsApp 用户发送消息 | 出站消息回传 | `value.standby.message_echoes` |
| Meta Business Agent 或其他发送方发送的消息状态更新 | 消息状态回执 | `value.standby.statuses` |
| 会话控制权发生转移 | 控制权变更回执 | `value.control_taken` |

字段判断建议：

- 优先通过 `field=standby` 识别事件类型。
- 在 `value.standby` 内按 `messages`、`message_echoes`、`statuses` 三类数组分流处理。
- 一个回调载荷可能只包含其中一类数组；处理逻辑不应假设三个数组同时存在。

## 3. 通用载荷结构

`standby` 回执使用 WhatsApp Webhook 的标准外层结构。

通用字段：

| 字段名 | 字段类型 | 字段含义 |
| --- | --- | --- |
| field | string | Webhook 订阅字段。standby 回执固定为 `standby`。 |
| value.messaging_product | string | 消息产品类型，WhatsApp 场景为 `whatsapp`。 |
| value.business_phone | string | 商户 WhatsApp 号码，平台侧扩展字段。 |
| value.metadata.display_phone_number | string | WhatsApp Business Phone Number 展示号码。 |
| value.metadata.phone_number_id | string | WhatsApp Business Phone Number ID。 |
| value.wabaId | string | WhatsApp Business Account ID，平台侧扩展字段。 |
| value.standby.contacts | array<object> | 联系人信息。入站消息和状态回执中可能出现。 |
| value.standby.messages | array<object> | 消费者入站消息。 |
| value.standby.message_echoes | array<object> | 非当前业务系统发送方的出站消息副本。 |
| value.standby.statuses | array<object> | 出站消息状态回执。 |

联系人字段：

| 字段名 | 字段类型 | 字段含义 |
| --- | --- | --- |
| profile.name | string | WhatsApp 用户资料名称。 |
| wa_id | string | WhatsApp 用户号码标识。 |
| user_id | string | WhatsApp 用户 ID。启用用户 ID 能力时可能返回。 |

## 4. 入站待命消息

当 WhatsApp 用户发送消息，而 Meta Business Agent 是当前主动处理方时，业务系统会收到 `standby.messages`。该事件表示“用户说了什么”，但不表示业务系统当前可以直接回复。

消息字段：

| 字段名 | 字段类型 | 字段含义                                                                                             |
| --- | --- |--------------------------------------------------------------------------------------------------|
| id | string | WhatsApp 消息 ID。建议作为幂等主键之一。                                                                       |
| from | string | WhatsApp 用户号码标识。                                                                                 |
| from_user_id | string | WhatsApp 用户 ID。启用用户 ID 能力时可能返回。                                                                  |
| timestamp | string | 消息时间戳，Unix 秒级字符串。                                                                                |
| type | string | 消息类型，例如 text, image, document, audio, video, location, contacts, interactive, button, reaction.等 |
| text.body | string | 文本消息内容，`type=text` 时出现。                                                                          |
| interactive | object | 互动消息内容，`type=interactive` 时出现。                                                                   |
| context | object | 被回复或被点击的上下文消息，互动消息中可能出现。                                                                         |

### 4.1 文本入站消息

```json
{
  "field": "standby",
  "value": {
    "business_phone": "xxx",
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "standby": {
      "contacts": [
        {
          "profile": {
            "name": "xxx"
          },
          "wa_id": "xxx",
          "user_id": "CN.xxx"
        }
      ],
      "messages": [
        {
          "from": "xxx",
          "from_user_id": "CN.xxx",
          "id": "wamid.HBgNODYxNTAxOTQxOTMwOBUCABIYFjNFQjBENzRFNDc1QUY4MTlFQUQxQzEA",
          "timestamp": "1787885367",
          "text": {
            "body": "你可以推荐什么产品"
          },
          "type": "text"
        }
      ]
    },
    "wabaId": "xxx"
  }
}
```

### 4.2 互动入站消息

```json
{
  "field": "standby",
  "value": {
    "business_phone": "xxx",
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "standby": {
      "contacts": [
        {
          "profile": {
            "name": "xxx"
          },
          "wa_id": "xxx",
          "user_id": "CN.xxx"
        }
      ],
      "messages": [
        {
          "context": {
            "from": "xxx",
            "id": "wamid.HBgNODYxNTAxOTQxOTMwOBUCABEYEjdCREY2RkE0RURGQTQ4QkEyRAA="
          },
          "from": "xxx",
          "from_user_id": "CN.xxx",
          "id": "wamid.HBgNODYxNTAxOTQxOTMwOBUCABIYFjNFQjA0NjAwODg1MEI0RTk2QkVEQjMA",
          "timestamp": "1787886897",
          "type": "interactive",
          "interactive": {
            "type": "list_reply",
            "list_reply": {
              "id": "biz_ai_list_pantry_cat",
              "title": "Cloud Solutions",
              "description": "One-stop CPaaS and SaaS connectivity for enterprises."
            }
          }
        }
      ]
    },
    "wabaId": "xxx"
  }
}
```

## 5. 出站消息回传

当 Meta Business Agent 或该号码上的其他发送方向消费者发送消息时，业务系统会收到 `standby.message_echoes`。回传内容是发送时提交给消息发送 API 的参数副本，而不是 WhatsApp 客户端最终渲染后的展示内容。

回传字段：

| 字段名 | 字段类型 | 字段含义                                                                                             |
| --- | --- |--------------------------------------------------------------------------------------------------|
| id | string | WhatsApp 消息 ID。可用于关联后续 `statuses.id`。                                                            |
| timestamp | string | 发送时间戳，Unix 秒级字符串。                                                                                |
| message.to | string | 接收方 WhatsApp 用户号码标识。                                                                             |
| message.recipient | string | 接收方用户 ID。启用用户 ID 能力时可能返回。                                                                        |
| message.recipient_type | string | 接收方类型，通常为 `individual`。                                                                          |
| message.type | string | 消息类型，例如 text, template, image, document, audio, video, location, contacts, interactive, button, reaction.等 |
| message.biz_opaque_callback_data | string | 发送消息时携带的业务透传数据，后续状态回执中会回传。                                                                       |
| message.text | object | 文本消息参数，`message.type=text` 时出现。                                                                  |
| message.interactive | object | 互动消息参数，`message.type=interactive` 时出现。                                                           |

### 5.1 文本出站消息

```json
{
  "field": "standby",
  "value": {
    "business_phone": "xxx",
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "standby": {
      "message_echoes": [
        {
          "id": "wamid.HBgNODYxNTAxOTQxOTMwOBUCABEYEjRDNEUyN0Y0NUQ1MjU4QkFBQwA=",
          "timestamp": "1787885377",
          "message": {
            "to": "xxx",
            "recipient": "CN.xxx",
            "type": "text",
            "recipient_type": "individual",
            "biz_opaque_callback_data": "{\"originator\":\"bizai\",\"channel\":\"ent\"}",
            "text": {
              "body": "我们可以为您提供以下几种主要的全球云通讯产品：\n*   *SMS 短信*：适用于发送验证码、通知提醒以及营销短信。\n*   *WhatsApp Business*：支持双向互动、模版消息和自动化客服，非常适合提升用户参与度。\n*   *Viber 和 Zalo*：帮助企业触达特定的区域市场（如东南亚和东欧），实现精准营销。\n这些产品非常适合用户验证、交易通知和全球客户服务。请问您是对哪个具体的通讯频道感兴趣，还是想了解特定国家的接入规则？",
              "preview_url": "true"
            }
          }
        }
      ]
    },
    "wabaId": "xxx"
  }
}
```

### 5.2 互动列表出站消息

```json
{
  "field": "standby",
  "value": {
    "business_phone": "xxx",
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "standby": {
      "message_echoes": [
        {
          "id": "wamid.HBgNODYxNTAxOTQxOTMwOBUCABEYEjdCREY2RkE0RURGQTQ4QkEyRAA=",
          "timestamp": "1787886892",
          "message": {
            "to": "xxx",
            "recipient": "CN.xxx",
            "type": "interactive",
            "recipient_type": "individual",
            "biz_opaque_callback_data": "{\"originator\":\"bizai\",\"channel\":\"ent\"}",
            "interactive": {
              "type": "list",
              "body": {
                "text": "Browse NXCLOUD Communication Solutions"
              },
              "action": {
                "button": "View Options",
                "sections": [
                  {
                    "rows": [
                      {
                        "id": "biz_ai_list_coffee_cat",
                        "title": "Messaging Channels",
                        "description": "SMS, WhatsApp Business, Viber, and Zalo for global outreach."
                      },
                      {
                        "id": "biz_ai_list_pantry_cat",
                        "title": "Cloud Solutions",
                        "description": "One-stop CPaaS and SaaS connectivity for enterprises."
                      },
                      {
                        "id": "biz_ai_list_snack_cat",
                        "title": "Customer Engagement",
                        "description": "Tools for verification, support, and marketing campaigns."
                      }
                    ]
                  }
                ]
              }
            }
          }
        }
      ]
    },
    "wabaId": "xxx"
  }
}
```

## 6. 状态回执

当 Meta Business Agent 或其他发送方发送的消息状态发生变化时，业务系统会收到 `standby.statuses`。常见状态包括 `sent`、`delivered`、`read`。

状态字段：

| 字段名 | 字段类型 | 字段含义 |
| --- | --- | --- |
| id | string | WhatsApp 消息 ID，与 `message_echoes.id` 对应。 |
| status | string | 消息状态，例如 `sent`、`delivered`、`read`。 |
| timestamp | string | 状态发生时间戳，Unix 秒级字符串。 |
| recipient_id | string | 接收方 WhatsApp 用户号码标识。 |
| recipient_user_id | string | 接收方用户 ID。启用用户 ID 能力时可能返回。 |
| biz_opaque_callback_data | string | 发送消息时携带的业务透传数据。 |

### 6.1 sent

```json
{
  "field": "standby",
  "value": {
    "business_phone": "xxx",
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "standby": {
      "contacts": [
        {
          "wa_id": "xxx",
          "user_id": "CN.xxx"
        }
      ],
      "statuses": [
        {
          "id": "wamid.HBgNODYxNTAxOTQxOTMwOBUCABEYEjRDNEUyN0Y0NUQ1MjU4QkFBQwA=",
          "status": "sent",
          "timestamp": "1787885377",
          "recipient_id": "xxx",
          "recipient_user_id": "CN.xxx",
          "biz_opaque_callback_data": "{\"originator\":\"bizai\",\"channel\":\"ent\"}"
        }
      ]
    },
    "wabaId": "xxx"
  }
}
```

### 6.2 delivered

```json
{
  "field": "standby",
  "value": {
    "business_phone": "xxx",
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "standby": {
      "contacts": [
        {
          "wa_id": "xxx",
          "user_id": "CN.xxx"
        }
      ],
      "statuses": [
        {
          "id": "wamid.HBgNODYxNTAxOTQxOTMwOBUCABEYEjRDNEUyN0Y0NUQ1MjU4QkFBQwA=",
          "status": "delivered",
          "timestamp": "1787885378",
          "recipient_id": "xxx",
          "recipient_user_id": "CN.xxx",
          "biz_opaque_callback_data": "{\"originator\":\"bizai\",\"channel\":\"ent\"}"
        }
      ]
    },
    "wabaId": "xxx"
  }
}
```

### 6.3 read

```json
{
  "field": "standby",
  "value": {
    "business_phone": "xxx",
    "messaging_product": "whatsapp",
    "metadata": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "standby": {
      "contacts": [
        {
          "wa_id": "xxx",
          "user_id": "CN.xxx"
        }
      ],
      "statuses": [
        {
          "id": "wamid.HBgNODYxNTAxOTQxOTMwOBUCABEYEjRDNEUyN0Y0NUQ1MjU4QkFBQwA=",
          "status": "read",
          "timestamp": "1787885378",
          "recipient_id": "xxx",
          "recipient_user_id": "CN.xxx",
          "biz_opaque_callback_data": "{\"originator\":\"bizai\",\"channel\":\"ent\"}"
        }
      ]
    },
    "wabaId": "xxx"
  }
}
```

## 7. messaging_handovers 控制权变更回执

当会话控制权发生转移时，失去控制权的一方会收到 `messaging_handovers` Webhook。
该事件用于通知业务系统当前会话已被其他发送方接管，例如业务系统发送消息后从 Meta Business Agent 取得控制权，或人工处理完成后通过 Thread Control 将控制权释放回 Meta Business Agent。

根据入门指南中的会话路由规则：

- Meta Business Agent 持有控制权时，用户消息进入 `standby` 字段。
- 业务系统持有控制权时，用户消息进入 `messages` 字段。
- 控制权变化时，通过 `messaging_handovers` 字段通知失去控制权的一方。

控制权变更字段：

| 字段名 | 字段类型 | 字段含义 |
| --- | --- | --- |
| field | string | Webhook 订阅字段。控制权变更回执固定为 `messaging_handovers`。 |
| value.messaging_product | string | 消息产品类型，WhatsApp 场景为 `whatsapp`。 |
| value.business_phone | string | 商户 WhatsApp 号码。 |
| value.type | string | 控制权变更类型，当前示例为 `control_taken`。 |
| value.control_taken.metadata | string | Thread Control 或接管动作中透传的 metadata 字符串。 |
| value.recipient.display_phone_number | string | 接收方 WhatsApp Business Phone Number 展示号码。 |
| value.recipient.phone_number_id | string | 接收方 WhatsApp Business Phone Number ID。 |
| value.sender.phone_number | string | 触发控制权变更的 WhatsApp 用户号码。 |
| value.wabaId | string | WhatsApp Business Account ID。 |

### 7.1 营销消息触发接管

```json
{
  "field": "messaging_handovers",
  "value": {
    "business_phone": "xxx",
    "control_taken": {
      "metadata": "{\"reason\":\"MARKETING_MESSAGE\"}"
    },
    "messaging_product": "whatsapp",
    "recipient": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "sender": {
      "phone_number": "xxx"
    },
    "type": "control_taken",
    "wabaId": "xxx"
  }
}
```

### 7.2 无活跃控制方时触发接管

```json
{
  "field": "messaging_handovers",
  "value": {
    "business_phone": "xxx",
    "control_taken": {
      "metadata": "{\"reason\":\"NO_ACTIVE_CONTROLLER\"}"
    },
    "messaging_product": "whatsapp",
    "recipient": {
      "display_phone_number": "xxx",
      "phone_number_id": "xxx"
    },
    "sender": {
      "phone_number": "xxx"
    },
    "type": "control_taken",
    "wabaId": "xxx"
  }
}
```

## 8. 接入处理要求

接收端建议按以下规则实现：

- 幂等处理：以 `phone_number_id`、事件类型、`messages.id` / `message_echoes.id` / `statuses.id`、`type`、`sender.phone_number` 组合去重。
- 快速响应：Webhook 接口收到事件后应尽快返回成功响应，复杂处理应进入异步队列。
- 容错解析：`contacts`、`messages`、`message_echoes`、`statuses`、`control_taken` 都应按可选字段处理。
- 会话归档：将用户入站消息、Agent 出站回传、状态回执和控制权变更写入同一会话时间线。
- 控制权校验：只有业务系统是主动处理方时才主动回复用户；standby 事件默认只监听。
- 接管状态更新：收到 `messaging_handovers` 后，应刷新内部会话控制权状态，避免继续按旧状态路由用户消息。
- 透传数据关联：优先用 `biz_opaque_callback_data` 和 `control_taken.metadata` 关联平台内部消息、渠道、来源或业务单据。

## 9. 验收建议

联调时至少覆盖以下场景：

| 场景 | 预期结果 |
| --- | --- |
| Agent 持有控制权，用户发送文本 | 业务系统收到 `standby.messages`，不自动回复。 |
| Agent 发送文本消息 | 业务系统收到 `standby.message_echoes`，可记录消息内容。 |
| Agent 发送互动列表，用户点击选项 | 业务系统先收到 `standby.message_echoes`，后收到 `standby.messages` 中的 `interactive.list_reply`。 |
| Agent 消息送达和已读 | 业务系统收到 `standby.statuses`，并可用 `id` 关联出站消息。 |
| 会话控制权被其他发送方接管 | 失去控制权的一方收到 `messaging_handovers`，并根据 `control_taken.metadata` 更新内部会话状态。 |
| 同一事件重复投递 | 业务系统幂等入库，不重复触发业务动作。 |
