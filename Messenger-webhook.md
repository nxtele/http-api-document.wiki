# 消息回调服务
对提供的webhook地址，进行Meta业务相关的推送信息（目前支持推送[消息回复](#消息回复)）

## 消息回复
终端用户回应客户下发消息，对终端用户回复消息内容进行推送（目前只支持用户对下发消息回复）
- URL：`/api/meta/callback/msg`
- Method：`POST`
- Content-Type：`application/json`

### 回复参数
- body 参数：

参数名 | 类型 | 说明
-- | -- | --
object | String | 消息来源平台(messenger/instagram)
entry | Array | 消息内容数组

- entry 参数:

参数名 | 类型 | 说明
-- | -- | --
time | Long | 消息时间戳
id | String | 页面ID
messaging | Array | 消息详情数组

- messaging 参数:

参数名 | 类型 | 说明
-- | -- | --
sender | Object | 发送者信息
recipient | Object | 接收者信息
timestamp | Long | 消息发送时间戳
message | Object | 消息内容

- message 参数:

参数名 | 类型 | 说明
-- | -- | --
mid | String | 消息唯一ID
text | String | 文本消息内容（文本消息时存在）
attachments | Array | 媒体消息内容（媒体消息时存在）

### 消息回复示例

#### 文本消息

```json
{
	"object": "messenger",
	"entry": [{
		"time": 1234567890123,
		"id": "your_page_id",
		"messaging": [{
			"sender": {
				"id": "sender_user_id"
			},
			"recipient": {
				"id": "recipient_page_id"
			},
			"timestamp": 1234567890123,
			"message": {
				"mid": "message_id",
				"text": "用户发送的文本消息内容"
			}
		}]
	}]
}
```

#### gif消息
```json
{
	"object": "messenger",
	"entry": [{
		"time": 1234567890123,
		"id": "your_page_id",
		"messaging": [{
			"sender": {
				"id": "sender_user_id"
			},
			"recipient": {
				"id": "recipient_page_id"
			},
			"timestamp": 1234567890123,
			"message": {
				"mid": "message_id",
				"attachments": [{
					"type": "gif",
					"payload": {
						"url": "gif_media_url"
					}
				}]
			}
		}]
	}]
}
```