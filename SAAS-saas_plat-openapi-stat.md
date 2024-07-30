# 对话分析接口
通过API获取模板消息列表
- URL：`https://api.nxcloud.com/saas/openapi/stat/query?page_number={page_number}&page_size={page_size}&start_date={start_date}&end_date={end_date}&tenant_id={tenant_id}&appkey={appkey}&dimension={dimension}&user_name={user_name}&user_group_name={user_group_name}&type={type}&response_type={response_type}`
- Method：`GET`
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
| sign         | String       | 是           | 6e9506557d1f289501d333ee2c365826 | API入参参数签名，公共约定 |

### parameter 参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
tenant_id | Long| 是 | 1| 租户ID
appkey| String| 是 | pem28kje | 应用appkey
page_number| integer| 是 | 1| 页数
page_size| integer| 是 | 10| 每页个数
start_date| String | 是|开始查询日期 | 格式为yyyy-mm-dd 
end_date| String | 是|截止查询日期 | 格式为yyyy-mm-dd (时间查询范围不能超过3个月)
dimension| integer| 是|统计维度 | 统计维度, 0: 客服, 1: 客服组, 2: 机器人
type| integer| 是|时间维度 | 时间维度 0:天，1:小时
user_name| String | 否|搜索用户名称 | 
user_group_name| String | 否|搜索分组名称 | 
response_type| integer| 否|响应类型 | 1:5分钟，2:1小时，3:12小时，4:24小时 (默认为1小时)

 **返回参数说明** 

| 参数名    | 类型    | 说明                                       |
| :-------- | :------ | ------------------------------------------ |
| data      | array[data JsonObject]| 请求结果                                   |
| message| string  | 请求结果说明                               |
| code      | integer | 结果编码                                   |

**data**

| 参数名    | 类型    |           说明                            | 
| :-------- | :------ | :------------------------------------------ |
| id| Long| 对话分析id  |
| user_id| Long| 用户id  | 
| user_name| String | 用户名称       | 
| user_email| String | 用户邮箱      | 
| user_group_id| Long| 分组id  | 
| user_group_name| String | 分组名称       |
| created_at| String | 模板创建时间       |
| conversation_count| Long| 接入会话数       |
| conversation_end_count| Long|结束会话数       |
| message_count| Long|消息总数      |
| message_user_count| Long|客服消息数      |
| message_customer_count| Long|客户消息数      |
| single_conversation_max_count| Long|单会话消息数最大值     |
| single_conversation_avg_count| Long|单会话消息平均值      |
| conversation_max_duration| Long|会话时长最大值      |
| conversation_avg_duration| Long|会话时长平均值      |
| intera_count| Long|处理对话数      |
| first_response_count| Long|首次响应数量      |
| first_response_duration| Long|首次响应时长      |
| first_response_rate| double|首次响应率      |
| response_count| Long|响应数量      |
| response_duration| Long|响应时长      |
| response_rate| double|响应率      |

#### 响应示例
```json
{
    "code": 0,
    "message": "",
    "data": {
        "list": [
            {
                "id": 0,
                "user_id": 0,
                "user_name": "",
                "user_email": "",
                "user_group_id": 0,
                "user_group_name": "",
                "created_at": "",
                "conversation_count": 0,
                "conversation_end_count": 0,
                "message_count": 0,
                "message_user_count": 0,
                "message_customer_count": 0,
                "single_conversation_max_count": 0,
                "single_conversation_avg_count": 0,
                "conversation_max_duration": 0,
                "conversation_avg_duration": 0,
                "intera_count": 0,
                "first_response_count": 0,
                "first_response_duration": 0,
                "first_response_rate": 0,
                "response_count": 0,
                "response_duration": 0,
                "response_rate": 0
            }
        ],
        "total": 1,
        "has_next_page": false
    },
    "traceId": "16f9ca88e70844a8a088f9a4a3806e5e"
}
```


## 响应码说明

code | message | 解决办法
-- | -- | --
0 | 请求成功 | 
-1 | 请求失败 | 请联系技术人员排除问题
1000~100X | 鉴权问题 | 详情查看API鉴权部分
21058 | 参数异常 | tenant_id 必填
21060 | 参数异常 | business_phone 必填
22041 | 业务异常 | 云平台发送失败
22042 | 业务异常 | 发送WhatsApp信息失败
22049 | 业务异常 | business_phone={0}的商户不存在
22070 | 业务异常 | 按钮个数最多只能创建3个
22089 | 业务异常 | 号码不可用(No Core App)
22090 | 业务异常 | 非法的号码
22092 | 业务异常 | 不存在语言包: {0}
22216 | 业务异常 | 按钮名称不能为空

































































































































































































































































































