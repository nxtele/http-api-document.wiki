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
        },
        {
            "id": 73,
            "taskId": "f2e9535c-9169-4263-b8f1-02e77271201f",
            "nxUserId": 7051,
            "tenantId": 123,
            "saasUserId": 203,
            "userTaskId": "",
            "autoFlowId": 158,
            "autoFlowName": null,
            "taskStatus": 5,
            "pauseReason": null,
            "taskName": "update_task_name_xxx",
            "taskDesc": "update_task_desc_xxx",
            "taskKeep": 0,
            "startupType": 3,
            "startupAt": 0,
            "shutdownAt": null,
            "startupBy": "",
            "routeId": "CJq6rtX2lg",
            "zoneSecond": 28800,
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
            "createTs": 1731651829,
            "version": 1,
            "lastUpdateTs": "2024-12-11T10:20:09",
            "statInfo": {
                "id": 71,
                "taskId": "f2e9535c-9169-4263-b8f1-02e77271201f",
                "autoFlowId": 158,
                "answerOrderCount": 0,
                "finishOrderCount": 0,
                "totalOrderCount": 13,
                "dialedOrderCount": 0,
                "totalCallElapsed": 0,
                "answerCallCount": 0,
                "totalCallCount": 0,
                "manualElapsed": 0,
                "manualAnswerCount": 0,
                "manualFailCount": 0,
                "createTs": 1731651829,
                "version": 0,
                "lastUpdateTs": "2024-11-15T14:23:44",
                "answerRate": null,
                "dialProgress": "0.00%",
                "finishRate": "0.00%",
                "manualAnswerRate": null,
                "avgCallDuration": null,
                "avgManualDuration": null
            },
            "orderMaxCall": null,
            "replayInterval": null
        },
        {
            "id": 72,
            "taskId": "9a6aabaf-5cc4-4c57-a5d7-34b4a0c23f5f",
            "nxUserId": 7051,
            "tenantId": 123,
            "saasUserId": 203,
            "userTaskId": "",
            "autoFlowId": 158,
            "autoFlowName": null,
            "taskStatus": 2,
            "pauseReason": null,
            "taskName": "task_name_1",
            "taskDesc": "这是个描述1222",
            "taskKeep": 1,
            "startupType": 3,
            "startupAt": 0,
            "shutdownAt": null,
            "startupBy": "",
            "routeId": "CJq6rtX2lg",
            "zoneSecond": 28800,
            "weekDay": "1,2,3,4,5,6,7",
            "firstFifteen": "0,1,2,3,4,5,6,7",
            "secondFifteen": "0,1,2,3,4,5,6,7",
            "thirdFifteen": "0,1,2,3,4,5,6,7",
            "fourthFifteen": "0,1,2,3,4,5,6,7",
            "maxCall": 0,
            "importType": 0,
            "funcFlag": 0,
            "maxRingTime": 0,
            "strategyId": "",
            "agentGroupId": "",
            "taskCallbackUrl": "",
            "createTs": 1731651731,
            "version": 0,
            "lastUpdateTs": "2024-11-15T14:22:08",
            "statInfo": {
                "id": 70,
                "taskId": "9a6aabaf-5cc4-4c57-a5d7-34b4a0c23f5f",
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
                "createTs": 1731651733,
                "version": 0,
                "lastUpdateTs": "2024-11-15T14:22:08",
                "answerRate": null,
                "dialProgress": null,
                "finishRate": null,
                "manualAnswerRate": null,
                "avgCallDuration": null,
                "avgManualDuration": null
            },
            "orderMaxCall": null,
            "replayInterval": null
        },
        {
            "id": 63,
            "taskId": "48256c03-63d9-456a-9e25-82d5dfebb223",
            "nxUserId": 7051,
            "tenantId": 123,
            "saasUserId": 203,
            "userTaskId": "",
            "autoFlowId": 158,
            "autoFlowName": null,
            "taskStatus": 2,
            "pauseReason": null,
            "taskName": "task_name_new5",
            "taskDesc": "这是个描述1222",
            "taskKeep": 1,
            "startupType": 3,
            "startupAt": 28000,
            "shutdownAt": null,
            "startupBy": "",
            "routeId": "CJq6rtX2lg",
            "zoneSecond": 28000,
            "weekDay": "1,2,3,4,5,6,7",
            "firstFifteen": "0,1,2,3,4,5,6,7",
            "secondFifteen": "0,1,2,3,4,5,6,7",
            "thirdFifteen": "0,1,2,3,4,5,6,7",
            "fourthFifteen": "0,1,2,3,4,5,6,7",
            "maxCall": 0,
            "importType": 0,
            "funcFlag": 0,
            "maxRingTime": 0,
            "strategyId": "",
            "agentGroupId": "",
            "taskCallbackUrl": "",
            "createTs": 1731568843,
            "version": 0,
            "lastUpdateTs": "2024-11-14T15:20:38",
            "statInfo": {
                "id": 61,
                "taskId": "48256c03-63d9-456a-9e25-82d5dfebb223",
                "autoFlowId": 158,
                "answerOrderCount": 0,
                "finishOrderCount": 0,
                "totalOrderCount": 10,
                "dialedOrderCount": 0,
                "totalCallElapsed": 0,
                "answerCallCount": 0,
                "totalCallCount": 0,
                "manualElapsed": 0,
                "manualAnswerCount": 0,
                "manualFailCount": 0,
                "createTs": 1731568844,
                "version": 0,
                "lastUpdateTs": "2024-11-14T15:20:38",
                "answerRate": null,
                "dialProgress": "0.00%",
                "finishRate": "0.00%",
                "manualAnswerRate": null,
                "avgCallDuration": null,
                "avgManualDuration": null
            },
            "orderMaxCall": null,
            "replayInterval": null
        },
        {
            "id": 62,
            "taskId": "1e60189b-8637-44a3-84c6-281728bf7257",
            "nxUserId": 7051,
            "tenantId": 123,
            "saasUserId": 203,
            "userTaskId": "",
            "autoFlowId": 158,
            "autoFlowName": null,
            "taskStatus": 2,
            "pauseReason": null,
            "taskName": "task_name_new4",
            "taskDesc": "这是个描述1222",
            "taskKeep": 1,
            "startupType": 3,
            "startupAt": 28000,
            "shutdownAt": null,
            "startupBy": "",
            "routeId": "CJq6rtX2lg",
            "zoneSecond": 28000,
            "weekDay": "1,2,3,4,5,6,7",
            "firstFifteen": "0,1,2,3,4,5,6,7",
            "secondFifteen": "0,1,2,3,4,5,6,7",
            "thirdFifteen": "0,1,2,3,4,5,6,7",
            "fourthFifteen": "0,1,2,3,4,5,6,7",
            "maxCall": 0,
            "importType": 0,
            "funcFlag": 0,
            "maxRingTime": 0,
            "strategyId": "",
            "agentGroupId": "",
            "taskCallbackUrl": "",
            "createTs": 1731568738,
            "version": 0,
            "lastUpdateTs": "2024-11-14T15:18:53",
            "statInfo": {
                "id": 60,
                "taskId": "1e60189b-8637-44a3-84c6-281728bf7257",
                "autoFlowId": 158,
                "answerOrderCount": 0,
                "finishOrderCount": 0,
                "totalOrderCount": 10,
                "dialedOrderCount": 0,
                "totalCallElapsed": 0,
                "answerCallCount": 0,
                "totalCallCount": 0,
                "manualElapsed": 0,
                "manualAnswerCount": 0,
                "manualFailCount": 0,
                "createTs": 1731568739,
                "version": 0,
                "lastUpdateTs": "2024-11-14T15:18:53",
                "answerRate": null,
                "dialProgress": "0.00%",
                "finishRate": "0.00%",
                "manualAnswerRate": null,
                "avgCallDuration": null,
                "avgManualDuration": null
            },
            "orderMaxCall": null,
            "replayInterval": null
        },
        {
            "id": 61,
            "taskId": "4da9d1db-f742-488f-bb07-6cf7a2c39768",
            "nxUserId": 7051,
            "tenantId": 123,
            "saasUserId": 203,
            "userTaskId": "",
            "autoFlowId": 158,
            "autoFlowName": null,
            "taskStatus": 2,
            "pauseReason": null,
            "taskName": "task_name_new3",
            "taskDesc": "这是个描述1222",
            "taskKeep": 1,
            "startupType": 3,
            "startupAt": 28000,
            "shutdownAt": null,
            "startupBy": "",
            "routeId": "CJq6rtX2lg",
            "zoneSecond": 28000,
            "weekDay": "1,2,3,4,5,6,7",
            "firstFifteen": "0,1,2,3,4,5,6,7",
            "secondFifteen": "0,1,2,3,4,5,6,7",
            "thirdFifteen": "0,1,2,3,4,5,6,7",
            "fourthFifteen": "0,1,2,3,4,5,6,7",
            "maxCall": 0,
            "importType": 0,
            "funcFlag": 0,
            "maxRingTime": 0,
            "strategyId": "",
            "agentGroupId": "",
            "taskCallbackUrl": "",
            "createTs": 1731568339,
            "version": 0,
            "lastUpdateTs": "2024-11-14T15:15:02",
            "statInfo": {
                "id": 59,
                "taskId": "4da9d1db-f742-488f-bb07-6cf7a2c39768",
                "autoFlowId": 158,
                "answerOrderCount": 0,
                "finishOrderCount": 0,
                "totalOrderCount": 10,
                "dialedOrderCount": 0,
                "totalCallElapsed": 0,
                "answerCallCount": 0,
                "totalCallCount": 0,
                "manualElapsed": 0,
                "manualAnswerCount": 0,
                "manualFailCount": 0,
                "createTs": 1731568507,
                "version": 0,
                "lastUpdateTs": "2024-11-14T15:15:02",
                "answerRate": null,
                "dialProgress": "0.00%",
                "finishRate": "0.00%",
                "manualAnswerRate": null,
                "avgCallDuration": null,
                "avgManualDuration": null
            },
            "orderMaxCall": null,
            "replayInterval": null
        },
        {
            "id": 60,
            "taskId": "74cc73f2-2416-4fee-8076-55df62fbf0f7",
            "nxUserId": 7051,
            "tenantId": 123,
            "saasUserId": 203,
            "userTaskId": "",
            "autoFlowId": 158,
            "autoFlowName": null,
            "taskStatus": 2,
            "pauseReason": null,
            "taskName": "task_name_new2",
            "taskDesc": "这是个描述1222",
            "taskKeep": 1,
            "startupType": 3,
            "startupAt": 28000,
            "shutdownAt": null,
            "startupBy": "",
            "routeId": "CJq6rtX2lg",
            "zoneSecond": 28000,
            "weekDay": "1,2,3,4,5,6,7",
            "firstFifteen": "0,1,2,3,4,5,6,7",
            "secondFifteen": "0,1,2,3,4,5,6,7",
            "thirdFifteen": "0,1,2,3,4,5,6,7",
            "fourthFifteen": "0,1,2,3,4,5,6,7",
            "maxCall": 0,
            "importType": 0,
            "funcFlag": 0,
            "maxRingTime": 0,
            "strategyId": "",
            "agentGroupId": "",
            "taskCallbackUrl": "",
            "createTs": 1731567124,
            "version": 0,
            "lastUpdateTs": "2024-11-14T14:52:21",
            "statInfo": {
                "id": 58,
                "taskId": "74cc73f2-2416-4fee-8076-55df62fbf0f7",
                "autoFlowId": 158,
                "answerOrderCount": 0,
                "finishOrderCount": 0,
                "totalOrderCount": 10,
                "dialedOrderCount": 0,
                "totalCallElapsed": 0,
                "answerCallCount": 0,
                "totalCallCount": 0,
                "manualElapsed": 0,
                "manualAnswerCount": 0,
                "manualFailCount": 0,
                "createTs": 1731567146,
                "version": 0,
                "lastUpdateTs": "2024-11-14T14:52:21",
                "answerRate": null,
                "dialProgress": "0.00%",
                "finishRate": "0.00%",
                "manualAnswerRate": null,
                "avgCallDuration": null,
                "avgManualDuration": null
            },
            "orderMaxCall": null,
            "replayInterval": null
        },
        {
            "id": 59,
            "taskId": "b037034e-82ac-40a6-b31b-5b19ea6bbb05",
            "nxUserId": 7051,
            "tenantId": 123,
            "saasUserId": 203,
            "userTaskId": "",
            "autoFlowId": 158,
            "autoFlowName": null,
            "taskStatus": 2,
            "pauseReason": null,
            "taskName": "task_name_new1",
            "taskDesc": "这是个描述1222",
            "taskKeep": 1,
            "startupType": 3,
            "startupAt": 28000,
            "shutdownAt": null,
            "startupBy": "",
            "routeId": "CJq6rtX2lg",
            "zoneSecond": 28000,
            "weekDay": "1,2,3,4,5,6,7",
            "firstFifteen": "0,1,2,3,4,5,6,7",
            "secondFifteen": "0,1,2,3,4,5,6,7",
            "thirdFifteen": "0,1,2,3,4,5,6,7",
            "fourthFifteen": "0,1,2,3,4,5,6,7",
            "maxCall": 0,
            "importType": 0,
            "funcFlag": 0,
            "maxRingTime": 0,
            "strategyId": "",
            "agentGroupId": "",
            "taskCallbackUrl": "",
            "createTs": 1731567096,
            "version": 0,
            "lastUpdateTs": "2024-11-14T14:51:31",
            "statInfo": {
                "id": 57,
                "taskId": "b037034e-82ac-40a6-b31b-5b19ea6bbb05",
                "autoFlowId": 158,
                "answerOrderCount": 0,
                "finishOrderCount": 0,
                "totalOrderCount": 10,
                "dialedOrderCount": 0,
                "totalCallElapsed": 0,
                "answerCallCount": 0,
                "totalCallCount": 0,
                "manualElapsed": 0,
                "manualAnswerCount": 0,
                "manualFailCount": 0,
                "createTs": 1731567097,
                "version": 0,
                "lastUpdateTs": "2024-11-14T14:51:31",
                "answerRate": null,
                "dialProgress": "0.00%",
                "finishRate": "0.00%",
                "manualAnswerRate": null,
                "avgCallDuration": null,
                "avgManualDuration": null
            },
            "orderMaxCall": null,
            "replayInterval": null
        },
        {
            "id": 58,
            "taskId": "21ef6041-ff87-4d4c-9350-847d0554f2f5",
            "nxUserId": 7051,
            "tenantId": 123,
            "saasUserId": 203,
            "userTaskId": "",
            "autoFlowId": 158,
            "autoFlowName": null,
            "taskStatus": 2,
            "pauseReason": null,
            "taskName": "task_name_new",
            "taskDesc": "这是个描述1222",
            "taskKeep": 1,
            "startupType": 3,
            "startupAt": 28000,
            "shutdownAt": null,
            "startupBy": "",
            "routeId": "CJq6rtX2lg",
            "zoneSecond": 28000,
            "weekDay": "1,2,3,4,5,6,7",
            "firstFifteen": "0,1,2,3,4,5,6,7",
            "secondFifteen": "0,1,2,3,4,5,6,7",
            "thirdFifteen": "0,1,2,3,4,5,6,7",
            "fourthFifteen": "0,1,2,3,4,5,6,7",
            "maxCall": 0,
            "importType": 0,
            "funcFlag": 0,
            "maxRingTime": 0,
            "strategyId": "",
            "agentGroupId": "",
            "taskCallbackUrl": "",
            "createTs": 1731566745,
            "version": 0,
            "lastUpdateTs": "2024-11-14T14:45:41",
            "statInfo": {
                "id": 56,
                "taskId": "21ef6041-ff87-4d4c-9350-847d0554f2f5",
                "autoFlowId": 158,
                "answerOrderCount": 0,
                "finishOrderCount": 0,
                "totalOrderCount": 10,
                "dialedOrderCount": 0,
                "totalCallElapsed": 0,
                "answerCallCount": 0,
                "totalCallCount": 0,
                "manualElapsed": 0,
                "manualAnswerCount": 0,
                "manualFailCount": 0,
                "createTs": 1731566746,
                "version": 0,
                "lastUpdateTs": "2024-11-14T14:45:41",
                "answerRate": null,
                "dialProgress": "0.00%",
                "finishRate": "0.00%",
                "manualAnswerRate": null,
                "avgCallDuration": null,
                "avgManualDuration": null
            },
            "orderMaxCall": null,
            "replayInterval": null
        },
        {
            "id": 57,
            "taskId": "e7db8793-0200-419d-8ca7-99c4017e7216",
            "nxUserId": 7051,
            "tenantId": 123,
            "saasUserId": 203,
            "userTaskId": "",
            "autoFlowId": 158,
            "autoFlowName": null,
            "taskStatus": 2,
            "pauseReason": null,
            "taskName": "task_name_name",
            "taskDesc": "这是个描述1222",
            "taskKeep": 1,
            "startupType": 3,
            "startupAt": 28000,
            "shutdownAt": null,
            "startupBy": "",
            "routeId": "CJq6rtX2lg",
            "zoneSecond": 28000,
            "weekDay": "1,2,3,4,5,6,7",
            "firstFifteen": "0,1,2,3,4,5,6,7",
            "secondFifteen": "0,1,2,3,4,5,6,7",
            "thirdFifteen": "0,1,2,3,4,5,6,7",
            "fourthFifteen": "0,1,2,3,4,5,6,7",
            "maxCall": 0,
            "importType": 0,
            "funcFlag": 0,
            "maxRingTime": 0,
            "strategyId": "",
            "agentGroupId": "",
            "taskCallbackUrl": "",
            "createTs": 1731407510,
            "version": 0,
            "lastUpdateTs": "2024-11-12T18:31:43",
            "statInfo": {
                "id": 55,
                "taskId": "e7db8793-0200-419d-8ca7-99c4017e7216",
                "autoFlowId": 158,
                "answerOrderCount": 0,
                "finishOrderCount": 0,
                "totalOrderCount": 10,
                "dialedOrderCount": 0,
                "totalCallElapsed": 0,
                "answerCallCount": 0,
                "totalCallCount": 0,
                "manualElapsed": 0,
                "manualAnswerCount": 0,
                "manualFailCount": 0,
                "createTs": 1731407510,
                "version": 0,
                "lastUpdateTs": "2024-11-12T18:31:43",
                "answerRate": null,
                "dialProgress": "0.00%",
                "finishRate": "0.00%",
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
















































































































































































































































































































