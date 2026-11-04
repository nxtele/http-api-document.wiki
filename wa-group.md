# WhatsApp 群组管理 API 对接文档

WhatsApp 群组（Groups）管理
WhatsApp 群组能力用于通过创建和管理小规模群聊，并向已创建的群组发送消息。群组采用邀请制，用户通过邀请链接加入群组后，业务号码才可以向该群组发送消息。

## 适用条件

- 业务号码必须接入 WhatsApp mt API。
- 业务号码需具备 Official Business Account（OBA）资格。
- 群组能力需要订阅对应的 Groups Webhook 事件。

## 限制

- 每个群组最多 8 名参与者，业务号码本身不占用 1 个参与者名额。
- 可创建的群组数量上限：每个企业电话号码可创建 10,000 个
- 不支持通过 API 直接添加成员，只能生成邀请链接并由用户主动加入。
- 不支持群组语音或视频通话。
- 不支持阅后即焚消息、查看一次媒体、隐藏成员列表。
- 不支持编辑或删除已发送到群组的消息。
- 群组消息按 WhatsApp 消息计费规则计费，不单独设置群组报价计费。

## webhook事件
群组相关事件需要单独订阅。常见事件如下：

| 事件名                      | 说明 |
| --------------------------- | ---- |
| group_lifecycle_update      | 群组创建或删除结果 |
| group_participants_update   | 群组成员加入、离开或被移除 |
| group_settings_update       | 群组设置变更 |
| group_status_update         | 群组状态变更|

## 1. 鉴权机制

鉴权规则请参考地址：[API接口调用约定](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A)

### 1.1 Header 参数

| 参数名 | 类型 | 必选 | 示例值 | 说明 |
| --- | --- | --- | --- | --- |
| `accessKey` | String | 是 | `fme2na3kdi3ki` | 用户身份标识 |
| `ts` | String | 是 | `1655710885431` | 当前请求时间戳，毫秒；服务端允许最大误差 60 秒 |
| `bizType` | String | 是 | `2` | WhatsApp 业务类型，固定值 `2` |
| `action` | String | 是 | `mt` | WhatsApp 通用业务操作名；当前群组接口使用 `mt` |
| `sign` | String | 是 | `6e9506557d1f289501d333ee2c365826` | API 入参签名 |
| `algorithm` | String | 否 | `md5` | 签名算法；不传默认 `md5`，也支持 `sha256` |

### 1.2 公共 Body 参数

除 `updateGroupPhoto` 使用 `multipart/form-data` 外，其余接口 body 都必须包含以下公共参数。

| 参数名 | 类型 | 必选 | 示例值 | 说明 |
| --- | --- | --- | --- | --- |
| `appkey` | String | 是 | `xxx` | 应用 appkey |
| `business_phone` | String | 是 | `8613800000000` | 商户 WhatsApp 号码，需带国码 |
| `messaging_product` | String | 是 | `whatsapp` | 固定值 `whatsapp` |

### 1.3 签名说明

签名原文按以下顺序拼接：

```text
accessKey={accessKey}&action={action}&bizType={bizType}&ts={ts}&body={请求体JSON字符串}&accessSecret={accessSecret}
```

如果是 `multipart/form-data`，签名原文不拼接 `body`：

```text
accessKey={accessKey}&action={action}&bizType={bizType}&ts={ts}&accessSecret={accessSecret}
```

## 2. 通用响应格式

接口成功调用时，通常返回：

```json
{
  "code": 0,
  "message": "Success",
  "traceId": "xxx",
  "data": {}
}
```

字段说明：

| 参数 | 说明 |
| --- | --- |
| `code` | 状态码，`0` 表示 gateway/backend 请求已成功处理 |
| `message` | 响应消息 |
| `traceId` | 链路 ID，便于问题排查 |
| `data` | 返回数据 |

注意：

1. `code == 0` 不一定表示 业务处理成功。
2. 若 `data.error`、`data.errors`、`data.failed_join_requests` 等字段非空，需要按业务失败处理。

## 3. 接口列表

| 功能 | URL | Content-Type |
| --- | --- | --- |
| 创建群组 | `/api/wa/group/createGroup` | `application/json` |
| 获取群组加入申请 | `/api/wa/group/getJoinRequests` | `application/json` |
| 批准群组加入申请 | `/api/wa/group/approveJoinRequests` | `application/json` |
| 拒绝群组加入申请 | `/api/wa/group/rejectJoinRequests` | `application/json` |
| 获取群组邀请链接 | `/api/wa/group/getInviteLink` | `application/json` |
| 重置群组邀请链接 | `/api/wa/group/resetInviteLink` | `application/json` |
| 删除群组 | `/api/wa/group/deleteGroup` | `application/json` |
| 移除群组成员 | `/api/wa/group/removeParticipants` | `application/json` |
| 获取群组信息 | `/api/wa/group/getGroupInfo` | `application/json` |
| 获取活跃群组列表 | `/api/wa/group/getActiveGroups` | `application/json` |
| 更新群组设置 | `/api/wa/group/updateGroupSettings` | `application/json` |
| 更新群组头像 | `/api/wa/group/updateGroupPhoto` | `multipart/form-data` |
| 置顶/取消置顶群组消息 | `/api/wa/group/pin` | `application/json` |

## 4. 创建群组

创建新群组，并生成群组邀请链接。
开启的群组是仅受邀的,这意味着潜在群组成员最终掌控他们是否想加入群组。
创建群组时，会生成一个唯一的邀请链接，您可以将该链接分享给潜在的群组互动者。此链接包括小组的信息,用户可以在知情的情况下决定是否要加入小组。
用户加入群组后将触发 Webhook，表明您现在可以向群组发送消息。
并触发group_lifecycle_update webhook回执

- URL：`https://api2.nxcloud.com/api/wa/group/createGroup`
- Method：`POST`
- Content-Type：`application/json`

### Body 参数

| 参数名 | 类型 | 必选 | 示例值 | 说明 |
| --- | --- | --- | --- | --- |
| `appkey` | String | 是 | `xxx` | 应用 appkey |
| `business_phone` | String | 是 | `8613800000000` | 商户 WhatsApp 号码 |
| `messaging_product` | String | 是 | `whatsapp` | 固定值 |
| `subject` | String | 是 | `New Purchase Inquiry` | 群组主题，最大 128 字符，会 trim 空白 |
| `description` | String | 否 | `Group description` | 群组描述，最大 2048 字符 |
| `join_approval_mode` | String | 否 | `auto_approve` | 加群审批模式：`auto_approve` 自动批准；`approval_required` 需要审批；不传默认自动批准 |

### 请求示例

```json
{
  "appkey": "xxx",
  "business_phone": "8613800000000",
  "messaging_product": "whatsapp",
  "subject": "New Purchase Inquiry",
  "description": "Group description",
  "join_approval_mode": "auto_approve"
}
```

### 响应结果

| 参数名  | 类型   | 示例值  | 说明 |
| ------- | ------ | ------- | ---- |
| code    | Integer | 0       |      |
| message | String | Success |      |
| data    | Object |         |      |

#### data Object

| 参数名  | 类型          | 示例值 | 说明           |
| ------- | ------------- | ------ | -------------- |
| messaging_product | String |   whatsapp     | 固定值whatsapp |
| request_id | String |   F64D8A6CBAD17268A68982D831E6DC9F     | 本次创建群组的请求id,最终可通过该值和group_lifecycle_update webhook 关联对应，群的创建结果回执 |

### 响应 data 示例

```json
{
    "traceId": "e0b6c98ca08241b0b00c272d7cb89690",
    "code": 0,
    "data": {
        "messaging_product": "whatsapp",
        "request_id": "F64D8A6CBAD17268A68982D831E6DC9F"
    },
    "message": "Success"
}
```

## 5. 获取群组加入申请

获取启用了加入审批的群组待审批申请列表。

- URL：`https://api2.nxcloud.com/api/wa/group/getJoinRequests`
- Method：`POST`
- Content-Type：`application/json`

### Body 参数

| 参数名 | 类型 | 必选 | 示例值 | 说明 |
| --- | --- | --- | --- | --- |
| `appkey` | String | 是 | `xxx` | 应用 appkey |
| `business_phone` | String | 是 | `8613800000000` | 商户 WhatsApp 号码 |
| `messaging_product` | String | 是 | `whatsapp` | 固定值 |
| `group_id` | String | 是 | `Y2FwaV9ncm91c...` | 群组 ID |
| `limit` | Integer | 否 | `25` | 分页条数 |
| `before` | String | 否 | `cursor` | 前一页游标 |
| `after` | String | 否 | `cursor` | 后一页游标 |

### 请求示例

```json
{
  "appkey": "xxx",
  "business_phone": "8613800000000",
  "messaging_product": "whatsapp",
  "group_id": "Y2FwaV9ncm91c..."
}
```

### 响应结果

| 参数名  | 类型   | 示例值  | 说明 |
| ------- | ------ | ------- | ---- |
| code    | Integer | 0       |      |
| message | String | Success |      |
| data    | Object |         |      |

#### data Object

| 参数名  | 类型          | 示例值 | 说明           |
| ------- | ------------- | ------ | -------------- |
| data | Array[Object] |        | 待处理的申请对象 |
| paging | Object |        | 分页游标 |

#### data Array[Object]
| 参数名                | 类型          | 示例值 | 说明          |
|--------------------| ------------- | ------ |-------------|
| creation_timestamp | Long |        | 请求申请加入的创建时间 |
| wa_id              | String |        | 用户的手机号      |
| user_id            | String |        | 用户的匿名化id    |
| join_request_id    | String |        | 加入群聊的请求id   |
| username           | String |        | 用户的username |

#### paging Object
| 参数名  | 类型          | 示例值 | 说明           |
| ------- | ------------- | ------ | -------------- |
| cursors | Object |        | 游标对象数据 |
| next | String |        | next 不为空可向后翻页 |
| previous | String |        | previous不为空可向前翻页 |


#### cursors Object
| 参数名  | 类型          | 示例值 | 说明           |
| ------- | ------------- | ------ | -------------- |
| before | String |        | 游标值(上一页) |
| after | String |        |  游标值(下一页) |

### 响应 data 示例

```json
{
    "traceId": "1769b7adbe4b45c19ab299f43e7de80a",
    "code": 0,
    "data": {
        "data": [
            {
                "creation_timestamp": 1787106653,
                "wa_id": "86133xxx",
                "user_id": "CN.736657536200390",
                "join_request_id": "OjEyMDM2MzQxMDE1NDYzMDAyNQZDZD",
                "username": "OopsMy"
            }
        ],
        "paging": {
            "cursors": {
                "before": "eyJvZAmZAzZAXQiOjAsInZAlcnNpb25JZACI6IjE3ODcxMDU3MTkzOTY5MTE5MjMifQZDZD",
                "after": "eyJvZAmZAzZAXQiOjAsInZAlcnNpb25JZACI6IjE3ODcxMDU3MTkzOTY5MTE5MjMifQZDZD"
            }
        }
    },
    "message": "Success"
}
```

## 6. 批准群组加入申请

- URL：`https://api2.nxcloud.com/api/wa/group/approveJoinRequests`
- Method：`POST`
- Content-Type：`application/json`

### Body 参数

| 参数名 | 类型 | 必选 | 示例值 | 说明 |
| --- | --- | --- | --- | --- |
| `appkey` | String | 是 | `xxx` | 应用 appkey |
| `business_phone` | String | 是 | `8613800000000` | 商户 WhatsApp 号码 |
| `messaging_product` | String | 是 | `whatsapp` | 固定值 |
| `group_id` | String | 是 | `Y2FwaV9ncm91c...` | 群组 ID |
| `join_requests` | Array<String> | 是 | `["OjEyMDM2MzQxMDE1NDYzMDAyNQZDZD"]` | 待批准的加入申请 ID，支持批量 |

### 请求示例

```json
{
  "appkey": "xxx",
  "business_phone": "8613800000000",
  "messaging_product": "whatsapp",
  "group_id": "Y2FwaV9ncm91c...",
  "join_requests": [
    "OjEyMDM2MzQxMDE1NDYzMDAyNQZDZD"
  ]
}
```

### 响应结果

| 参数名  | 类型   | 示例值  | 说明 |
| ------- | ------ | ------- | ---- |
| code    | Integer | 0       |      |
| message | String | Success |      |
| data    | Object |         |      |

#### data Object

| 参数名  | 类型          | 示例值 | 说明           |
| ------- | ------------- | ------ | -------------- |
| approved_join_requests | Array[String] |        | 申请处理通过的请求对象 |
| failed_join_requests | Array[Object] |        | 申请处理失败的请求对象 |
| error | Object |        | 错误细节 |

#### failed_join_requests Object
| 参数名  | 类型          | 示例值 | 说明           |
| ------- | ------------- | ------ | -------------- |
| join_request_id | String |        | 处理失败的加入申请 ID |
| error | Object |        | 错误细节 |

#### error Object

| 参数名  | 类型          | 示例值 | 说明           |
| ------- | ------------- | ------ | -------------- |
| code | Integer |        | 错误码 |
| message | String |        | 错误原因 |
| error_data | Object |        | 错误具体原因对象 |

#### error_data Object

| 参数名  | 类型          | 示例值 | 说明           |
| ------- | ------------- | ------ | -------------- |
| details | String |        | 错误原因细节 |


### 响应 data 示例【成功】
```json
{
    "traceId": "f32365fae33445ce93a868a3f73b8fe8",
    "code": 0,
    "data": {
        "approved_join_requests": [
            "OjEyMDM2MzQxMDE1NDYzMDAyNQZDZD"
        ]
    },
    "message": "Success"
}
```

### 响应 data 示例【失败】

```json
{
    "traceId": "f32365fae33445ce93a868a3f73b8fe8",
    "code": 400,
    "data": {
        "error": {
            "code": 100.0,
            "message": "(#100) Invalid parameter",
            "type": "OAuthException",
            "fbtrace_id": "Atjb_axXaWK4Ks5z9zhGGf7",
            "error_data": {
                "messaging_product": "whatsapp",
                "details": "Invalid PhoneNumber for waAccountId:  and domain: s.whatsapp.net"
            }
        }
    },
    "message": "Request POST url is failed"
}
```

## 7. 拒绝群组加入申请

- URL：`https://api2.nxcloud.com/api/wa/group/rejectJoinRequests`
- Method：`POST`
- Content-Type：`application/json`

### Body 参数

| 参数名 | 类型 | 必选 | 示例值 | 说明 |
| --- | --- | --- | --- | --- |
| `appkey` | String | 是 | `xxx` | 应用 appkey |
| `business_phone` | String | 是 | `8613800000000` | 商户 WhatsApp 号码 |
| `messaging_product` | String | 是 | `whatsapp` | 固定值 |
| `group_id` | String | 是 | `Y2FwaV9ncm91c...` | 群组 ID |
| `join_requests` | Array<String> | 是 | `["OjEyMDM2MzQxMDE1NDYzMDAyNQZDZD"]` | 待拒绝的加入申请 ID，支持批量 |

### 请求示例

```json
{
  "appkey": "xxx",
  "business_phone": "8613800000000",
  "messaging_product": "whatsapp",
  "group_id": "Y2FwaV9ncm91c...",
  "join_requests": [
    "OjEyMDM2MzQxMDE1NDYzMDAyNQZDZD"
  ]
}
```

### 响应结果

| 参数名  | 类型   | 示例值  | 说明 |
| ------- | ------ | ------- | ---- |
| code    | Integer | 0       |      |
| message | String | Success |      |
| data    | Object |         |      |

#### data Object

| 参数名  | 类型          | 示例值 | 说明           |
| ------- | ------------- | ------ | -------------- |
| rejected_join_requests | Array[String] |        | 已拒绝的申请 ID 列表 |
| failed_join_requests | Array[Object] |        | 申请处理失败的请求对象 |
| error | Object |        | 错误细节 |

#### failed_join_requests Object
| 参数名  | 类型          | 示例值 | 说明           |
| ------- | ------------- | ------ | -------------- |
| join_request_id | String |        | 处理失败的加入申请 ID |
| error | Object |        | 错误细节 |

#### error Object

| 参数名  | 类型          | 示例值 | 说明           |
| ------- | ------------- | ------ | -------------- |
| code | Integer |        | 错误码 |
| message | String |        | 错误原因 |
| error_data | Object |        | 错误具体原因对象 |

#### error_data Object

| 参数名  | 类型          | 示例值 | 说明           |
| ------- | ------------- | ------ | -------------- |
| details | String |        | 错误原因细节 |


### 响应 data 示例【成功】
```json
{
    "traceId": "f32365fae33445ce93a868a3f73b8fe8",
    "code": 0,
    "data": {
        "rejected_join_requests": [
            "OjEyMDM2MzQxMDE1NDYzMDAyNQZDZD"
        ]
    },
    "message": "Success"
}
```

### 响应 data 示例【失败】

```json
{
    "traceId": "f32365fae33445ce93a868a3f73b8fe8",
    "code": 400,
    "data": {
        "error": {
            "code": 100.0,
            "message": "(#100) Invalid parameter",
            "type": "OAuthException",
            "fbtrace_id": "Atjb_axXaWK4Ks5z9zhGGf7",
            "error_data": {
                "messaging_product": "whatsapp",
                "details": "Invalid PhoneNumber for waAccountId:  and domain: s.whatsapp.net"
            }
        }
    },
    "message": "Request POST url is failed"
}
```

## 8. 获取群组邀请链接
创建群组时，会自动生成群组邀请链接。请使用这个端点获取

- URL：`https://api2.nxcloud.com/api/wa/group/getInviteLink`
- Method：`POST`
- Content-Type：`application/json`

### Body 参数

| 参数名 | 类型 | 必选 | 示例值 | 说明 |
| --- | --- | --- | --- | --- |
| `appkey` | String | 是 | `xxx` | 应用 appkey |
| `business_phone` | String | 是 | `8613800000000` | 商户 WhatsApp 号码 |
| `messaging_product` | String | 是 | `whatsapp` | 固定值 |
| `group_id` | String | 是 | `Y2FwaV9ncm91c...` | 群组 ID |

### 请求示例

```json
{
  "appkey": "xxx",
  "business_phone": "8613800000000",
  "messaging_product": "whatsapp",
  "group_id": "Y2FwaV9ncm91c..."
}
```

### 响应结果

| 参数名  | 类型   | 示例值  | 说明 |
| ------- | ------ | ------- | ---- |
| code    | Integer | 0       |      |
| message | String | Success |      |
| data    | Object |         |      |

#### data Object

| 参数名  | 类型          | 示例值 | 说明           |
| ------- | ------------- | ------ | -------------- |
| messaging_product | String |        | 固定值 |
| invite_link | String |        | 群组邀请链接，nvite_link 总是以 https://chat.whatsapp.com/ 前缀开头。唯一可变的部分是 <LINK_ID> |

### 响应 data 示例

```json
{
    "traceId": "4527ad54c82346f4a9b058a8bb44e6e5",
    "code": 0,
    "data": {
        "messaging_product": "whatsapp",
        "invite_link": "https://chat.whatsapp.com/LW2gTR9FLwLDXxxx"
    },
    "message": "Success"
}
```

## 9. 重置群组邀请链接

重置邀请链接后，之前的所有邀请链接都将失效。

- URL：`https://api2.nxcloud.com/api/wa/group/resetInviteLink`
- Method：`POST`
- Content-Type：`application/json`

### Body 参数

| 参数名 | 类型 | 必选 | 示例值 | 说明 |
| --- | --- | --- | --- | --- |
| `appkey` | String | 是 | `xxx` | 应用 appkey |
| `business_phone` | String | 是 | `8613800000000` | 商户 WhatsApp 号码 |
| `messaging_product` | String | 是 | `whatsapp` | 固定值 |
| `group_id` | String | 是 | `Y2FwaV9ncm91c...` | 群组 ID |

### 请求示例

```json
{
  "appkey": "xxx",
  "business_phone": "8613800000000",
  "messaging_product": "whatsapp",
  "group_id": "Y2FwaV9ncm91c..."
}
```

### 响应结果

| 参数名  | 类型   | 示例值  | 说明 |
| ------- | ------ | ------- | ---- |
| code    | Integer | 0       |      |
| message | String | Success |      |
| data    | Object |         |      |

#### data Object

| 参数名  | 类型          | 示例值 | 说明           |
| ------- | ------------- | ------ | -------------- |
| messaging_product | String |        | 固定值 |
| invite_link | String |        | 群组邀请链接，nvite_link 总是以 https://chat.whatsapp.com/ 前缀开头。唯一可变的部分是 <LINK_ID> |

### 响应 data 示例

```json
{
    "traceId": "4527ad54c82346f4a9b058a8bb44e6e5",
    "code": 0,
    "data": {
        "messaging_product": "whatsapp",
        "invite_link": "https://chat.whatsapp.com/LW2gxxxFLwLDXxxx"
    },
    "message": "Success"
}
```

## 10. 删除群组

删除群组并移除所有成员，包括商户自身。

- URL：`https://api2.nxcloud.com/api/wa/group/deleteGroup`
- Method：`POST`
- Content-Type：`application/json`

### Body 参数

| 参数名 | 类型 | 必选 | 示例值 | 说明 |
| --- | --- | --- | --- | --- |
| `appkey` | String | 是 | `xxx` | 应用 appkey |
| `business_phone` | String | 是 | `8613800000000` | 商户 WhatsApp 号码 |
| `messaging_product` | String | 是 | `whatsapp` | 固定值 |
| `group_id` | String | 是 | `Y2FwaV9ncm91c...` | 群组 ID |

### 请求示例

```json
{
  "appkey": "xxx",
  "business_phone": "8613800000000",
  "messaging_product": "whatsapp",
  "group_id": "Y2FwaV9ncm91c..."
}
```

### 响应结果

| 参数名  | 类型   | 示例值  | 说明 |
| ------- | ------ | ------- | ---- |
| code    | Integer | 0       |      |
| message | String | Success |      |
| data    | Object |         |      |

#### data Object

| 参数名  | 类型          | 示例值 | 说明           |
| ------- | ------------- | ------ | -------------- |
| messaging_product | String |   whatsapp     | 固定值whatsapp |
| request_id | String |   F64D8A6CBAD17268A68982D831E6DC9F     | 本次删除群组的请求id,最终可通过该值和group_lifecycle_update webhook 关联对应，群的删除结果回执 |

### 响应 data 示例

```json
{
    "traceId": "e0b6c98ca08241b0b00c272d7cb89690",
    "code": 0,
    "data": {
        "messaging_product": "whatsapp",
        "request_id": "F64D8A6CBAD17268A68982D831E6DC9F"
    },
    "message": "Success"
}
```

## 11. 移除群组成员

从群组中移除参与者。被移除成员不能再通过邀请链接加入该群组。并触发group_participants_update回执

- URL：`https://api2.nxcloud.com/api/wa/group/removeParticipants`
- Method：`POST`
- Content-Type：`application/json`

### Body 参数

| 参数名 | 类型            | 必选 | 示例值 | 说明 |
| --- |---------------| --- | --- | --- |
| `appkey` | String        | 是 | `xxx` | 应用 appkey |
| `business_phone` | String        | 是 | `8613800000000` | 商户 WhatsApp 号码 |
| `messaging_product` | String        | 是 | `whatsapp` | 固定值 |
| `group_id` | String        | 是 | `Y2FwaV9ncm91c...` | 群组 ID |
| `participants` | Array[Object] | 是 |  | 待移除成员，最大 8 个；数组不可为空 |

#### participants Object

| 参数名  | 类型          | 示例值 | 说明           |
| ------- | ------------- | ------ | -------------- |
| user | String |        | 8643243xxx | 用户手机号或者user_id


### 请求示例

```json
{
  "appkey": "xxx",
  "business_phone": "8613800000000",
  "messaging_product": "whatsapp",
  "group_id": "Y2FwaV9ncm91c...",
  "participants": [
    {
      "user": "17865347866"
    }
  ]
}
```

### 响应结果

| 参数名  | 类型   | 示例值  | 说明 |
| ------- | ------ | ------- | ---- |
| code    | Integer | 0       |      |
| message | String | Success |      |
| data    | Object |         |      |

#### data Object

| 参数名  | 类型          | 示例值 | 说明           |
| ------- | ------------- | ------ | -------------- |
| messaging_product | String |   whatsapp     | 固定值whatsapp |
| request_id | String |   F64D8A6CBAD17268A68982D831E6DC9F     | 本次移除群组成员的请求id,group_participants_update webhook 关联对应，移除群组成员结果回执 |

### 响应 data 示例

```json
{
    "traceId": "e0b6c98ca08241b0b00c272d7cb89690",
    "code": 0,
    "data": {
        "messaging_product": "whatsapp",
        "request_id": "F64D8A6CBAD17268A68982D831E6DC9F"
    },
    "message": "Success"
}
```

## 12. 获取群组信息

- URL：`https://api2.nxcloud.com/api/wa/group/getGroupInfo`
- Method：`POST`
- Content-Type：`application/json`

### Body 参数

| 参数名 | 类型 | 必选 | 示例值 | 说明 |
| --- | --- | --- | --- | --- |
| `appkey` | String | 是 | `xxx` | 应用 appkey |
| `business_phone` | String | 是 | `8613800000000` | 商户 WhatsApp 号码 |
| `messaging_product` | String | 是 | `whatsapp` | 固定值 |
| `group_id` | String | 是 | `Y2FwaV9ncm91c...` | 群组 ID |

### 请求示例

```json
{
  "appkey": "xxx",
  "business_phone": "8613800000000",
  "messaging_product": "whatsapp",
  "group_id": "Y2FwaV9ncm91c..."
}
```

### 响应结果

| 参数名  | 类型   | 示例值  | 说明 |
| ------- | ------ | ------- | ---- |
| code    | Integer | 0       |      |
| message | String | Success |      |
| data    | Object |         |      |

#### data Object

| 参数名  | 类型          | 示例值 | 说明           |
| ------- | ------------- | ------ | -------------- |
| id | String |        | 群组ID |
| subject | String |        | 群组标题 |
| join_approval_mode | String |   auto_approve     | 指示点击邀请链接的 WhatsApp 用户是否需要获得批准以加入群组。 值可以是：approval_required — 表示 WhatsApp 用户必须通过加入请求获得批准，才能访问群组。auto_approve — 表示 WhatsApp 用户无需批准即可加入群组。|
| description | String |        | 群组描述（若在创建时已设置） |
| suspended | Boolean |        | 若群组已被 WhatsApp暂时停用，则返回 true。 |
| creation_timestamp | Long |        | 群组创建时间的 UNIX 时间戳（以秒为单位）。 |
| total_participant_count | Integer |        | 群组中的互动者总数（不包括商家）。 |
| participants | Array[Object] |        | 群组中的互动者 |


#### participants Object
| 参数名  | 类型          | 示例值 | 说明           |
| ------- | ------------- | ------ | -------------- |
| wa_id | String |        | 手机号/user_id |
| username | String |        | username |


### 响应 data 示例

```json
{
    "traceId": "3119afe059d84210b0aac6f7df2fd698",
    "code": 0,
    "data": {
        "total_participant_count": 1,
        "subject": "Nxcloud & Nxai Together Each",
        "messaging_product": "whatsapp",
        "creation_timestamp": 17870336869,
        "description": "NXCLOUD provides cloud communication products and messaging channels for businesses, including SMS, WhatsApp Business, Viber, and Zalo. SMS can be used for verification codes, notifications, alerts, and marketing messages.",
        "id": "Y2FwaV9ncm91cxxxMwODUyODMZD",
        "suspended": false,
        "participants": [
            {
                "wa_id": "xxx",
                "username": "xxx"
            }
        ],
        "join_approval_mode": "auto_approve"
    },
    "message": "Success"
}
```

## 13. 获取活跃群组列表
获取活跃群组列表

- URL：`https://api2.nxcloud.com/api/wa/group/getActiveGroups`
- Method：`POST`
- Content-Type：`application/json`

### Body 参数

| 参数名 | 类型 | 必选 | 示例值 | 说明 |
| --- | --- | --- | --- | --- |
| `appkey` | String | 是 | `xxx` | 应用 appkey |
| `business_phone` | String | 是 | `8613800000000` | 商户 WhatsApp 号码 |
| `messaging_product` | String | 是 | `whatsapp` | 固定值 |
| `limit` | Integer | 否 | `25` | 分页条数； |
| `before` | String | 否 |  | 前一页游标 |
| `after` | String | 否 |  | 后一页游标 |

### 请求示例

```json
{
    "appkey": "xxx",
    "messaging_product": "whatsapp",
    "business_phone": "xxx",
    "limit":20
}
```

### 响应结果

| 参数名  | 类型   | 示例值  | 说明 |
| ------- | ------ | ------- | ---- |
| code    | Integer | 0       |      |
| message | String | Success |      |
| data    | Object |         |      |

#### data Object

| 参数名  | 类型          | 示例值 | 说明           |
| ------- | ------------- | ------ | -------------- |
| data | Array[Object] |        | 待处理的申请对象 |
| paging | Object |        | 分页游标 |

#### data Array[Object]
| 参数名  | 类型          | 示例值 | 说明           |
| ------- | ------------- | ------ | -------------- |
| creation_timestamp | Long |        | 群组的创建时间 |
| subject | String |        | 群组标题 |
| id | String |        | 群组id |

#### paging Object
| 参数名  | 类型          | 示例值 | 说明           |
| ------- | ------------- | ------ | -------------- |
| cursors | Object |        | 游标对象数据 |
| next | String |        | next 不为空可向后翻页 |
| previous | String |        | previous不为空可向前翻页 |


#### cursors Object
| 参数名  | 类型          | 示例值 | 说明           |
| ------- | ------------- | ------ | -------------- |
| before | String |        | 游标值(上一页) |
| after | String |        |  游标值(下一页) |

### 响应 data 示例

```json
{
    "traceId": "344a65cdf7a8427d8a48ac636bbd9fa1",
    "code": 0,
    "data": {
        "data": [
            {
                "subject": "Nxcloud & Nxai Together Each",
                "creation_timestamp": 17870336869,
                "id": "Y2FwaV9ncm91cDxxxjg3ODMwODUyODMZD"
            },
            {
                "subject": "Nxcloud & Nxai Together",
                "creation_timestamp": 1787032579,
                "id": "Y2FwaV9ncm91cDo4NTIzxxxNTYxMTQxMjAZD"
            },
            {
                "subject": "Nxcloud & Nxai With Other",
                "creation_timestamp": 17869543739,
                "id": "Y2FwaV9ncm91cDo4NTxxxTA3MTc4NDI0MjgZD"
            }
        ],
        "paging": {
            "cursors": {
                "before": "eyJvZAmZAzZAXQiOjAsInZAlcnNpb25JZACI6IjE3ODcxMTU1MDIwOTY3MTcwNjkifQZDZD",
                "after": "eyJvZAmZAzZAXQiOjgsInZAlcnNpb25JZACI6IjE3ODcxMTU1MDIwOTY3MTcwNjkifQZDZD"
            }
        }
    },
    "message": "Success"
}
```

## 14. 更新群组设置  
系统会触发 group_settings_update Webhook
更新群组主题和描述。群头像请使用 `updateGroupPhoto`。

- URL：`https://api2.nxcloud.com/api/wa/group/updateGroupSettings`
- Method：`POST`
- Content-Type：`application/json`

### Body 参数

| 参数名 | 类型 | 必选 | 示例值 | 说明 |
| --- | --- | --- | --- | --- |
| `appkey` | String | 是 | `xxx` | 应用 appkey |
| `business_phone` | String | 是 | `8613800000000` | 商户 WhatsApp 号码 |
| `messaging_product` | String | 是 | `whatsapp` | 固定值 |
| `group_id` | String | 是 | `Y2FwaV9ncm91c...` | 群组 ID |
| `subject` | String | 否 | `Watch Enthusiasts` | 新群组主题，最大 128 字符；传入时不能为空 |
| `description` | String | 否 | `Group description` | 新群组描述，最大 2048 字符 |

### 请求示例

```json
{
  "appkey": "xxx",
  "business_phone": "8613800000000",
  "messaging_product": "whatsapp",
  "group_id": "Y2FwaV9ncm91c...",
  "subject": "Watch Enthusiasts",
  "description": "Join our community to discuss the latest timepieces."
}
```

### 响应结果

| 参数名  | 类型   | 示例值  | 说明 |
| ------- | ------ | ------- | ---- |
| code    | Integer | 0       |      |
| message | String | Success |      |
| data    | Object |         |      |

#### data Object

| 参数名  | 类型          | 示例值 | 说明           |
| ------- | ------------- | ------ | -------------- |
| messaging_product | String |   whatsapp     | 固定值whatsapp |
| request_id | String |   F64D8A6CBAD17268A68982D831E6DC9F     | 本次更新群组设置的请求id,group_settings_update webhook 关联对应，更新群组设置的结果回执 |

### 响应 data 示例

```json
{
    "traceId": "e0b6c98ca08241b0b00c272d7cb89690",
    "code": 0,
    "data": {
        "messaging_product": "whatsapp",
        "request_id": "F64D8A6CBAD17268A68982D831E6DC9F"
    },
    "message": "Success"
}
```

## 15. 更新群组头像

上传群组头像。图片要求：

- MIME 类型仅支持 `image/jpeg`
- 最大 5MB
- 建议正方形，即高宽一致
- 最小尺寸 192 × 192

- URL：`https://api2.nxcloud.com/api/wa/group/updateGroupPhoto`
- Method：`POST`
- Content-Type：`multipart/form-data`

### Form 参数

| 参数名 | 类型 | 必选 | 示例值 | 说明 |
| --- | --- | --- | --- | --- |
| `appkey` | String | 是 | `xxx` | 应用 appkey |
| `business_phone` | String | 是 | `8613800000000` | 商户 WhatsApp 号码 |
| `messaging_product` | String | 是 | `whatsapp` | 固定值 |
| `group_id` | String | 是 | `Y2FwaV9ncm91c...` | 群组 ID |
| `file` | File | 是 | `photo.jpg` | JPEG 图片文件，最大 5MB |

### cURL 示例

```bash
curl --location 'https://api2.nxcloud.com/api/wa/group/updateGroupPhoto' \
  --header 'accessKey: xxx' \
  --header 'ts: 1655710885431' \
  --header 'bizType: 2' \
  --header 'action: mt' \
  --header 'sign: xxx' \
  --form 'appkey="xxx"' \
  --form 'business_phone="8613800000000"' \
  --form 'messaging_product="whatsapp"' \
  --form 'group_id="Y2FwaV9ncm91c..."' \
  --form 'file=@"/path/to/photo.jpg"'
```


### 响应结果

| 参数名  | 类型   | 示例值  | 说明 |
| ------- | ------ | ------- | ---- |
| code    | Integer | 0       |      |
| message | String | Success |      |
| data    | Object |         |      |

#### data Object

| 参数名  | 类型          | 示例值 | 说明           |
| ------- | ------------- | ------ | -------------- |
| messaging_product | String |   whatsapp     | 固定值whatsapp |
| request_id | String |   F64D8A6CBAD17268A68982D831E6DC9F     | 本次更新群组设置的请求id,group_settings_update webhook 关联对应，更新群组设置的结果回执 |

### 响应 data 示例

```json
{
    "traceId": "e0b6c98ca08241b0b00c272d7cb89690",
    "code": 0,
    "data": {
        "messaging_product": "whatsapp",
        "request_id": "F64D8A6CBAD17268A68982D831E6DC9F"
    },
    "message": "Success"
}
```

## 16. 置顶/取消置顶群组消息

对群组中的指定消息进行置顶或取消置顶。
已置顶消息按父消息的时间顺序显示，最新的消息排在最前面。如果在发起新的置顶请求时已有三条置顶消息，则最早被置顶的消息将自动取消置顶。
限制
- 调用 API 时，一次只能置顶一条消息。
- 只有群组管理员可以置顶或取消置顶消息。
- 任何时候最多只能有 3 条置顶消息。

- URL：`https://api2.nxcloud.com/api/wa/group/pin`
- Method：`POST`
- Content-Type：`application/json`

### Body 参数

| 参数名 | 类型 | 必选 | 示例值 | 说明                                  |
| --- | --- | --- | --- |-------------------------------------|
| `appkey` | String | 是 | `xxx` | 应用 appkey                           |
| `business_phone` | String | 是 | `8613800000000` | 商户 WhatsApp 号码                      |
| `messaging_product` | String | 是 | `whatsapp` | 固定值                                 |
| `recipient_type` | String | 是 | `group` | 接收方类型，群组消息固定传 `group`               |
| `to` | String | 是 | `Y2FwaV9ncm91c...` | 群组 ID                               |
| `type` | String | 是 | `pin` | 消息类型，固定传 `pin`                      |
| `pin` | Object | 是 | | 置顶/取消置顶消息参数                         |

#### pin Object

| 参数名 | 类型 | 必选 | 示例值 | 说明                                  |
| --- | --- | --- | --- |-------------------------------------|
| `type` | String | 是 | `pin` | 置顶操作类型，传 `pin` 表示置顶；传 `unpin` 表示取消置顶； |
| `message_id` | String | 是 | `wamid.HBg...` | 需要置顶或取消置顶的 WhatsApp 消息 ID           |
| `expiration_days` | Integer | 否 | `2` | 当 PIN_OPERATION 为 pin 时，此为必要项置顶时长（以天为单位）。可以是 1 到 30 天。  |

### 请求示例

```json
{
    "appkey": "xxx",
    "messaging_product": "whatsapp",
    "business_phone": "xxx",
    "recipient_type": "group",
    "to": "Y2FwaV9ncm91cDoxxxDMwODUyODMZD",
    "type": "pin",
    "pin": {
        "type": "pin",
        "message_id": "wamid.HBgSMTIwMzYzNDI4NzgzMDg1MjgzFQgAERgSQURDQTdENjlDOUIyMDg2ODJDAA==",
        "expiration_days": 2
    }
}
```

### 响应结果

| 参数名  | 类型   | 示例值  | 说明 |
| ------- | ------ | ------- | ---- |
| code    | Integer | 0       |      |
| message | String | Success |      |
| data    | Object |         |      |

#### data Object

| 参数名  | 类型          | 示例值 | 说明           |
| ------- | ------------- | ------ | -------------- |
| messaging_product | String |   whatsapp     | 固定值whatsapp |
| messages | Array[Object] |        | 消息结果 |

#### messages Object

| 参数名  | 类型          | 示例值 | 说明           |
| ------- | ------------- | ------ | -------------- |
| id | String |   whatsapp     | 消息id |

### 响应示例

```json
{
  "traceId": "474ad924f237447fb4d408a16c3e60d6",
  "code": 0,
  "data": {
    "messaging_product": "whatsapp",
    "messages": [
      {
        "id": "wamid.HBgSMTIwMzYzNDI4NzgzMDg1MjgzFQgAERgSOTlDODE3OTg2RDBDRUMxMEQ5AA=="
      }
    ]
  },
  "message": "Success"
}
```

## 17. 响应码说明

| code | message | 说明 |
| --- | --- | --- |
| `0` | `success` / `Success` | 请求已受理；若 `data.error`、`errors`、`failed_*` 非空，仍需按业务失败处理 |
| `-1` | `failure` | 系统异常 |
| `1000~100X` | 鉴权问题 | Header 缺失、签名错误、时间戳错误等 |
| `9000` | 参数异常 | 参数缺失或格式错误 |
| `9001` | 系统业务错误 | 业务处理异常 |
| `9002` | 商户手机号错误 | 请确认 `business_phone` 是否有效 |
| `10003` | 该 WhatsApp 号码未绑定应用 | 请先完成应用与号码绑定 |

## 18. 对接注意事项

1. 所有 JSON 接口都通过 body 传入参数
2. `business_phone` 是商户 WhatsApp 号码。
3. `group_id` 为 Meta Groups API 返回的群组 ID，涉及单群组操作时必填。
4. 除公共鉴权和必要参数外，业务字段采用 Map 方式透传。
5. 群组创建、删除、成员变更、设置变更等操作会触发对应 group webhook，具体字段以下游 webhook 配置为准。
6. 建议业务侧成功判定条件：
   - HTTP 请求成功；
   - `code == 0`；
   - `data.error`、`data.errors`、`failed_join_requests` 等失败字段为空。

## 19. send group message

具体字段含义可参考文档
https://www.nxcloud.com/document/whats-app/WhatsApp-API-mt

只支持 
1.文字消息 
2.媒体消息 
3.文字类消息模板
4.媒体类消息模板

不支持的消息类型：
1.通话 
2.限时消息 
3.身份验证 
4.互动消息

#### 文本消息

```json
{
    "appkey": "xxx",
    "business_phone": "xxx",
    "messaging_product": "whatsapp",
    "recipient_type": "group",
    "to": "Y2FwaV9ncm91xxxg3ODMwODUyODMZD",
    "type": "text",
    "text": {
        "preview_url": true,
        "body": "This is another destination option: https://www.nxcloud.com"
    }
}
```

#### 模板消息

```json
{
    "appkey": "xxx",
    "business_phone": "xxx",
    "messaging_product": "whatsapp",
    "recipient_type": "group",
    "to": "Y2FwaV9ncm91cxxxODMwODUyODMZD",
    "type": "template",
    "template": {
        "name": "chooi_maxis",
        "language": {
            "policy": "deterministic",
            "code": "en"
        },
        "components": []
    }
}

```

#### 发送群聊加入申请link给个人
```json
{
    "appkey": "xxx",
    "business_phone": "xxx",
    "messaging_product": "whatsapp",
    "recipient_type": "individual",
    "to": "xxx",
    "type": "text",
    "text": {
        "preview_url": true,
        "body": "You are invited to join our WhatsApp group. Tap the button below to join: https://chat.whatsapp.com/xxx"
    }
}
```

#### 创建群聊邀请模板

如需使用模板消息发送群聊邀请，可先通过模板库选择群聊邀请模板。模板库接口请参考：[模板库](https://github.com/nxtele/http-api-document/wiki/template-library)，源码参考：[template-library.md](./template-library.md)。

当前群聊邀请模板支持以下模板库名称：

| library_template_name | category | 变量 | 说明 |
| --- | --- | --- | --- |
| `group_invite_link` | `UTILITY` | `{{1}}`, `{{2}}`, `{{3}}`, `{{group_id}}` | 标准群聊邀请模板 |
| `group_invite_link_concise` | `UTILITY` | `{{1}}`, `{{2}}`, `{{group_id}}` | 简洁版群聊邀请模板 |
| `group_invite_link_detailed` | `UTILITY` | `{{1}}`, `{{2}}`, `{{3}}`, `{{group_id}}` | 详细版群聊邀请模板 |

选择模板库中的模板后，调用创建模板接口：

- URL：`https://api2.nxcloud.com/api/wa/createTemplate`
- Method：`POST`
- Content-Type：`application/json`

以下示例创建标准群聊邀请模板：

```json
{
    "appkey": "xxx",
    "business_phone": "xxx",
    "messaging_product": "whatsapp",
    "name": "group_create_invite",
    "language": "en",
    "category": "UTILITY",
    "library_template_name": "group_invite_link"
}
```

说明：

1. `name` 为创建后的模板名称，发送模板消息时使用该值。
2. `library_template_name` 为模板库名称，可使用模板库接口返回的 `create_template_body_param_input.library_template_name`。
3. 群聊邀请模板当前只需要提交 `library_template_name`，无需提交 `library_template_body_param_inputs`、`library_template_body_inputs`、`library_template_button_inputs`。

#### 使用群聊邀请模板发送消息给个人

模板创建并审核通过后，可调用发送消息接口，将群聊加入申请消息发送给个人。此处 `group_id` 为已创建群组的群组 ID，发送后用户可通过模板消息中的群组入口加入或申请加入群聊。

- URL：`https://api2.nxcloud.com/api/wa/mt`
- Method：`POST`
- Content-Type：`application/json`

```json
{
    "appkey": "xxx",
    "business_phone": "xxx",
    "messaging_product": "whatsapp",
    "recipient_type": "individual",
    "to": "xxx",
    "type": "template",
    "template": {
        "name": "group_create_invite",
        "language": {
            "policy": "deterministic",
            "code": "en_US"
        },
        "components": [
            {
                "type": "body",
                "parameters": [
                    {
                        "type": "text",
                        "text": "David"
                    },
                    {
                        "type": "text",
                        "text": "live demo service"
                    },
                    {
                        "type": "text",
                        "text": "ABC consultation"
                    },
                    {
                        "type": "group_id",
                        "group_id": "Y2FwaV9ncm91cDo4NTIzODUzMzg1OToxMjAzNjM0MzA1NjYyNDc1MDMZD"
                    }
                ]
            }
        ]
    }
}
```

参数对应关系：

| 模板变量 | 发送参数 | 示例值 |
| --- | --- | --- |
| `{{1}}` | `components[0].parameters[0].text` | `David` |
| `{{2}}` | `components[0].parameters[1].text` | `live demo service` |
| `{{3}}` | `components[0].parameters[2].text` | `ABC consultation` |
| `{{group_id}}` | `components[0].parameters[3].group_id` | `Y2FwaV9ncm91cDo4NTIzODUzMzg1OToxMjAzNjM0MzA1NjYyNDc1MDMZD` |

## 20. webhook
具体字段含义可参考文档
https://www.nxcloud.com/document/whats-app/webhook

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

### 群组消息状态 Webhook
向群组发送消息时，你将在消息已发送、已送达和已读取时收到状态 Webhook。WhatsApp 可能会发送一个汇总的 Webhook，而不是针对每个状态更新发送多个 Webhook。

#### sent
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

#### delivered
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

#### read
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

#### failed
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

### 群组上行消息 
可通过group_id区分具体群组

```json
{
    "app_id": "6825",
    "business_phone": "xxx",
    "channel": 2,
    "contacts": [
        {
            "profile": {
                "name": "Ooxxx",
                "username": "Ooxxx"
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
                "message_id": "wamid.HBgSMTIwMzYzNDMxMzg3ODQyMzM0FQgAEhgUM0IzRUZCNzc0MEI5OTczQjFENEUcGBJDTi43MzY2NTc1MzYyMDAzOTAVFAAA",
                "price": 0
            },
            "from": "xxx",
            "from_user_id": "CN.xxx",
            "group_id": "Y2FwaV9xxxxMjAzNjM0MzEzODc4NDIzMzQZD",
            "id": "wamid.HBgSMTIwMzYzNDMxMzg3ODQyMzM0FQgAEhgUM0IzRUZCNzc0MEI5OTczQjFENEUcGBJDTi43MzY2NTc1MzYyMDAzOTAVFAAA",
            "text": {
                "body": "898989"
            },
            "timestamp": "1787649080",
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


## 21. 交互时序图

> 以下时序图基于本文档整理，展示群组从创建、加群、消息发送到删除的完整交互流程，以及加入申请审批流程。异步接口通过 `request_id` 与对应的 Webhook 回执关联。

### 21.1 群组全生命周期时序图

<div style="margin: 16px 0 32px; padding: 16px; overflow-x: auto; background: #fff; border: 1px solid #e5e7eb; border-radius: 8px;">
  <img src="/images/group%20cycle.png" alt="群组全生命周期时序图" style="display: block; width: 100%; min-width: 720px; max-width: 980px; height: auto; margin: 0 auto;" />
</div>

### 21.2 加群申请审批时序图

<div style="margin: 16px 0 32px; padding: 16px; overflow-x: auto; background: #fff; border: 1px solid #e5e7eb; border-radius: 8px;">
  <img src="/images/group%20maintain.png" alt="加群申请审批时序图" style="display: block; width: 100%; min-width: 720px; max-width: 980px; height: auto; margin: 0 auto;" />
</div>

### 21.3 群组消息状态流转图

<div style="margin: 16px 0 32px; padding: 16px; overflow-x: auto; background: #fff; border: 1px solid #e5e7eb; border-radius: 8px;">
  <img src="/images/group%20message.png" alt="群组消息状态流转图" style="display: block; width: 100%; min-width: 720px; max-width: 980px; height: auto; margin: 0 auto;" />
</div>
