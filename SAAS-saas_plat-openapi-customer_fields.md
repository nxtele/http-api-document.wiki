# 查询客户字段
查询客户字段
- 香港环境：`https://api-hk.nxlink.ai/saas/cdp/openapi/customers/fields`
- 印尼环境：`https://api-idn.nxlink.ai/saas/cdp/openapi/customers/fields`
- 智利环境：`https://chl-api.nxlink.ai/saas/cdp/openapi/customers/fields`
- Method：`get`
- Content-Type：`application/json`
- 需要鉴权：`是`

## 请求参数

### header参数：

| **参数名** | **类型** | **必选** | **示例值**               | **说明**                                                 |
| ------------ | ------------ | ------------ | -------------------------------- | ------------------------------------------------------------ |
| accessKey    | String       | 是           | fme2na3kdi3ki                    | 用户身份标识                                                 |
| ts           | String       | 是           | 1655710885431                    | 当前请求的时间戳（单位是毫秒），牛信服务端允许用户端请求最大时间误差为60秒 |
| bizType      | String       | 是           | 2                                | WhatsApp业务类型，取固定值“2”                      |
| action       | String       | 是           | mt                               | WhatsApp业务操作，取固定值“mt”                     |
| sign         | String       | 是           | 6e9506557d1f289501d333ee2c365826 | API入参参数签名，参考公共约定 |

### Params参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
tenant_id| integer| 是 | 123| 租户id
app_key| string| 是 | Lfap8mE| appkey
is_preset| boolean| 否 |-| 非必须，true：系统预置，false：非系统预置，不传展示全部



## 响应参数

参数名 | 类型 | 说明
-- | -- | --
code | Integer | 结果编码
data | array| 请求结果
message | String | 请求结果说明
traceId | String | 链路追踪ID

- data array参数：

参数名 | 类型 | 说明
-- | -- | --
id| Integer| id
tenantId| Integer| 租户id
name| String | 字段名称
display_name| String | 显示名称
display_en_name| String | 显示英文名称
is_display| Boolean | 是否显示
field_type| Integer| 字段类型
required| Boolean | 是否必填
sequence| String | 字段顺序
remark| String | 备注
field_type_info| String | 字段类型定义信息
is_preset| Boolean | 是否系统预置 true：系统预置，false：非系统预置





## 响应示例

### 成功示例
```json
{
    "code": 0,
    "message": "",
    "data": [
        {
            "id": 4071,
            "tenantId": 144,
            "name": "first_name",
            "required": false,
            "sequence": 1,
            "remark": null,
            "display_name": "First Name",
            "display_en_name": "First Name",
            "is_display": true,
            "field_type": 1,
            "field_type_info": null,
            "is_preset": true
        },
        {
            "id": 4072,
            "tenantId": 144,
            "name": "last_name",
            "required": false,
            "sequence": 2,
            "remark": null,
            "display_name": "Last Name",
            "display_en_name": "Last Name",
            "is_display": false,
            "field_type": 1,
            "field_type_info": null,
            "is_preset": true
        },
        {
            "id": 4073,
            "tenantId": 144,
            "name": "sms_phone",
            "required": false,
            "sequence": 3,
            "remark": null,
            "display_name": "手机号码",
            "display_en_name": "Phone Number",
            "is_display": true,
            "field_type": 1,
            "field_type_info": null,
            "is_preset": true
        },
        {
            "id": 4074,
            "tenantId": 144,
            "name": "whats_app_phone",
            "required": false,
            "sequence": 4,
            "remark": null,
            "display_name": "WhatsApp",
            "display_en_name": "WhatsApp",
            "is_display": true,
            "field_type": 1,
            "field_type_info": null,
            "is_preset": true
        },
        {
            "id": 4075,
            "tenantId": 144,
            "name": "email",
            "required": false,
            "sequence": 5,
            "remark": null,
            "display_name": "邮箱",
            "display_en_name": "Email",
            "is_display": true,
            "field_type": 1,
            "field_type_info": null,
            "is_preset": true
        },
        {
            "id": 4076,
            "tenantId": 144,
            "name": "tags",
            "required": false,
            "sequence": 6,
            "remark": null,
            "display_name": "标签",
            "display_en_name": "Tag",
            "is_display": true,
            "field_type": 7,
            "field_type_info": null,
            "is_preset": true
        },
        {
            "id": 4077,
            "tenantId": 144,
            "name": "created_at",
            "required": false,
            "sequence": 7,
            "remark": null,
            "display_name": "创建时间",
            "display_en_name": "Updated at",
            "is_display": true,
            "field_type": 6,
            "field_type_info": "{\"formatter\": \"yyyy-MM-dd HH:mm:ss\"}",
            "is_preset": true
        },
        {
            "id": 4078,
            "tenantId": 144,
            "name": "updated_at",
            "required": false,
            "sequence": 8,
            "remark": null,
            "display_name": "更新时间",
            "display_en_name": "Created at",
            "is_display": true,
            "field_type": 6,
            "field_type_info": "{\"formatter\": \"yyyy-MM-dd HH:mm:ss\"}",
            "is_preset": true
        },
        {
            "id": 4079,
            "tenantId": 144,
            "name": "country",
            "required": false,
            "sequence": 9,
            "remark": null,
            "display_name": "国家",
            "display_en_name": "Country",
            "is_display": false,
            "field_type": 1,
            "field_type_info": null,
            "is_preset": true
        },
        {
            "id": 4080,
            "tenantId": 144,
            "name": "time_zone",
            "required": false,
            "sequence": 10,
            "remark": null,
            "display_name": "时区",
            "display_en_name": "Time Zone",
            "is_display": false,
            "field_type": 1,
            "field_type_info": null,
            "is_preset": true
        },
        {
            "id": 4081,
            "tenantId": 144,
            "name": "age",
            "required": false,
            "sequence": 11,
            "remark": null,
            "display_name": "年龄",
            "display_en_name": "Age",
            "is_display": false,
            "field_type": 1,
            "field_type_info": null,
            "is_preset": true
        },
        {
            "id": 4082,
            "tenantId": 144,
            "name": "birthday",
            "required": false,
            "sequence": 12,
            "remark": null,
            "display_name": "出生日期",
            "display_en_name": "The date of birth",
            "is_display": false,
            "field_type": 5,
            "field_type_info": "{\"formatter\": \"yyyy-MM-dd\"}",
            "is_preset": true
        },
        {
            "id": 4083,
            "tenantId": 144,
            "name": "gender",
            "required": false,
            "sequence": 13,
            "remark": null,
            "display_name": "性别",
            "display_en_name": "Gender",
            "is_display": false,
            "field_type": 3,
            "field_type_info": "[{\"id\": \"1\", \"name\": \"男\", \"i18nCode\": \"saas.plat.api.11156\"}, {\"id\": \"0\", \"name\": \"女\", \"i18nCode\": \"saas.plat.api.11188\"}]",
            "is_preset": true
        },
        {
            "id": 4136,
            "tenantId": 144,
            "name": "customize_1_13",
            "required": false,
            "sequence": 14,
            "remark": null,
            "display_name": "文本",
            "display_en_name": "文本",
            "is_display": true,
            "field_type": 1,
            "field_type_info": null,
            "is_preset": false
        },
        {
            "id": 4137,
            "tenantId": 144,
            "name": "customize_1_14",
            "required": false,
            "sequence": 15,
            "remark": null,
            "display_name": "自定义字段2",
            "display_en_name": "自定义字段2",
            "is_display": true,
            "field_type": 1,
            "field_type_info": null,
            "is_preset": false
        },
        {
            "id": 4138,
            "tenantId": 144,
            "name": "customize_1_15",
            "required": false,
            "sequence": 16,
            "remark": null,
            "display_name": "自定义字段 3",
            "display_en_name": "自定义字段 3",
            "is_display": true,
            "field_type": 1,
            "field_type_info": null,
            "is_preset": false
        },
        {
            "id": 4139,
            "tenantId": 144,
            "name": "customize_2_16",
            "required": false,
            "sequence": 17,
            "remark": null,
            "display_name": "数字",
            "display_en_name": "数字",
            "is_display": true,
            "field_type": 2,
            "field_type_info": null,
            "is_preset": false
        },
        {
            "id": 4140,
            "tenantId": 144,
            "name": "customize_3_17",
            "required": false,
            "sequence": 18,
            "remark": null,
            "display_name": "单选",
            "display_en_name": "单选",
            "is_display": true,
            "field_type": 3,
            "field_type_info": "[{\"id\": \"1\", \"name\": \"A\"}, {\"id\": \"2\", \"name\": \"B\"}, {\"id\": \"1682407283267\", \"name\": \"C\"}]",
            "is_preset": false
        },
        {
            "id": 4141,
            "tenantId": 144,
            "name": "customize_4_18",
            "required": false,
            "sequence": 19,
            "remark": null,
            "display_name": "多选",
            "display_en_name": "多选",
            "is_display": true,
            "field_type": 4,
            "field_type_info": "[{\"id\": \"1\", \"name\": \"A\"}, {\"id\": \"2\", \"name\": \"B\"}, {\"id\": \"1682407301578\", \"name\": \"C\"}]",
            "is_preset": false
        },
        {
            "id": 4142,
            "tenantId": 144,
            "name": "customize_5_19",
            "required": false,
            "sequence": 20,
            "remark": null,
            "display_name": "日期",
            "display_en_name": "日期",
            "is_display": true,
            "field_type": 5,
            "field_type_info": "{\"formatter\": \"yyyy-MM-dd\"}",
            "is_preset": false
        },
        {
            "id": 4143,
            "tenantId": 144,
            "name": "customize_6_20",
            "required": false,
            "sequence": 21,
            "remark": null,
            "display_name": "时间",
            "display_en_name": "时间",
            "is_display": true,
            "field_type": 6,
            "field_type_info": "{\"formatter\": \"yyyy-MM-dd HH:mm:ss\"}",
            "is_preset": false
        }
    ],
    "traceId": "148b351a19514993951c549dc7ddd077"
}
```
















































































































































































































































































































