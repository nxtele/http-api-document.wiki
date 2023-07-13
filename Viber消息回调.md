# 消息回调服务
对提供的webhook地址，进行Viber业务相关的推送信息（目前支持推送[消息回执](#消息回执)，[消息回复](#消息回复)）

## 消息回执
下发Viber消息后，对消息状态进行回执推送
- URL：`dr_webhook`
- Method：`POST`
- Content-Type：`application/json`

### 回执参数
body参数：

参数名 | 类型 | 说明
-- | -- | --
status | String | 回执状态（[failed](#消息发送失败)，[delivered](#消息已送达)，[seen](#消息已读)，[expired](#消息过期)）
requestId | String | 消息发送请求标识
code | Number | 状态码（[状态码列表](#状态码列表)）
message | String | 状态码信息
sendTime | String | 发送时间

#### 状态码说明


## 消息回复
终端用户回应客户下发消息，对终端用户回复消息内容进行推送（目前只支持用户对下发消息回复）
- URL：`message_webhook`
- Method：`POST`
- Content-Type：`application/json`

### 回复参数
body参数：

参数名 | 类型 | 说明
-- | -- | --
statuses | array[status JsonObject] | 结果编码
business_phone | String | 商户电话
messaging_product | String | 消息类型，固定值”whatsapp“
