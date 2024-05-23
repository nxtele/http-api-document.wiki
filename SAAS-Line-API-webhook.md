# Line Webhook

## 消息回调服务

对提供的webhook地址，进行Line业务相关的推送信息（目前支持推送上行消息）

## 上行消息

下发Viber消息后，对消息状态进行回执推送

- URL：dr_webhook
- Method：POST
- Content-Type：application/json

### 回执参数

#### body 参数：

| 参数名    | 类型   | 说明                           |
|-----------|--------|--------------------------------|
| destination | String | 商户channelId |
| events    | array[event JsonObject]| 事件信息      |

#### event json obj:

| 参数名        | 类型   | 说明       |
|---------------|--------|------------|
| type| String | message |消息类型
| webhookEventId| String | webhook事件ID |
| timestamp| Number | 发送时间   |
| replyToken| String | 费率类型   |
| mode| String | 模式   |
| message| JsonObject| 消息详情|
| source| JsonObject| 来源|
| deliveryContext| JsonObject| 是否是重新传递的事件|

- message object参数：

参数名 | 类型 | 说明
-- | -- | --
type| String | 消息类型（text、image、video、audio、file、location）
id| String| 消息id
quoteToken| String| 会话信息
text| String| 文本消息内容（type为text时有值）
duration| Long| 语音播放时长（type为audio时有值）
title| String| 位置名称（type为location时有值）
address| String| 位置详情（type为location时有值）
latitude| String| 经度（type为location时有值）
longitude| String| 纬度（type为location时有值）
contentProvider| JsonObject| 图像文件的提供者

- contentProvider object参数：

参数名 | 类型 | 说明
-- | -- | --
type| String | (取值：line ->图像由 LINE 用户发送)

- source object参数：

参数名 | 类型 | 说明
-- | -- | --
type| String | 消息来源（user、multi-person chat、group chat）
userId| String| 用户id

- deliveryContext object参数：

参数名 | 类型 | 说明
-- | -- | --
isRedelivery| boolean| (true：重新传递 webhook 事件; false：发送第一个 webhook 事件)


### 回执示例

#### failed

```json
{
    "destination": "U44d64355f3d939f4db74649d82dxxxx",
    "events": [
        {
            "type": "message",
            "message": {
                "type": "text",
                "id": "509243235328065891",
                "quoteToken": "d0fu6utH1aziqG3BKtINCjcfF7I5ZFYBYK65sYQnKLrrUvFlP_A_sIU8kfiDFWT7e4PJtevdnaoOchJyX7S1QaHGpHcB51u-Gb7YBP8O-ekuzcyHsIMdG8W-gbbIownHWhEL5OS51peQi-4cdmZ8pQ",
                "text": "测试"
            },
            "webhookEventId": "01HYFM66MC7K0N6QAX1ZVDXD13",
            "deliveryContext": {
                "isRedelivery": false
            },
            "timestamp": 1716363925648,
            "source": {
                "type": "user",
                "userId": "Ua56c6dca206ce700a3f1b0e49dxxxxx"
            },
            "replyToken": "c384d55299124bf4b504e3004fd6bcf0",
            "mode": "active"
        }
    ]
}
```

#### delivered

```json
{
    "status": "delivered",
    "requestId": "f6a7d49946094857ae02812969a83056",
    "code": 11001,
    "message": "Viber message has delivered",
    "sendTime": "2023-07-13 15:12:11",
    "cost": {
        "currency": "USD",
        "localPrice": 29.89465,
        "originalPrice": 4.1234,
        "rateType": "Transactional"
    }
}
```

#### seen

```json
{
    "status": "seen",
    "requestId": "f6a7d49946094857ae02812969a83056",
    "code": 11002,
    "message": "Viber message has seen",
    "sendTime": "2023-07-13 15:12:11"
}
```

#### expired

```json
{
    "status": "expired",
    "requestId": "f6a7d49946094857ae02812969a83056",
    "code": 11003,
    "message": "Viber message has expired",
    "sendTime": "2023-07-13 15:12:11"
}
```
