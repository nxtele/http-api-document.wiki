# 模板库

通过 API 获取 WhatsApp Template Library 模板数据。该接口用于按语言、用例、主题、行业、关键词等条件查询模板库模板，并支持游标分页。

- URL：`https://api2.nxcloud.com/api/wa/getLibrary`
- Method：`POST`
- Content-Type：`application/json`
- 需要鉴权：`是`

## 鉴权机制

鉴权规则请参考地址：[API接口调用约定](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A)

### Header 参数

| 参数名 | 类型 | 必选 | 示例值                                | 说明                           |
| --- | --- | --- |------------------------------------|------------------------------|
| `accessKey` | String | 是 | `fme2na3kdi3ki`                    | 用户身份标识                       |
| `ts` | String | 是 | `1655710885431`                    | 当前请求时间戳，毫秒；服务端允许最大误差 60 秒    |
| `bizType` | String | 是 | `2`                                | WhatsApp 业务类型，固定值 `2`        |
| `action` | String | 是 | `mt`                               | WhatsApp 业务操作，固定值 `mt`       |
| `sign` | String | 是 | `6e9506557d1f289501d333ee2c365826` | API 入参签名                     |
### 签名说明

签名原文按以下顺序拼接：

```text
accessKey={accessKey}&action={action}&bizType={bizType}&ts={ts}&body={请求体JSON字符串}&accessSecret={accessSecret}
```

## 请求参数

### Body 参数

| 参数名 | 类型 | 必选 | 示例值 | 说明 |
| --- | --- | --- | --- | --- |
| `appkey` | String | 是 | `xxx` | 应用 appkey |
| `business_phone` | String | 是 | `8613800000000` | 商户 WhatsApp 号码，需带国码 |
| `messaging_product` | String | 是 | `whatsapp` | 固定值 `whatsapp` |
| `language` | String | 否 | `en` | 模板语言。当前样例使用 `en`，Meta 文档中也可能出现 `en_US` 等 locale |
| `usecase` | String | 否 | `IDENTITY_COMPLIANCE` | 模板用例 |
| `search` | String | 否 | `appointment` | 搜索关键词，用于按模板名称、正文、标题等内容搜索 |
| `topic` | String | 否 | `PUBLIC_SERVICE` | 模板主题 |
| `industry` | String | 否 | `FINANCIAL_SERVICES` | 行业 |
| `limit` | Number | 否 | `50` | 每页返回数量 |
| `before` | String | 否 | `MAZDZD` | 上一页游标 |
| `after` | String | 否 | `MAZDZK` | 下一页游标 |

### 筛选字段取值

#### topic 模板主题

| code | 说明 |
| --- | --- |
| `ACCOUNT_OR_PRODUCT_PROTECTION` | 账户或产品保护 |
| `ACCOUNT_UPDATES` | 账户更新 |
| `AI_AGENTS` | AI 智能体 |
| `CALL_PERMISSIONS` | 通话权限 |
| `CONTACT_REQUEST` | 联系请求 |
| `CUSTOMER_FEEDBACK` | 客户反馈 |
| `EVENT_REMINDER` | 事件提醒 |
| `GROUP_INVITE_LINK` | 群组邀请链接 |
| `IDENTITY_VERIFICATION` | 身份验证 |
| `LEGAL_REGULATORY_COMPLIANCE` | 法律与合规 |
| `ORDER_MANAGEMENT` | 订单管理 |
| `PAYMENTS` | 支付 |
| `PUBLIC_DISRUPTION` | 公共中断 |
| `PUBLIC_SAFETY` | 公共安全 |
| `PUBLIC_SERVICE` | 公共服务 |

#### industry 行业

| code | 说明 |
| --- | --- |
| `E_COMMERCE` | 电商 |
| `FINANCIAL_SERVICES` | 金融服务 |
| `TELECOMMUNICATION` | 电信 |

#### usecase 模板用例

| code |
| --- |
| `ACCOUNT_CREATION_CONFIRMATION` |
| `APPOINTMENT_CANCELLATION` |
| `APPOINTMENT_CONFIRMATION` |
| `APPOINTMENT_MISSED` |
| `APPOINTMENT_REMINDER` |
| `APPOINTMENT_SCHEDULEING` |
| `AUTO_PAY_REMINDER` |
| `CALL_PERMISSION_REQUEST` |
| `CRISIS_RESPONSE` |
| `DELIVERY_CONFIRMATION` |
| `DELIVERY_FAILED` |
| `DELIVERY_UPDATE` |
| `DIRECT_AI_AGENT` |
| `DISBURSEMENTS` |
| `EVENT_DETAILS_REMINDER` |
| `EVENT_RSVP_CONFIRMATON` |
| `FEEDBACK_SURVEY` |
| `FOLLOW_UP_MISSED_CALLS` |
| `FRAUD_ALERT` |
| `FRAUD_AWARENESS` |
| `GROUP_INVITE_UPON_REQUEST` |
| `HEALTH_AWARENESS` |
| `HEALTH_EMERGENCY` |
| `IDENTITY_COMPLIANCE` |
| `IN_PERSON_VERIFICATION` |
| `LOW_BALANCE_WARNING` |
| `NETWORK_TROUBLESHOOTING` |
| `OPERATION_DISRUPTION` |
| `ORDER_ACTION_NEEDED` |
| `ORDER_CONFIRMATION` |
| `ORDER_DELAY` |
| `ORDER_OR_TRANSACTION_CANCEL` |
| `ORDER_PICK_UP` |
| `ORDER_REFUND` |
| `PAYMENT_ACTION_REQUIRED` |
| `PAYMENT_CONFIRMATION` |
| `PAYMENT_DUE_REMINDER` |
| `PAYMENT_NOTICE` |
| `PAYMENT_OVERDUE` |
| `PAYMENT_REJECT_FAIL` |
| `PAYMENT_SCHEDULED` |
| `PAYMENT_SUCCESSFUL` |
| `PHONE_NUMBER_REQUEST` |
| `PRIVACY_DISCLOSURES` |
| `PRODUCT_RECALLS` |
| `RECEIPT_ATTACHMENT` |
| `RECHARGE_CONFIRMATION` |
| `RECHARGE_REJECT_FAIL` |
| `RENEWAL_CONFIRMATION` |
| `RENEWAL_REMINDER` |
| `RESCHEDULEING_REQUEST` |
| `RETURN_CONFIRMATION` |
| `ROAMING_REMINDER` |
| `SERVICE_DISRUPTION` |
| `SEVERE_WEATHER` |
| `SHIPMENT_CONFIRMATION` |
| `STATEMENT_AVAILABLE` |
| `SYSTEM_OUTAGES` |
| `TECHNICIAN_ARRIVAL` |
| `TICKET_ACKNOWLEDGEMENT` |
| `TRANSACTION_ALERT` |
| `UPGRADE_CONFIRMATION` |
| `VERIFY_TRANSACTION` |
| `VERIFY_USER` |
| `VOTING_REGISTRATION` |
| `WARRANTY_ALERTS` |

分页说明：

1. `before` 和 `after` 都是游标参数，翻页时通常二选一传递。
2. 向后翻页传 `after`，取值为当前响应的 `data.paging.cursors.after`。
3. 向前翻页传 `before`，取值为当前响应的 `data.paging.cursors.before`。
4. 是否允许翻页以响应中的 `data.paging.next` 和 `data.paging.previous` 为准。
5. 客户端不需要直接请求 `next` 或 `previous` URL，继续调用当前接口并传对应游标即可。

## 请求示例

```json
{
  "appkey": "xxx",
  "business_phone": "8613800000000",
  "messaging_product": "whatsapp",
  "language": "en",
  "usecase": "IDENTITY_COMPLIANCE",
  "search": "appointment",
  "topic": "PUBLIC_SERVICE",
  "industry": "FINANCIAL_SERVICES",
  "limit": 50,
  "after": "MAZDZK"
}
```

## 响应参数

| 参数名 | 类型 | 说明 |
| --- | --- | --- |
| `code` | Integer | 结果编码，`0` 表示请求成功 |
| `message` | String | 请求结果说明 |
| `traceId` | String | 链路 ID，便于问题排查 |
| `data` | Object | 模板库分页数据 |

### data Object

| 参数名 | 类型 | 说明 |
| --- | --- | --- |
| `data` | Array[template Object] | 模板列表 |
| `paging` | Object | 分页信息 |
| `paging.next` | String | 下一页链接，有值表示可向后翻页；可能不存在 |
| `paging.previous` | String | 上一页链接，有值表示可向前翻页；可能不存在 |
| `paging.cursors.before` | String | 上一页游标 |
| `paging.cursors.after` | String | 下一页游标 |

### template Object

| 参数名 | 类型 | 说明 |
| --- | --- | --- |
| `id` | String | 模板库模板 ID |
| `name` | String | 模板名称 |
| `language` | String | 模板语言 |
| `category` | String | 模板分类，例如 `UTILITY`、`AUTHENTICATION` |
| `topic` | String | 模板主题 |
| `usecase` | String | 模板用例 |
| `industry` | Array[String] | 适用行业，一个模板可对应多个行业 |
| `header` | String | 模板头部文案；可能不存在 |
| `body` | String | 模板正文，可能包含 `{{1}}`、`{{2}}` 等变量占位符 |
| `body_params` | Array[String] | 正文变量示例值，顺序对应正文里的占位符 |
| `body_param_types` | Array[String] | 正文变量类型，顺序对应 `body_params` |
| `header_param_types` | Array[String] | 头部变量类型；可能不存在 |
| `buttons` | Array[button Object] | 模板按钮；可能不存在 |

### button Object

| 参数名 | 类型 | 说明 |
| --- | --- | --- |
| `type` | String | 按钮类型，例如 `URL`、`PHONE_NUMBER`、`FLOW` |
| `text` | String | 按钮展示文案 |
| `url` | String | URL 按钮链接，仅 URL 类型存在 |
| `phone_number` | String | 电话按钮号码，仅 PHONE_NUMBER 类型存在 |

## 响应示例

```json
{
  "traceId": "9C0F0E1903934128BE9F5E9684B23478",
  "code": 0,
  "message": "Success",
  "data": {
    "data": [
      {
        "id": "25804093442537649",
        "name": "account_creation_confirmation_3",
        "language": "en",
        "category": "UTILITY",
        "topic": "ACCOUNT_UPDATES",
        "usecase": "ACCOUNT_CREATION_CONFIRMATION",
        "industry": [
          "E_COMMERCE",
          "FINANCIAL_SERVICES"
        ],
        "header": "Finalize account set-up",
        "body": "Hi {{1}},\n\nYour new account has been created successfully. \n\nPlease verify {{2}} to complete your profile.",
        "body_params": [
          "John",
          "your email address"
        ],
        "body_param_types": [
          "TEXT",
          "TEXT"
        ],
        "buttons": [
          {
            "type": "URL",
            "text": "Verify account",
            "url": "https://www.example.com"
          }
        ]
      }
    ],
    "paging": {
      "next": "https://graph.facebook.com/v20.0/message_template_library?search=appointment&limit=4&language=en&after=MwZDZD",
      "cursors": {
        "before": "MAZDZD",
        "after": "MwZDZD"
      }
    }
  }
}
```

## 响应码说明

| code | message | 说明 |
| --- | --- | --- |
| `0` | `Success` | 请求成功 |
| `-1` | `failure` | 系统异常 |
| `1000~100X` | 鉴权问题 | 详情查看 API 鉴权部分 |
| `9000` | 参数异常 | 参数遗漏或格式错误 |

## 对接注意事项

1. 筛选字段为空时可不传。
2. `search` 是模糊搜索字段，可与其他筛选项同时使用。
3. `before` 和 `after` 建议不要同时传，避免分页方向不明确。
4. 只有 `data.paging.next` 有值时才启用下一页；只有 `data.paging.previous` 有值时才启用上一页。
5. 响应字段来自 Meta 模板库，个别字段可能缺失，展示时需要做空值兼容。
6. 模板正文、按钮和参数示例只用于预览；真正创建模板时还需要走创建模板接口。

## 通过模板库创建模板案例

以下示例展示从模板库选择模板后，调用创建模板接口时 `library_template_button_inputs` 的常见配置方式。

### 静态网址按钮

```json
{
  "name": "fraud_alert_09213",
  "language": "en",
  "category": "UTILITY",
  "library_template_name": "fraud_alert_1",
  "components": [],
  "library_template_button_inputs": [
    {
      "type": "URL",
      "url": {
        "base_url": "https://www.nxcloud.com/document"
      }
    }
  ]
}
```

### 静态网址按钮 + 电话号码按钮

```json
{
  "name": "fraud_alert_09213",
  "language": "en",
  "category": "UTILITY",
  "library_template_name": "fraud_alert_1",
  "components": [],
  "library_template_button_inputs": [
    {
      "type": "PHONE_NUMBER",
      "phone_number": "+8613320237446"
    },
    {
      "type": "URL",
      "url": {
        "base_url": "https://www.nxcloud.com/document"
      }
    }
  ]
}
```

### 动态网址按钮

```json
{
  "name": "fraud_alert_0921",
  "language": "en",
  "category": "UTILITY",
  "library_template_name": "fraud_alert_1",
  "components": [],
  "library_template_button_inputs": [
    {
      "type": "URL",
      "url": {
        "base_url": "https://www.nxcloud.com/{{1}}",
        "url_suffix_example": "document"
      }
    }
  ]
}
```

### 动态网址按钮 + 电话号码按钮

```json
{
  "name": "fraud_alert_0921",
  "language": "en",
  "category": "UTILITY",
  "library_template_name": "fraud_alert_1",
  "components": [],
  "library_template_button_inputs": [
    {
      "type": "PHONE_NUMBER",
      "phone_number": "+8613320237446"
    },
    {
      "type": "URL",
      "url": {
        "base_url": "https://www.nxcloud.com/{{1}}",
        "url_suffix_example": "document"
      }
    }
  ]
}
```

### 无按钮模板

```json
{
  "name": "fraud_alert_09213",
  "language": "en",
  "category": "UTILITY",
  "library_template_name": "fraud_alert_1",
  "components": []
}
```
