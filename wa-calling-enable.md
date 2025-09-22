### 启用商户号码的calling能力 

使用此接口启用商户号码的calling能力。

### 接口

- URL：`https://api2.nxcloud.com/api/wa/calling/enable`
- Method：`POST`
- Content-Type：`application/json`
- 需要鉴权：`是`

## 鉴权机制

鉴权规则请参考地址：[API接口调用约定](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A)

## 请求参数

### header参数：

| **参数名** | **类型** | **必选** | **示例值**                       | **说明**                                                     |
| ---------- | -------- | -------- | -------------------------------- | ------------------------------------------------------------ |
| accessKey  | String   | 是       | fme2na3kdi3ki                    | 用户身份标识                                                 |
| ts         | String   | 是       | 1655710885431                    | 当前请求的时间戳（单位是毫秒），牛信服务端允许用户端请求最大时间误差为60秒 |
| bizType    | String   | 是       | 2                                | WhatsApp业务类型，取固定值"2"                                |
| action     | String   | 是       | mt                               | WhatsApp业务操作，取固定值"mt"                               |
| sign       | String   | 是       | 6e9506557d1f289501d333ee2c365826 | API入参参数签名，[签名算法](                                 |

### body参数：

| 参数名            | 类型          | 必选 | 示例值                                      | 说明                                                    |
| ----------------- | ------------- | ---- | ------------------------------------------- | ------------------------------------------------------- |
| appkey            | String        | 是   | pem28kje                                    | 应用appkey                                              |
| business_phone    | String        | 是   | 86133xxx                                    | 商户的WhatsApp号码，需要带国码。如86158xxxx1795         |
| line_tag          | String        | 是   | SINGAPORE                                   | 线路接入点标识                                          |
| icon_status       | Integer       | 是   | 1                                           | 是否显示通话图标  1=显示   0=隐藏                       |
| permission_status | Integer       | 是   | 1                                           | 是否提示呼叫权限请求    1启用,  0禁用                   |
| recording_status  | Integer       | 是   | 0                                           | 是否启用录音  1启用, 0禁用                              |
| hours_status      | Integer       | 是   | 0                                           | 是否定制业务时间 1启用 0禁用                            |
| hours_customize   | Object        | 否   |                                             | 定制业务时间  hours_status=1的情况下 必须有值，结构如下 |
| customer_sips     | Array[Object] | 是   | {"host":"34.56.78.90","port":8080,"type":1} | 客户SIP servers信息                                     |

#### customer_sips       Array[Object]

| 参数名 | 类型    | 必选 | 示例值  | 说明                                      |
| ------ | ------- | ---- | ------- | ----------------------------------------- |
| host   | String  | 是   | 4.4.4.4 | 服务器ip地址/域名地址【目前只支持ip地址】 |
| port   | Integer | 否   | 8080    | ip地址时必须指明端口                      |
| type   | Integer | 是   | 1       | 1=呼入&呼出  2=呼入 3=呼出                |

#### hours_customize   Object

定制业务时间  hours_status=1的情况下 必须有值，结构如下

| 参数名                 | 类型          | 必选 | 示例值                                                       | 说明                                   |
| ---------------------- | ------------- | ---- | ------------------------------------------------------------ | -------------------------------------- |
| status                 | String        | 是   | ENABLED                                                      | 固定值   ENABLED(启用)  DISABLED(禁用) |
| timezone_id            | String        | 是   | Etc/GMT-8                                                    | meta文档中支持的时区                   |
| weekly_operating_hours | Array[Object] | 是   | {"day_of_week":"MONDAY","open_time":"0400","close_time":"1020"} | 自定义周一至周日可接听时间段           |
| holiday_schedule       | Array[Object] | 否   |                                                              | 自定义假期不可接听时间段               |

#### weekly_operating_hours   Array[Object]

自定义周一至周日可接听时间段

- Maximum of 2 entries allowed per day of week
- `open_time` must be before `close_time`
- Overlapping entries not allowed

| 参数名      | 类型   | 必选 | 示例值 | 说明                                                         |
| ----------- | ------ | ---- | ------ | ------------------------------------------------------------ |
| day_of_week | String | 是   | MONDAY | The day of the week. Can take one of seven values: `"MONDAY"`, `"TUESDAY"`, `"WEDNESDAY"`, `"THURSDAY"`, `"FRIDAY"`, `"SATURDAY"`, `"SUNDAY"` |
| open_time   | String | 是   | 0400   | Times represented in 24 hour format, e.g. `"1130"` = 11:30AM |
| close_time  | String | 是   | 1020   | Times represented in 24 hour format, e.g. `"1130"` = 11:30AM |

#### holiday_schedule  Array[Object]

自定义假期不可接听时间段

An optional override to the weekly schedule.

Up to 20 overrides can be specified.

Note: If `holiday_schedule` is not passed in the request, then the existing `holiday_schedule` will be deleted and replaced with an empty schedule.

| 参数名     | 类型   | 必选 | 示例值     | 说明                                                         |
| ---------- | ------ | ---- | ---------- | ------------------------------------------------------------ |
| date       | String | 是   | 2025-02-10 | Date for which you want to specify the override.YYYY-MM-DD format. |
| start_time | String | 是   | 0400       | Times represented in 24 hour format, e.g. `"1130"` = 11:30AM |
| end_time   | String | 是   | 1020       | Times represented in 24 hour format, e.g. `"1130"` = 11:30AM |

#### 请求示例1

```json
{
  "appkey": "xxx",
  "business_phone": "xxx",
  "line_tag": "SINGAPORE",
  "icon_status": 1,
  "hours_status": 0,
  "permission_status": 0,
  "recording_status": 1,
  "customer_sips": [
    {
      "host": "34.56.78.90",
      "port": 8080,
      "type": 1
    },
    {
      "host": "4.4.4.4",
      "port": 3390,
      "type": 2
    }
  ]
}
```

#### 请求示例2  定制业务时间

```JSON
{
    "appkey": "XXX",
    "business_phone": "XXX",
    "line_tag":"SINGAPORE",
    "icon_status": 1,
    "hours_status": 1,
    "hours_customize": {
        "status": "ENABLED",
        "timezone_id": "Etc/GMT-8",
        "weekly_operating_hours": [
            {
                "day_of_week": "MONDAY",
                "open_time": "0400",
                "close_time": "1020"
            },
            {
                "day_of_week": "TUESDAY",
                "open_time": "0108",
                "close_time": "1020"
            },
            {
                "day_of_week": "THURSDAY",
                "open_time": "0108",
                "close_time": "1020"
            }
        ],
        "holiday_schedule": [
            {
                "date": "2025-10-01",
                "start_time": "0000",
                "end_time": "0259"
            },
            {
                "date": "2025-10-02",
                "start_time": "0400",
                "end_time": "0559"
            },
            {
                "date": "2025-10-03",
                "start_time": "0800",
                "end_time": "1759"
            },
            {
                "date": "2025-10-04",
                "start_time": "2000",
                "end_time": "2359"
            }
        ]
    },
    "permission_status": 1,
    "recording_status": 1,
    "customer_sips": [
    {
      "host": "34.56.78.90",
      "port": 8080,
      "type": 1
    },
    {
      "host": "4.4.4.4",
      "port": 3390,
      "type": 2
    }
  ]
}
```

### 响应参数

| 参数名  | 类型   | 示例值  | 说明 |
| ------- | ------ | ------- | ---- |
| code    | String | 0       |      |
| message | String | Success |      |
| data    | Object |         |      |

#### data Object

| 参数名  | 类型          | 示例值                            | 说明           |
| ------- | ------------- | --------------------------------- | -------------- |
| nx_sips | Array[Object] | {"outbound":"34.92.169.217:6030"} | nx sip对接信息 |

#### nx_sips  Array[Object]

| 参数名   | 类型   | 示例值             | 说明     |
| -------- | ------ | ------------------ | -------- |
| outbound | String | 34.92.169.217:6030 | outbound |

#### 响应示例1  

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "nx_sips": [
            {
                "outbound": "34.92.169.217:6030"
            },
            {
                "outbound": "35.198.204.114:6030"
            },
            {
                "outbound": "cli-ivp-cluster.nxcloud.com"
            }
        ],
        "business_phone": "xxx"
    },
    "traceId": "da42a443e13c4ce39bf14728180cd4cb"
}
```

#### 响应示例2   

```json
{
    "code": 10015,
    "message": "permission_status not in (0, 1)",
    "traceId": "33904fce3e5744e8bc842906967c202b"
}
```

#### 响应示例3   

```json
{
    "code": 10012,
    "message": "Wa calling setting fail (#10) Business initiated calls are not supported for the phone number country. Disable callback permission status if you want to enable only user initiated calls",
    "traceId": "2527e891748e4ff694e700a4aed6f2fe"
}
```

