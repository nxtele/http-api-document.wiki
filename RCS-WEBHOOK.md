对提供的webhook地址，进行RCS业务相关的推送信息.
当前支持的 webhook 事件有：
- 消息状态回调：[`STATUS`](#状态事件)
- 用户动作回调：[`ACTION`](#用户动作触发事件)
- 上行消息回调：[`MESSAGE`](#上行消息事件)

请求方式
* URL：webhook_url
* Method：POST
* Content-Type：application/json

验签说明
对于客户应用配置了回执加签算法，所有的回执请求服务端都会进行加签处理，客户端可自行对回执请求进行验签处理，验签算法请参照[签名算法](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A#yFiqL)

***

### 状态事件
| 字段 | 类型 | 说明 |
| --- | --- | --- |
| sysMessageId | String | 平台消息 ID |
| eventType | String | 固定为 `STATUS` |
| sendTime | String | 原消息发送时间，格式 `yyyy-MM-dd hh:mm:ss` |
| status | String | 状态值，当前支持 `FAILED`、`DELIVERED`、`READ` |
| code | Integer | 失败错误码，([错误码说明](#错误码说明))|
| description | String | 失败描述，成功时通常为空 |

***

### 用户动作触发事件

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| eventType | String | 固定为 `ACTION` |
| sendTime | String | 回调时间，格式 `yyyy-MM-dd hh:mm:ss` |
| agentCode | String | Agent 编码 |
| phone | String | 终端用户手机号 |
| postbackData | String | 按钮回传数据 |
| postbackText | String | 按钮展示文本 |

***

### 上行消息事件
适用场景：
- 用户主动给 RCS Agent 发送上行消息
- 当前支持三种上行消息类型：
  - 文本消息 `TEXT`
  - 文件消息 `FILE`
  - 位置消息 `LOCATION`

文本上行回调
body参数：
| 字段 | 类型 | 说明 |
| --- | --- | --- |
| sysMessageId | String | 平台为该条上行消息生成的消息 ID |
| eventType | String | 固定为 `MESSAGE` |
| sendTime | String | 回调时间，格式 `yyyy-MM-dd hh:mm:ss` |
| messageType | String | 固定为 `TEXT` |
| agentCode | String | Agent 编码 |
| phone | String | 终端用户手机号 |
| textMessage | String | 文本内容 |

媒体上行回调
body参数：
| 字段 | 类型 | 说明 |
| --- | --- | --- |
| sysMessageId | String | 平台上行消息 ID |
| eventType | String | 固定为 `MESSAGE` |
| sendTime | String | 回调时间，格式 `yyyy-MM-dd hh:mm:ss` |
| messageType | String | 固定为 `FILE` |
| agentCode | String | Agent 编码 |
| phone | String | 终端用户手机号 |
| fileName | String | 文件名 |
| fileType | String | 文件类型([文件类型说明](#文件类型说明)) |
| fileSize | String | 文件大小 |
| fileUrl | String | 文件地址 |

位置上行回调
body参数：
| 字段 | 类型 | 说明 |
| --- | --- | --- |
| sysMessageId | String | 平台上行消息 ID |
| eventType | String | 固定为 `MESSAGE` |
| sendTime | String | 回调时间，格式 `yyyy-MM-dd hh:mm:ss` |
| messageType | String | 固定为 `LOCATION` |
| agentCode | String | Agent 编码 |
| phone | String | 终端用户手机号 |
| latitude | String | 纬度 |
| longitude | String | 经度 |

***

### 文件类型说明
 类型 | 说明 |
| --- | --- | 
| image | 图片 |
| video | 视频 |
| audio | 音频 | 
| document | 文档 | 
| file | 文件/识别不到类型 |

## 错误码说明
code | message | 解决办法
-- | -- | --
1100 | Customer does not exist / Status is unavailable | 账号状态异常，联系业务人员处理账号问题
1102 | Insufficient balance | 账号余额不足，请联系业务人员充值
9000 | Request parameter error | 参数缺失，请检查必须的参数
9001 | System business error | 系统业务错误，请联系技术人员排除问题
9002 | Phone number error | 非法号码，请检查号码正确性
9003 | Customer APP does not exist / Status is unavailable | 应用状态异常，联系业务人员处理云平台应用创建/禁用问题
9004 | Customer APP does not have quotation | 应用报价缺失，联系业务人员处理应用报价问题
9999 | Unknown error | 请联系技术人员排除问题
19001 | Agent does not exist / Status is not approved / Agent unbind app | agent状态异常
19002 | Rcs service configuration error| Rcs服务异常，联系技术人员排查问题
19011 | Rcs message has sent | 消息发送中
19012 | Rcs message has expired | 消息已过期
19013 | Rcs message has delivered | 消息已送达
19014 | Rcs message has read | 消息已读
19015 | Phone number/device does not support RCS | 手机或设备不支持RCS服务
19016 | Phone number is not a mobile number or has invalid format | 手机号码格式错误，检查手机号码是否有误
19017 | Agent is not launched on the phone number's operator| Agent没有在该手机号码的运营商发布，请联系运营人员排查
19018 | Operator delivery failed | 运营商消息未送达，请联系技术人员排查
19019 | Delivery failed due to other reasons | 因为其他原因送达失败，请联系技术人员排查
19020 | User has unsubscribed from receiving messages from the agent| 该Agent已被用户退订
19021 | Rcs message sending rate limit exceeded| 运营商消息发送频率被限制
19022 | Rcs message content or url is invalid| Rcs消息内容非法或携带的url失效，请检查消息体
19023 | Rcs service or channel is not enabled| Rcs服务或通道不可达，请联系技术人员排查
19024 | Rcs message was blocked by spam or quality control| Rcs消息因垃圾消息或发送频繁被举报或质量风控被拦截，请控制消息质量
