# 查询客户字段接口
查询客户字段接口
- URL：`https://api.nxcloud.com/saas_plat/openapi/customer_fields`
- Method：`get`
- Content-Type：`application/json`
- 需要鉴权：`是`

## 鉴权机制

鉴权规则请参考地址：[API接口调用约定](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A)

## 请求参数

### header参数：

| **参数名** | **类型** | **必选** | **示例值**               | **说明**                                                 |
| ------------ | ------------ | ------------ | -------------------------------- | ------------------------------------------------------------ |
| accessKey    | String       | 是           | fme2na3kdi3ki                    | 用户身份标识                                                 |
| ts           | String       | 是           | 1655710885431                    | 当前请求的时间戳（单位是毫秒），牛信服务端允许用户端请求最大时间误差为60秒 |
| bizType      | String       | 是           | 2                                | WhatsApp业务类型，取固定值“2”                      |
| action       | String       | 是           | mt                               | WhatsApp业务操作，取固定值“mt”                     |
| sign         | String       | 是           | 6e9506557d1f289501d333ee2c365826 | API入参参数签名，[签名算法](https://github.com/nxtele/http-api-document/wiki/API接口调用约定) |

### Params参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
tenant_id| integer| 是 | 123| 租户id
is_preset| boolean| 否 |-| 非必须，true：系统预置，false：非系统预置，不传展示全部



## 响应参数

参数名 | 类型 | 说明
-- | -- | --
code | Integer | 结果编码
data | array| 请求结果
message | String | 请求结果说明
traceId | String | 链路追踪ID

- data array参数：



   /**
     * 显示英文名称
     */
    display_en_name?: string;
    /**
     * 显示名称
     */
    display_name?: string;
    /**
     * 字段类型
     */
    field_type?: number;
    /**
     * 字段类型定义信息
     */
    field_type_info?: string;
    /**
     * id
     */
    id: number;
    /**
     * 是否显示
     */
    is_display?: boolean;
    /**
     * 是否系统预置
     */
    is_preset?: boolean;
    /**
     * 字段名称
     */
    name?: string;
    /**
     * 备注
     */
    remark?: string;
    /**
     * 是否必填
     */
    required?: boolean;
    /**
     * 字段顺序
     */
    sequence?: number;
    /**
     * 租户id
     */
    tenantId: number;






参数名 | 类型 | 说明
-- | -- | --
display_en_name| String | 显示英文名称
display_en_name| String | 显示英文名称
display_en_name| String | 显示英文名称
display_en_name| String | 显示英文名称
display_en_name| String | 显示英文名称
display_en_name| String | 显示英文名称
display_en_name| String | 显示英文名称
display_en_name| String | 显示英文名称
display_en_name?: string









## 响应示例

### 成功示例
```json
{
    "code": "82",
    "message": "quis anim",
    "traceId": "66",
    "data": [
        {
            "id": 48,
            "tenantId": 36,
            "field_type": 49,
            "remark": "ut Excepteur cupidatat labore",
            "sequence": 9,
            "is_preset": true,
            "is_display": true,
            "display_en_name": "说最与般也料",
            "display_name": "日统则心率厂",
            "name": "细才然素间表",
            "required": false,
            "field_type_info": "do est ex eu"
        }
    ]
}
```
















































































































































































































































































































