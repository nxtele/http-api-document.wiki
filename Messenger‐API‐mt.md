# Meta API Documentation

## 发送消息接口

### 请求地址
http
POST /api/meta/mt

### 请求参数
| 参数名 | 类型 | 必填 | 描述 |
|-------|------|-----|------|
| pageId | String | 是 | 公共主页id |
| recipientId | String | 是 | 接收方id |
| functionType | String | 是 | 消息类型 |
| messageData | Object | 是 | 消息体参数 |
| appkey | String | 是 | 应用唯一标识 |
| productionType | String | 是 | 产品类型(messenger, instagram) |

### functionType 消息类型说明
| 类型 | 描述 | 必填参数 |
|-----|------|---------|
| text | 文本 | messageData{rateType=Transactional/Session，text不能为空} |
| image | 图片 | messageData{rateType=Promotional/Session，image不能为空} |
| text_image | 文本+图片 | messageData{rateType=Promotional/Session，text/image不能为空} |
| text_image_button | 文本+图片+按钮 | messageData{rateType=Promotional，text/image/buttonText/buttonLink不能为空} |
| text_button | 文本+按钮 | messageData{rateType=Promotional，text/buttonText/buttonLink不能为空} |
| file | 文件 | messageData{rateType=Transactional/Session，fileName/fileLink/fileType不能为空} |
| video | 视频 | messageData{rateType=Promotional，thumbnail/videoLink不能为空} |
| video_text | 视频+文本 | messageData{rateType=Promotional，thumbnail/videoLink/text不能为空} |
| video_text_button | 视频+文本+按钮 | messageData{rateType=Promotional，thumbnail/videoLink/text/buttonText不能为空} |

### messageData 消息体参数说明
| 参数名 | 类型 | 必填 | 描述 |
|-------|------|-----|------|
| rateType | String | 是 | 计费类型(Transactional/Promotional/Session) |
| text | String | 否 | 文本内容 |
| url | String | 否 | 地址(根据functionType确定是图片/音频/视频地址) |
| type | String | 否 | 类型(当functionType为template特有，generic/button) |
| elements | Array | 否 | 元素数组 |

### rateType 计费类型说明
| 类型 | 描述 |
|-----|------|
| Transactional | 事务型，otp |
| Promotional | 营销 |
| Session | 会话 |

### elements 元素参数说明
| 参数名 | 类型 | 必填 | 描述 |
|-------|------|-----|------|
| title | String | 否 | 标题(type=generic时必填) |
| subtile | String | 否 | 子标题 |
| imageUrl | String | 否 | 图片地址 |
| buttons | Array | 是 | 按钮数组(type=button时必填) |

### buttons 按钮参数说明
| 参数名 | 类型 | 必填 | 描述 |
|-------|------|-----|------|
| type | String | 是 | 类型(web_url/postback) |
| url | String | 是 | 跳转地址 |
| title | String | 是 | button名称 |

### 请求示例

#### 发送文本消息
json
{
"pageId": "123456789",
"recipientId": "987654321",
"functionType": "text",
"messageData": {
"rateType": "Transactional",
"text": "Hello World!"
},
"appkey": "your_app_key",
"productionType": "messenger"
}

#### 发送图片消息
son
{
"pageId": "123456789",
"recipientId": "987654321",
"functionType": "image",
"messageData": {
"rateType": "Promotional",
"url": "https://example.com/image.jpg"
},
"appkey": "your_app_key",
"productionType": "messenger"
}

#### 发送带按钮的模板消息
son
{
"pageId": "123456789",
"recipientId": "987654321",
"functionType": "text_image_button",
"messageData": {
"rateType": "Promotional",
"text": "Welcome to our store!",
"url": "https://example.com/store.jpg",
"elements": [{
"title": "Special Offer",
"subtile": "Get 20% off today",
"imageUrl": "https://example.com/offer.jpg",
"buttons": [{
"type": "web_url",
"url": "https://example.com/shop",
"title": "Shop Now"
}]
}]
},
"appkey": "your_app_key",
"productionType": "messenger"
}

### 响应参数
| 参数名 | 类型 | 描述 |
|-------|------|------|
| code | Integer | 响应码 |
| msg | String | 响应描述 |
| data | Object | 响应数据 |

### 响应示例
json
{
"code": 200,
"msg": "success",
"data": {
"messageId": "msg123456789"
}
}

### 错误码说明
| 错误码 | 描述 |
|-------|------|
| 200 | 成功 |
| 400 | 参数错误 |
| 401 | 未授权 |
| 403 | 禁止访问 |
| 500 | 服务器错误 |

