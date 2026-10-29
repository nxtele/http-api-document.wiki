# 查询客户列表
查询客户
- 香港环境：`https://api-hk.nxlink.ai/saas/cdp/openapi/customers/query`
- 印尼环境：`https://api-idn.nxlink.ai/saas/cdp/openapi/customers/query`
- 智利环境：`https://chl-api.nxlink.ai/saas/cdp/openapi/customers/query`
- Method：`POST`
- Content-Type：`application/json`
- 需要鉴权：`是`


## 请求参数

### header参数：

| **参数名** | **类型** | **必选** | **示例值**                       | **说明**                                                     |
| ---------- | -------- | -------- | -------------------------------- | ------------------------------------------------------------ |
| accessKey  | String   | 是       | fme2na3kdi3ki                    | 用户身份标识                                                 |
| ts         | String   | 是       | 1655710885431                    | 当前请求的时间戳（单位是毫秒），牛信服务端允许用户端请求最大时间误差为60秒 |
| bizType    | String   | 是       | 2                                | WhatsApp业务类型，取固定值“2”                                |
| action     | String   | 是       | mt                               | WhatsApp业务操作，取固定值“mt”                               |
| sign       | String   | 是       | 6e9506557d1f289501d333ee2c365826 | API入参参数签名 查看公共约定                                 |

### body参数：

| 参数名             | 类型                   | 必选 | 示例值              | 说明                                                         |
| ------------------ | ---------------------- | ---- | ------------------- | ------------------------------------------------------------ |
| tenant_id          | integer                | 是   | 123                 | 租户id                                                       |
| app_key            | string                 | 是   | 46oKF=os            | appkey                                                       |
| start_time         | string                 | 否   | 2024-05-07 00:00:00 | 开始时间                                                     |
| end_time           | string                 | 否   | 2024-05-08 00:00:00 | 结束时间                                                     |
| tags               | array[data JsonObject] | 否   |                     | 标签id                                                       |
| his_tags           | array[data JsonObject] | 否   |                     | 历史标签id                                                   |
| source_type        | Integer                | 否   | 1                   | 来源 0: 未知, 1: 新增, 2: excel导入, 3: 客户主动发起, 4: 短信群发, 5: 语音群发, 6: 第三方API, 7: callbot, 8: 客户发起-呼叫中心, 9: 邮箱渠道, 10: 表单新增, 11: 客户主动发起, 12: 客户发起-Viber, 13: 客户发起-Messenger, 14: 客户发起-Instagram, 15: 客户发起-Line |
| name               | string                 | 否   | test                | first_name                                                   |
| tags_logic_type    | string                 | 否   | and                 | tags列表逻辑类型。"and",且; "or",或; 不选择时传空串""        |
| source_channel_key | string                 | 否   | xx                  | 来源通道                                                     |
| sms_phone          | string                 | 否   | 8618593272678       | 手机号                                                       |
| whatsApp_phone     | string                 | 否   | 8618593272678       | WhatsApp手机号码                                             |
| whatsapp_bsuid     | string                 | 否   | CN.1212711290902357 | WhatsApp BSUID                                               |
| email              | string                 | 否   | xxx@nxcloud.com     | email                                                        |
| viber_phone        | string                 | 否   | 8618593272678       | viber                                                        |
| after              | Long                   | 否   | 693324              | 向后分页游标值                                               |
| before             | Long                   | 否   | 693324              | 向前分页游标值                                               |
| limit              | Long                   | 是   | 25                  | 每页大小，范围1-50                                           |

- data 参数：

| 参数名   | 类型   | 必选 | 示例值 | 说明     |
| -------- | ------ | ---- | ------ | -------- |
| id       | Long   | 是   | -      | 标签id   |
| tag_name | String | 是   | -      | 标签名称 |


#### 消息类型
- paging参数：

| 参数名   | 类型 | 必选 | 示例值 | 说明                                                     |
| -------- | ---- | ---- | ------ | -------------------------------------------------------- |
| after    | Long | 是   | -      | 这是指向已返回的数据页面末尾的游标。                     |
| before   | Long | 是   | -      | 这是指向已返回的数据页面开头的游标。                     |
| previous | Long | 否   | -      | 上一页数据的开始游标。如果为null，则显示的是第一页数据   |
| next     | Long | 否   | -      | 下一页数据的开始游标。如果为null，则显示的是最后一页数据 |



- customers参数：

| 参数名             | 类型    | 必选 | 示例值              | 说明                                                         |
| ------------------ | ------- | ---- | ------------------- | ------------------------------------------------------------ |
| id                 | Long    | 是   | 1021110718827683840 | 客户id，游标值                                               |
| first_name         | String  | 否   | simon               | 姓                                                           |
| last_name          | String  | 否   | kang                | 名                                                           |
| full_name          | String  | 否   | simon kang          | 姓名                                                         |
| sms_phone          | String  | 否   | 8618593271111       | 短信手机号                                                   |
| whatsApp_phone     | String  | 否   | 8618593271111       | whatsApp_phone手机号                                         |
| whatsapp_bsuid     | String  | 否   | CN.1212711290902357 | WhatsApp BSUID                                               |
| viber_phone        | String  | 否   | 8618593271111       | viber_phone手机号                                            |
| line               | String  | 否   | xxx                 | line号                                                       |
| messenger          | String  | 否   | xxx                 | messenger号                                                  |
| instagram          | String  | 否   | xxx                 | instagram号                                                  |
| email              | String  | 否   | xxx                 | 邮箱                                                         |
| country            | String  | 否   | CN                  | 国家                                                         |
| birthday           | String  | 否   | 2024-08-01          | 生日                                                         |
| remark             | String  | 否   | xxx                 | 备注                                                         |
| source_type        | Integer | 否   | 1                   | 来源 0: 未知, 1: 新增, 2: excel导入, 3: 客户主动发起, 4: 短信群发, 5: 语音群发, 6: 第三方API, 7: callbot, 8: 客户发起-呼叫中心, 9: 邮箱渠道, 10: 表单新增, 11: 客户主动发起, 12: 客户发起-Viber, 13: 客户发起-Messenger, 14: 客户发起-Instagram, 15: 客户发起-Line |
| source_channel_key | string  | 否   | xx                  | 来源通道                                                     |
| gender             | Integer | 否   | 0                   | 0 女 1 男                                                    |
| created_at         | String  | 是   | 2024-07-19T17:29:27 | 创建时间                                                     |
| updated_at         | String  | 是   | 2024-07-19T17:29:27 | 更新时间                                                     |
| status             | Integer | 否   | 1                   | 状态（0禁用、1启用）                                         |
| whatApp_subscribe  | String  | 否   | 1                   | 是否订阅whatsApp                                             |
| sms_subscribe      | String  | 否   | 1                   | 是否订阅sms                                                  |
| customize_field    | String  | 否   | 1                   | 自定义字段                                                   |
| tenant_id          | Long    | 是   | 1                   | 所属租户                                                     |
| weight             | Long    | 否   | 1                   | 客户等级                                                     |
| web                | String  | 否   | https://example.com | WebChat客户发起会话的网站URL                                 |
## 请求示例

### 批量发送请求示例
body（application/json） 参数：
```json
{
    "tenant_id": 123,
    "limit": 5,
    "after": 1022100838976413697,
    "whatsApp_phone": "861360301975912",
    "whatsapp_bsuid": "CN.1212711290902357",
    "app_key": "8eos"
}
```

## 响应参数

| 参数名  | 类型       | 说明         |
| ------- | ---------- | ------------ |
| code    | Integer    | 结果编码     |
| data    | JsonObject | 请求结果     |
| message | String     | 请求结果说明 |
| traceId | String     | 链路追踪ID   |

## 响应示例

### 成功示例
```json
{
    "code": 0,
    "message": null,
    "traceId": "44988d9de672422b920182d6960de0a0",
    "data": {
        "paging": {
            "after": 1021110718827683840,
            "before": 1021110718827683840,
            "previous": null,
            "next": null
        },
        "customer_list": [
            {
                "id": 1021110718827683840,
                "first_name": "Simon",
                "last_name": null,
                "full_name": "Simon",
                "sms_phone": null,
                "whatsApp_phone": "861360301975912",
                "whatsapp_bsuid": "CN.1212711290902357",
                "viber_phone": null,
                "line": null,
                "messenger": null,
                "instagram": null,
                "email": null,
                "country": "CN",
                "birthday": null,
                "remark": null,
                "source_type": 3,
                "source_channel_key": "18506008399",
                "gender": null,
                "created_at": "2024-07-19T17:29:27",
                "status": 1,
                "updated_at": "2024-07-30T17:56:39",
                "web": "https://www.example.com",
                "tags": [
                    {
                        "id": 27237,
                        "user_id": 195,
                        "tenant_id": 123,
                        "group_id": 0,
                        "group_name": null,
                        "tag_name": "test",
                        "note": "",
                        "created_at": "2023-02-15T16:45:30",
                        "updated_at": "2023-02-15T16:45:30",
                        "customer_id": 1021110718827683840
                    }
                ],
                "whatApp_subscribe": "1",
                "sms_subscribe": "1",
                "customize_field": "{\"customize_4_52\": [\"1\"]}",
                "tenant_id": 123,
                "weight": 5
            }
        ]
    }
}
```