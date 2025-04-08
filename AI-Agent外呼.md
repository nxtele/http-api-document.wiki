# AI Agent外呼
查询AI Agent外呼任务
- URL：`https://xxxxxxxx/saas/openapi/call/task/page`
- Method：`GET`
- Content-Type：`application/json`
- 需要鉴权：`是`


## 请求参数

### header参数：

| **参数名** | **类型** | **必选** | **示例值**               | **说明**                                                 |
| ------------ | ------------ | ------------ | -------------------------------- | ------------------------------------------------------------ |
| accessKey    | String       | 是           | fme2na3kdi3ki                    | 用户身份标识                                                 |
| ts           | String       | 是           | 1655710885431                    | 当前请求的时间戳（单位是毫秒），牛信服务端允许用户端请求最大时间误差为60秒 |
| bizType      | String       | 是           | 6                                | 业务类型，取固定值“6”                      |
| action       | String       | 是           | ai                               | 业务操作，取固定值“ai”                     |
| sign         | String       | 是           | 6e9506557d1f289501d333ee2c365826 | API入参参数签名 查看公共约定 |

### 请求参数：

参数名 | 类型 | 必选 | 示例值 | 说明
-- | -- | -- | -- | --
taskName | string | 否 | "营销任务-2023" | 任务名称
taskStatus | integer | 否 | 1 | 任务状态：0-已删除，1-准备就绪，2-进行中，3-已完成，4-失败，5-已暂停，6-余额不足暂停
createStartTs | integer | 否 | 1672502400 | 创建开始时间戳(秒)
createEndTs | integer | 否 | 1672588800 | 创建结束时间戳（秒）
minCallsAnsweredRate | double | 否 | 50.0 | 最小接通率，范围0.0-100.0
maxCallsAnsweredRate | double | 否 | 100.0 | 最大接通率，范围0.0-100.0
minTaskTotalQuantity | integer | 否 | 100 | 最小任务总量
maxTaskTotalQuantity | integer | 否 | 1000 | 最大任务总量
pageNumber | integer | 是 | 1 | 页码，默认1
pageSize | integer | 是 | 10 | 每页大小，默认10，最大1000



### 请求示例
body（application/json） 参数：
```json

{
    "code": 0,
    "message": null,
    "traceId": null,
    "total": 20,
    "page_number": 1,
    "page_size": 10,
    "list": [
        {
            "id": 74,
            "taskId": "52145b00-abc9-4a87-94c2-ed1e1e42ec1c",
            "nxUserId": 7051,
            "tenantId": 123,
            "saasUserId": 203,
            "userTaskId": "",
            "autoFlowId": 158,
            "autoFlowName": null,
            "taskStatus": 5,
            "pauseReason": null,
            "taskName": "update_task_name_xxx1",
            "taskDesc": "update_task_desc_xxx2",
            "taskKeep": 0,
            "startupType": 2,
            "startupAt": 1731581880,
            "shutdownAt": null,
            "startupBy": "",
            "routeId": "CJq6rtX2lg",
            "zoneSecond": 3600,
            "weekDay": "1,2,3,4,5,6",
            "firstFifteen": "0,1,2,3,4,5,6,7,8,9,10,11",
            "secondFifteen": "0,1,2,3,4,5,6,7,8,9,10,11",
            "thirdFifteen": "0,1,2,3,4,5,6,7,8,9,10,11",
            "fourthFifteen": "0,1,2,3,4,5,6,7,8,9,10,11",
            "maxCall": 0,
            "importType": 0,
            "funcFlag": 0,
            "maxRingTime": 0,
            "strategyId": "",
            "agentGroupId": "",
            "taskCallbackUrl": "",
            "createTs": 1731663717,
            "version": 2,
            "lastUpdateTs": "2024-12-09T14:36:56",
            "statInfo": {
                "id": 72,
                "taskId": "52145b00-abc9-4a87-94c2-ed1e1e42ec1c",
                "autoFlowId": 158,
                "answerOrderCount": 0,
                "finishOrderCount": 0,
                "totalOrderCount": 0,
                "dialedOrderCount": 0,
                "totalCallElapsed": 0,
                "answerCallCount": 0,
                "totalCallCount": 0,
                "manualElapsed": 0,
                "manualAnswerCount": 0,
                "manualFailCount": 0,
                "createTs": 1731663717,
                "version": 0,
                "lastUpdateTs": "2024-11-15T17:41:51",
                "answerRate": null,
                "dialProgress": null,
                "finishRate": null,
                "manualAnswerRate": null,
                "avgCallDuration": null,
                "avgManualDuration": null
            },
            "orderMaxCall": null,
            "replayInterval": null
        }  
    ],
    "ext": null,
    "empty": false,
    "notEmpty": true,
    "totalPages": 20
}







```

## 响应参数

参数名 | 类型 | 说明
-- | -- | --
code | Integer | 结果编码
data | JsonObject | 请求结果
message | String | 请求结果说明
traceId | String | 链路追踪ID

## 响应示例

### 成功示例
```json
{
	"code": 0,
	"message": "",
	"data": "",
	"traceId": "56bf81643292cd6a89ecde64ae00db13"
}
```
















































































































































































































































































































