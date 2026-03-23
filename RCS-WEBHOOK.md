对提供的webhook地址，进行RCS业务相关的推送信息.
当前支持的 webhook 事件有：
- 消息状态回调：`STATUS`
- 用户动作回调：`ACTION`
- 上行消息回调：`MESSAGE`

请求方式
* URL：webhook_url
* Method：POST
* Content-Type：application/json

验签说明
对于客户应用配置了回执加签算法，所有的回执请求服务端都会进行加签处理，客户端可自行对回执请求进行验签处理，验签算法请参照[签名算法](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A#yFiqL)


### 状态事件
| 字段 | 类型 | 说明 |
| --- | --- | --- |
| sysMessageId | String | 平台消息 ID |
| eventType | String | 固定为 `STATUS` |
| sendTime | String | 原消息发送时间，格式 `yyyy-MM-dd hh:mm:ss` |
| status | String | 状态值，当前支持 `FAILED`、`DELIVERED`、`READ` |
| code | Integer | 失败时的错误码，成功时通常为空 |
| description | String | 失败描述，成功时通常为空 |

| status | 说明 |
| --- | --- |
| FAILED | 消息发送失败 |
| DELIVERED | 消息已送达 |
| READ | 消息已读 |

### 用户触发事件

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| eventType | String | 固定为 `ACTION` |
| sendTime | String | 回调时间，格式 `yyyy-MM-dd hh:mm:ss` |
| agentCode | String | Agent 编码 |
| phone | String | 终端用户手机号 |
| postbackData | String | 按钮回传数据 |
| postbackText | String | 按钮展示文本 |


### 上行消息事件
适用场景：

- 用户主动给 RCS Agent 发送上行消息
- 当前支持三种上行消息类型：
  - 文本消息 `TEXT`
  - 媒体消息 `MEDIA`
  - 位置消息 `LOCATION`

#### 文本上行回调

字段说明：
| 字段 | 类型 | 说明 |
| --- | --- | --- |
| sysMessageId | String | 平台为该条上行消息生成的消息 ID |
| eventType | String | 固定为 `MESSAGE` |
| sendTime | String | 回调时间，格式 `yyyy-MM-dd hh:mm:ss` |
| messageType | String | 固定为 `TEXT` |
| agentCode | String | Agent 编码 |
| phone | String | 终端用户手机号 |
| textMessage | String | 文本内容 |

#### 2.3.2 媒体上行回调
字段说明：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| sysMessageId | String | 平台上行消息 ID |
| eventType | String | 固定为 `MESSAGE` |
| sendTime | String | 回调时间，格式 `yyyy-MM-dd hh:mm:ss` |
| messageType | String | 固定为 `MEDIA` |
| agentCode | String | Agent 编码 |
| phone | String | 终端用户手机号 |
| mediaName | String | 媒体文件名 |
| mediaType | String | 媒体 MIME 类型 |
| mediaSize | String | 文件大小 |
| mediaUrl | String | 媒体地址 |

#### 位置上行回调
字段说明：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| sysMessageId | String | 平台上行消息 ID |
| eventType | String | 固定为 `MESSAGE` |
| sendTime | String | 回调时间，格式 `yyyy-MM-dd hh:mm:ss` |
| messageType | String | 固定为 `LOCATION` |
| agentCode | String | Agent 编码 |
| phone | String | 终端用户手机号 |
| latitude | String | 纬度 |
| longitude | String | 经度 |




## 2. Webhook 回调格式

### 2.1 消息状态回调

适用场景：

- 下行消息发送失败
- 下行消息送达
- 下行消息已读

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
| sendTime | String | 原消息发送时间，格式 `yyyy-MM-dd hh:mm:ss` |
| status | String | 状态值，当前支持 `FAILED`、`DELIVERED`、`READ` |
| code | Integer | 失败时的错误码，成功时通常为空 |
| description | String | 失败描述，成功时通常为空 |

状态说明：

| status | 说明 |
| --- | --- |
| FAILED | 消息发送失败 |
| DELIVERED | 消息已送达 |
| READ | 消息已读 |

补充说明：

- 当前状态流转按代码限制为：
  - 空状态 -> `FAILED / DELIVERED / READ`
  - `DELIVERED -> READ`
- 重复状态回调和非法状态回调会被忽略

### 2.2 用户动作回调

适用场景：

- 用户点击建议按钮
- 用户触发 postback 动作

示例：

```json
{
  "eventType": "ACTION",
  "sendTime": "2026-03-23 10:05:00",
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

补充说明：

- 按当前代码实现，`ACTION` webhook 不包含 `sysMessageId`
- `ACTION` webhook 是根据供应商动作事件适配后生成的标准回调体

### 2.3 上行消息回调

适用场景：

- 用户主动给 RCS Agent 发送上行消息
- 当前支持三种上行消息类型：
  - 文本消息 `TEXT`
  - 媒体消息 `MEDIA`
  - 位置消息 `LOCATION`

#### 2.3.1 文本上行回调

```json
{
  "sysMessageId": "202603231500001234567890",
  "eventType": "MESSAGE",
  "sendTime": "2026-03-23 10:06:00",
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
| textMessage | String | 文本内容 |

#### 2.3.2 媒体上行回调

```json
{
  "sysMessageId": "202603231500001234567891",
  "eventType": "MESSAGE",
  "sendTime": "2026-03-23 10:07:00",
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
| sysMessageId | String | 平台上行消息 ID |
| eventType | String | 固定为 `MESSAGE` |
| sendTime | String | 回调时间，格式 `yyyy-MM-dd hh:mm:ss` |
| messageType | String | 固定为 `MEDIA` |
| agentCode | String | Agent 编码 |
| phone | String | 终端用户手机号 |
| mediaName | String | 媒体文件名 |
| mediaType | String | 媒体 MIME 类型 |
| mediaSize | String | 文件大小 |
| mediaUrl | String | 媒体地址 |

#### 2.3.3 位置上行回调

```json
{
  "sysMessageId": "202603231500001234567892",
  "eventType": "MESSAGE",
  "sendTime": "2026-03-23 10:08:00",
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
| sysMessageId | String | 平台上行消息 ID |
| eventType | String | 固定为 `MESSAGE` |
| sendTime | String | 回调时间，格式 `yyyy-MM-dd hh:mm:ss` |
| messageType | String | 固定为 `LOCATION` |
| agentCode | String | Agent 编码 |
| phone | String | 终端用户手机号 |
| latitude | String | 纬度 |
| longitude | String | 经度 |

补充说明：

- `sysConversationId` 字段在回调模型中有预留，但当前 webhook 生成逻辑未赋值，通常不会返回

## 3. 客户侧返回要求

当前平台 webhook 推送逻辑不依赖客户侧特定业务字段回包，但建议客户侧接口：

- 返回 HTTP `200`
- 保证接口可重入
- 不要依赖平台只推送一次

建议返回示例：

```json
{
  "code": 0,
  "message": "ok"
}
```

## 4. 幂等与重试建议

- `STATUS` 回调建议以 `sysMessageId + status` 做幂等
- `ACTION` 回调建议以 `phone + postbackData + sendTime` 或客户自定义业务键做幂等
- `MESSAGE` 回调建议以 `sysMessageId` 做幂等
- 客户 webhook 不应因为重复回调报错

## 5. 字段总览

### 5.1 公共字段

| 字段 | 出现事件 | 说明 |
| --- | --- | --- |
| eventType | STATUS / ACTION / MESSAGE | 事件类型 |
| sendTime | STATUS / ACTION / MESSAGE | 时间字段，格式 `yyyy-MM-dd hh:mm:ss` |
| agentCode | ACTION / MESSAGE | Agent 编码 |
| phone | ACTION / MESSAGE | 用户手机号 |
| sysMessageId | STATUS / MESSAGE | 平台消息 ID |

### 5.2 STATUS 专属字段

| 字段 | 说明 |
| --- | --- |
| status | 状态值 |
| code | 失败码 |
| description | 失败描述 |

### 5.3 ACTION 专属字段

| 字段 | 说明 |
| --- | --- |
| postbackData | 回传数据 |
| postbackText | 展示文案 |

### 5.4 MESSAGE 专属字段

| 字段 | 说明 |
| --- | --- |
| messageType | 上行消息类型 |
| textMessage | 文本消息内容 |
| mediaName | 媒体文件名 |
| mediaType | 媒体类型 |
| mediaSize | 文件大小 |
| mediaUrl | 媒体地址 |
| latitude | 纬度 |
| longitude | 经度 |

## 6. 代码依据

本文档根据以下代码实现整理：

- [RcsCustomerCallbackReq.java](/Users/k/IdeaProjects/api/api-common/src/main/java/com/nxcloud/api/common/pojo/req/rcs/RcsCustomerCallbackReq.java)
- [RcsCommonServiceImpl.java](/Users/k/IdeaProjects/api/api-common/src/main/java/com/nxcloud/api/common/service/rcs/RcsCommonServiceImpl.java)
- [RcsDrStatusEventHandler.java](/Users/k/IdeaProjects/api/api-client/src/main/java/com/nxcloud/api/client/rcs/handler/callback/event/RcsDrStatusEventHandler.java)
- [RcsActionEventHandler.java](/Users/k/IdeaProjects/api/api-client/src/main/java/com/nxcloud/api/client/rcs/handler/callback/event/RcsActionEventHandler.java)
- [RcsMessageEventHandler.java](/Users/k/IdeaProjects/api/api-client/src/main/java/com/nxcloud/api/client/rcs/handler/callback/event/RcsMessageEventHandler.java)
- [AbstractRcsMoMessageHandler.java](/Users/k/IdeaProjects/api/api-client/src/main/java/com/nxcloud/api/client/rcs/handler/callback/webhook/AbstractRcsMoMessageHandler.java)
- [RcsTextMoMessageHandler.java](/Users/k/IdeaProjects/api/api-client/src/main/java/com/nxcloud/api/client/rcs/handler/callback/webhook/RcsTextMoMessageHandler.java)
- [RcsMediaMoMessageHandler.java](/Users/k/IdeaProjects/api/api-client/src/main/java/com/nxcloud/api/client/rcs/handler/callback/webhook/RcsMediaMoMessageHandler.java)
- [RcsLocationMoMessageHandler.java](/Users/k/IdeaProjects/api/api-client/src/main/java/com/nxcloud/api/client/rcs/handler/callback/webhook/RcsLocationMoMessageHandler.java)

## 7. 说明

你提供的参考页面是 [WhatsApp-API-webhook](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-webhook)。我这边无法拿到该页面正文，所以本文档是按你项目内现有 WhatsApp webhook 文档结构和当前 RCS 实现共同整理的，字段内容完全以代码为准。
