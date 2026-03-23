# RCS 对客 API 文档

## 1. 概述

本文档基于当前项目代码实现整理，面向接入方说明 RCS 对客发送接口与对客回调格式。

- 服务前缀：`/rcs`
- 当前对客发送接口：`POST /rcs/mt`
- 当前对客回调事件：
  - 消息状态回调：`STATUS`
  - 用户动作回调：`ACTION`
  - 上行消息回调：`MESSAGE`
- 当前对客发送能力：
  - 文本消息 `text`
  - 文本交互消息 `text_interactive`
  - 媒体消息 `media`
  - 单卡片消息 `card`
  - 轮播卡片消息 `carousel`

说明：

- 代码中虽然存在 `location` 相关内部枚举与上行回调处理，但当前对客下行发送请求体 `RcsMtReq` 未开放 `location` 下发字段，因此本文档不列为可发送类型。
- 客户身份由网关请求头 `nx-customer-id` 注入，接口鉴权由上游网关统一处理。

## 2. 通用响应格式

所有对客接口统一返回如下结构：

```json
{
  "code": 0,
  "message": "Success",
  "data": {},
  "traceId": "202603231430001234567890"
}
```

字段说明：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| code | Integer | 业务响应码，`0` 表示成功 |
| message | String | 响应说明 |
| data | Object | 业务返回数据，失败时通常为空 |
| traceId | String | 请求链路追踪 ID |

## 3. 发送消息

### 3.1 接口地址

`POST /rcs/mt`

### 3.2 请求体

```json
{
  "cusMessageId": "rcs-demo-001",
  "appkey": "your-appkey",
  "agentCode": "brand_agent_001",
  "phone": "8613800138000",
  "functionType": "text",
  "extData": "custom ext",
  "webhook": "https://example.com/rcs/webhook",
  "text": {
    "content": "hello from rcs"
  }
}
```

### 3.3 请求字段说明

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| cusMessageId | String | 否 | 客户自定义消息 ID，最大 64 字符；不传时平台自动生成 `sysMessageId` |
| appkey | String | 是 | 客户应用标识 |
| agentCode | String | 是 | RCS Agent 编码 |
| phone | String | 是 | 接收方手机号 |
| functionType | String | 是 | 消息类型，见下方支持值 |
| extData | String | 否 | 客户透传扩展字段，当前发送主链路未实际使用 |
| webhook | String | 否 | 本次消息单独指定回调地址；不传则使用应用默认 webhook，最大 256 字符 |
| text | Object | 条件必填 | `functionType=text` 时必填 |
| textInteractive | Object | 条件必填 | `functionType=text_interactive` 时必填 |
| media | Object | 条件必填 | `functionType=media` 时必填 |
| card | Object | 条件必填 | `functionType=card` 时必填 |
| carousel | Object | 条件必填 | `functionType=carousel` 时必填 |

### 3.4 functionType 支持值

| 值 | 说明 |
| --- | --- |
| text | 文本消息 |
| text_interactive | 文本交互消息 |
| media | 媒体消息 |
| card | 单卡片消息 |
| carousel | 轮播卡片消息 |

## 4. 各消息类型说明

### 4.1 文本消息 `text`

请求示例：

```json
{
  "appkey": "your-appkey",
  "agentCode": "brand_agent_001",
  "phone": "8613800138000",
  "functionType": "text",
  "text": {
    "content": "hello from rcs"
  }
}
```

字段说明：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| text.content | String | 是 | 文本内容，最大 2500 字符 |

### 4.2 文本交互消息 `text_interactive`

请求示例：

```json
{
  "appkey": "your-appkey",
  "agentCode": "brand_agent_001",
  "phone": "8613800138000",
  "functionType": "text_interactive",
  "textInteractive": {
    "content": "请选择一个操作",
    "suggestions": [
      {
        "type": "reply",
        "text": "查看详情",
        "postback": "detail"
      },
      {
        "type": "url",
        "text": "打开官网",
        "postback": "open_site",
        "url": "https://example.com"
      }
    ]
  }
}
```

字段说明：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| textInteractive.content | String | 是 | 文本内容，最大 2500 字符 |
| textInteractive.suggestions | Array | 是 | 建议按钮列表，1 到 4 个 |

### 4.3 媒体消息 `media`

请求示例：

```json
{
  "appkey": "your-appkey",
  "agentCode": "brand_agent_001",
  "phone": "8613800138000",
  "functionType": "media",
  "media": {
    "url": "https://example.com/file.jpg",
    "thumbnailUrl": "https://example.com/file-thumb.jpg",
    "suggestions": [
      {
        "type": "reply",
        "text": "继续",
        "postback": "continue"
      }
    ]
  }
}
```

字段说明：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| media.url | String | 是 | 媒体地址 |
| media.thumbnailUrl | String | 否 | 缩略图地址 |
| media.suggestions | Array | 否 | 建议按钮列表，最多 4 个 |

### 4.4 单卡片消息 `card`

请求示例：

```json
{
  "appkey": "your-appkey",
  "agentCode": "brand_agent_001",
  "phone": "8613800138000",
  "functionType": "card",
  "card": {
    "title": "新品推荐",
    "description": "点击查看详情",
    "url": "https://example.com/card.jpg",
    "suggestions": [
      {
        "type": "reply",
        "text": "购买",
        "postback": "buy_now"
      }
    ]
  }
}
```

字段说明：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| card.title | String | 否 | 卡片标题，最大 200 字符 |
| card.description | String | 否 | 卡片描述，最大 2000 字符 |
| card.url | String | 否 | 卡片媒体地址 |
| card.suggestions | Array | 否 | 建议按钮列表，最多 4 个 |

### 4.5 轮播卡片消息 `carousel`

请求示例：

```json
{
  "appkey": "your-appkey",
  "agentCode": "brand_agent_001",
  "phone": "8613800138000",
  "functionType": "carousel",
  "carousel": {
    "cards": [
      {
        "title": "卡片一",
        "description": "描述一",
        "url": "https://example.com/1.jpg",
        "suggestions": [
          {
            "type": "reply",
            "text": "查看1",
            "postback": "view_1"
          }
        ]
      },
      {
        "title": "卡片二",
        "description": "描述二",
        "url": "https://example.com/2.jpg",
        "suggestions": [
          {
            "type": "reply",
            "text": "查看2",
            "postback": "view_2"
          }
        ]
      }
    ]
  }
}
```

字段说明：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| carousel.cards | Array | 是 | 卡片数组，最少 2 个，最多 10 个 |
| carousel.cards[].title | String | 否 | 标题，最大 200 字符 |
| carousel.cards[].description | String | 否 | 描述，最大 2000 字符 |
| carousel.cards[].url | String | 否 | 卡片媒体地址 |
| carousel.cards[].suggestions | Array | 否 | 每张卡片最多 4 个建议按钮 |

## 5. suggestion 说明

当前支持的 suggestion.type：

| type | 说明 | 附加必填字段 |
| --- | --- | --- |
| reply | 快捷回复 | 无额外字段 |
| dial | 拨号 | `phoneNumber` |
| url | 打开链接 | `url` |
| calendar | 添加日历 | `startTime`、`endTime` |
| location | 位置建议 | `latitude`、`longitude` |

公共字段：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | String | 是 | 建议类型 |
| text | String | 是 | 按钮展示文本，最大 25 字符 |
| postback | String | 是 | 用户点击后回调给客户的透传值 |

扩展字段：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| url | String | 条件必填 | `type=url` 时必填，最大 2048 字符 |
| phoneNumber | String | 条件必填 | `type=dial` 时必填，且必须可解析为合法号码 |
| latitude | BigDecimal | 条件必填 | `type=location` 时必填，范围 `-90.0 ~ +90.0` |
| longitude | BigDecimal | 条件必填 | `type=location` 时必填，范围 `-180.0 ~ +180.0` |
| startTime | String | 条件必填 | `type=calendar` 时必填，RFC3339 UTC 时间格式 |
| endTime | String | 条件必填 | `type=calendar` 时必填，RFC3339 UTC 时间格式，且不得早于开始时间 |
| title | String | 否 | 日历标题 |
| description | String | 否 | 日历描述 |

## 6. 发送成功响应

成功示例：

```json
{
  "code": 0,
  "message": "Success",
  "data": {
    "sysMessageId": "rcs-demo-001"
  },
  "traceId": "202603231430001234567890"
}
```

字段说明：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| data.sysMessageId | String | 平台消息 ID；若请求传入 `cusMessageId`，则优先返回该值 |

## 7. 对客回调格式

回调地址来源：

- 本次请求传入 `webhook` 时，优先回调到本次请求指定地址
- 否则回调到应用默认 webhook

当前对客回调事件如下。

### 7.1 消息状态回调 `STATUS`

示例：

```json
{
  "sysMessageId": "rcs-demo-001",
  "eventType": "STATUS",
  "sendTime": "2026-03-23 10:00:00",
  "status": "DELIVERED"
}
```

失败示例：

```json
{
  "sysMessageId": "rcs-demo-001",
  "eventType": "STATUS",
  "sendTime": "2026-03-23 10:00:00",
  "status": "FAILED",
  "code": 190001,
  "description": "Rcs send error"
}
```

字段说明：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| sysMessageId | String | 平台消息 ID |
| eventType | String | 固定为 `STATUS` |
| sendTime | String | 消息发送时间，格式 `yyyy-MM-dd hh:mm:ss` |
| status | String | 状态值：`FAILED`、`DELIVERED`、`READ` |
| code | Integer | 失败时可能返回的错误码 |
| description | String | 失败说明 |

### 7.2 用户动作回调 `ACTION`

示例：

```json
{
  "eventType": "ACTION",
  "sendTime": "2026-03-23 10:00:00",
  "agentCode": "brand_agent_001",
  "phone": "8613800138000",
  "postbackData": "buy_now",
  "postbackText": "立即购买"
}
```

字段说明：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| eventType | String | 固定为 `ACTION` |
| sendTime | String | 回调时间，格式 `yyyy-MM-dd hh:mm:ss` |
| agentCode | String | Agent 编码 |
| phone | String | 终端用户手机号 |
| postbackData | String | 按钮回传数据 |
| postbackText | String | 按钮展示文本 |

说明：

- 按当前代码实现，`ACTION` 回调体中不携带 `sysMessageId`。

### 7.3 上行文本回调 `MESSAGE`

示例：

```json
{
  "sysMessageId": "202603231500001234567890",
  "eventType": "MESSAGE",
  "sendTime": "2026-03-23 10:05:00",
  "messageType": "TEXT",
  "agentCode": "brand_agent_001",
  "phone": "8613800138000",
  "textMessage": "用户回复的文本内容"
}
```

字段说明：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| sysMessageId | String | 平台为该条上行消息生成的消息 ID |
| eventType | String | 固定为 `MESSAGE` |
| sendTime | String | 回调时间，格式 `yyyy-MM-dd hh:mm:ss` |
| messageType | String | 固定为 `TEXT` |
| agentCode | String | Agent 编码 |
| phone | String | 终端用户手机号 |
| textMessage | String | 文本消息内容 |

### 7.4 上行媒体回调 `MESSAGE`

示例：

```json
{
  "sysMessageId": "202603231500001234567891",
  "eventType": "MESSAGE",
  "sendTime": "2026-03-23 10:06:00",
  "messageType": "MEDIA",
  "agentCode": "brand_agent_001",
  "phone": "8613800138000",
  "mediaName": "demo.jpg",
  "mediaType": "image/jpeg",
  "mediaSize": "102400",
  "mediaUrl": "https://example.com/demo.jpg"
}
```

字段说明：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| messageType | String | 固定为 `MEDIA` |
| mediaName | String | 媒体文件名 |
| mediaType | String | 媒体 MIME 类型 |
| mediaSize | String | 文件大小 |
| mediaUrl | String | 媒体下载地址 |

### 7.5 上行位置回调 `MESSAGE`

示例：

```json
{
  "sysMessageId": "202603231500001234567892",
  "eventType": "MESSAGE",
  "sendTime": "2026-03-23 10:07:00",
  "messageType": "LOCATION",
  "agentCode": "brand_agent_001",
  "phone": "8613800138000",
  "latitude": "31.2304",
  "longitude": "121.4737"
}
```

字段说明：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| messageType | String | 固定为 `LOCATION` |
| latitude | String | 纬度 |
| longitude | String | 经度 |

说明：

- 当前 `sysConversationId` 字段在模型中已预留，但现有代码回调未赋值，通常不会出现在回调体中。

## 8. 常见错误码

以下错误码与当前 RCS 代码实现直接相关：

| code | message | 说明 |
| --- | --- | --- |
| 0 | Success | 请求成功 |
| -1 | Failure | 通用失败 |
| 9000 | Request parameter error | 参数校验失败 |
| 9002 | Phone number ({0}) error | 手机号格式错误 |
| 9003 | Customer APP does not exist / Status is unavailable | appkey 不存在或应用不可用 |
| 9004 | Customer APP does not have quotation | 客户报价缺失 |
| 19001 | Agent does not exist / Status is not approved / Agent unbind app | Agent 不存在、未审核通过或未绑定应用 |
| 19002 | Agent config missing router | Agent 缺少路由配置 |
| 19003 | Handle message type error | 消息类型处理异常 |
| 19104 | Suggestion type not support | suggestion.type 不支持 |
| 19105 | MessageData parse error | 消息体解析失败 |
| 190001 | Rcs send error{0} | 供应商发送失败 |
| 190002 | Rcs vendor send timeout | 供应商发送超时 |

## 9. 对接建议

- `cusMessageId` 建议传业务侧唯一值，便于和平台 `sysMessageId` 做双向关联。
- 客户侧 webhook 建议实现幂等处理，尤其是 `STATUS` 回调。
- `suggestion.postback` 建议传稳定业务键，而不是展示文案。
- 回调地址建议使用 HTTPS，并记录平台返回的 `traceId` 便于排查。

## 10. 代码依据

本文档主要依据以下实现整理：

- [RcsApiController.java](/Users/k/IdeaProjects/api/api-client/src/main/java/com/nxcloud/api/client/rcs/controller/RcsApiController.java)
- [RcsMtReq.java](/Users/k/IdeaProjects/api/api-client/src/main/java/com/nxcloud/api/client/rcs/dto/mt/RcsMtReq.java)
- [RcsMtResp.java](/Users/k/IdeaProjects/api/api-client/src/main/java/com/nxcloud/api/client/rcs/dto/mt/RcsMtResp.java)
- [RcsApiServiceImpl.java](/Users/k/IdeaProjects/api/api-client/src/main/java/com/nxcloud/api/client/rcs/service/impl/RcsApiServiceImpl.java)
- [RcsCustomerCallbackReq.java](/Users/k/IdeaProjects/api/api-common/src/main/java/com/nxcloud/api/common/pojo/req/rcs/RcsCustomerCallbackReq.java)
- [AbstractRcsMessageHandler.java](/Users/k/IdeaProjects/api/api-client/src/main/java/com/nxcloud/api/client/rcs/handler/mt/AbstractRcsMessageHandler.java)
- [RcsCommonServiceImpl.java](/Users/k/IdeaProjects/api/api-common/src/main/java/com/nxcloud/api/common/service/rcs/RcsCommonServiceImpl.java)
