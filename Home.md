欢迎使用 API 调用 [NXcloud](https://www.nxcloud.com/) 提供的各项云通讯服务！

在开始之前，请参考： [以 http form方式提交](https://github.com/nxtele/http-api-document/wiki/HTTP%E8%A1%A8%E5%8D%95%E6%96%B9%E5%BC%8F%E6%8F%90%E4%BA%A4) 和 [以 http json 方式提交](https://github.com/nxtele/http-api-document/wiki/HTTP-JSON%E6%96%B9%E5%BC%8F%E6%8F%90%E4%BA%A4)

如无特殊说明，我们的接口都是以 http form 方式提交。我们提供如下的接口：

短信

* [短信计费标准](https://github.com/nxtele/http-api-document/wiki/%E8%AE%A1%E8%B4%B9%E6%A0%87%E5%87%86)
* [短信下行发送](https://github.com/nxtele/http-api-document/wiki/短信下行发送)
* [批量短信下行发送](https://github.com/nxtele/http-api-document/wiki/批量短信下行发送)
* [短信回填率上报](https://github.com/nxtele/http-api-document/wiki/短信回填率上报)
* [短信回执回调](https://github.com/nxtele/http-api-document/wiki/短信回执回调)
* [短信记录查询](https://github.com/nxtele/http-api-document/wiki/短信记录查询)
* [短信记录单条查询](https://github.com/nxtele/http-api-document/wiki/短信记录单条查询)
* [短信对账单\报表](https://github.com/nxtele/http-api-document/wiki/短信对账单\报表)

语音
* [上传语音录音文件](https://github.com/nxtele/http-api-document/wiki/上传语音录音文件)
* [上传语音录音文件_v2](https://github.com/nxtele/http-api-document/wiki/上传语音文件_v2)
* [已上传录音文件查询](https://github.com/nxtele/http-api-document/wiki/已上传录音文件查询)
* [发送语音群呼](https://github.com/nxtele/http-api-document/wiki/发送语音群呼)
* [发送语音通知](https://github.com/nxtele/http-api-document/wiki/发送语音通知)
* [发送语音验证码](https://github.com/nxtele/http-api-document/wiki/发送语音验证码)
* [语音验证码回填上报](https://github.com/nxtele/http-api-document/wiki/语音验证码回填上报)
* [语音回执回调](https://github.com/nxtele/http-api-document/wiki/语音回执回调)
* [语音记录查询](https://github.com/nxtele/http-api-document/wiki/语音记录查询)

云呼叫中心（NXLink）
* [Web SDK](https://github.com/nxtele/nxcc)
* [Iframe集成](https://github.com/nxtele/http-api-document/wiki/NXCC-Iframe)
* [手动拨号通话记录查询](https://github.com/nxtele/http-api-document/wiki/NXCC-API-cdrQuery)
* [通过orderId查询](https://github.com/nxtele/http-api-document/wiki/NXCC-API-cdrQueryByOrder)
* [手动拨号记录回调](https://github.com/nxtele/http-api-document/wiki/NXCC-API-webhook)
* [坐席信息查询](https://github.com/nxtele/http-api-document/wiki/NXCC-API-agentInfo)
* [坐席状态查询](https://github.com/nxtele/http-api-document/wiki/NXCC-API-agentStatus)
* [坐席组查询](https://github.com/nxtele/http-api-document/wiki/NXCC-API-queueAgents)
* [坐席组更新成员](https://github.com/nxtele/http-api-document/wiki/NXCC-API-queueAgentsUpdate)
* [坐席效率统计](https://github.com/nxtele/http-api-document/wiki/NXCC-API-agentEfficiencyStatistics)
* [创建AICC外呼任务](https://github.com/nxtele/http-api-document/wiki/NXCC-API-createAutoCallTask)
* [Webhook-手动外呼](https://github.com/nxtele/http-api-document/wiki/NXCC-API-webhook)

云呼叫中心（AI自动外呼）
* [Callbot API概述](https://github.com/nxtele/http-api-document/wiki/Callbot-API-summary)
* [Callbot API鉴权](https://github.com/nxtele/http-api-document/wiki/Callbot-API-authorization)
* [Callbot 接口探活](https://github.com/nxtele/http-api-document/wiki/Callbot-API-ping)
* [创建自动拨号任务](https://github.com/nxtele/http-api-document/wiki/Callbot-API-createTask)
* [批量添加拨打名单](https://github.com/nxtele/http-api-document/wiki/Callbot-API-addBatchOrder)
* [创建自动拨号任务并添加拨打名单](https://github.com/nxtele/http-api-document/wiki/Callbot-API-createTaskAndCall)
* [任务控制(启动/暂停)](https://github.com/nxtele/http-api-document/wiki/Callbot-API-mgrTaskStatus)
* [更新任务](https://github.com/nxtele/http-api-document/wiki/Callbot-API-updateTask)
* [获取通话列表](https://github.com/nxtele/http-api-document/wiki/Callbot-API-callList)
* [获取任务列表](https://github.com/nxtele/http-api-document/wiki/Callbot-API-taskList)
* [获取拨打订单列表](https://github.com/nxtele/http-api-document/wiki/Callbot-API-orderList)
* [停止订单拨打](https://github.com/nxtele/http-api-document/wiki/Callbot-API-stopOrder)
* [查询订单维度拨打详情](https://github.com/nxtele/http-api-document/wiki/Callbot-API-orderDetailList)
* [通话维度回调](https://github.com/nxtele/http-api-document/wiki/Callbot-API-callCallback)
* [订单维度拨打回调](https://github.com/nxtele/http-api-document/wiki/Callbot-API-orderCallback)
* [任务状态回调](https://github.com/nxtele/http-api-document/wiki/Callbot-API-taskCallback)
* [批次-导出最新批次数据](https://github.com/nxtele/http-api-document/wiki/Callbot-API-batchExportCall)
* [批次-导入最新批次数据](https://github.com/nxtele/http-api-document/wiki/Callbot-API-batchImportCall)


Flash Call
* [发送FlashCall验证请求](https://github.com/nxtele/http-api-document/wiki/发送FlashCall验证请求)
* [查询单条记录](https://github.com/nxtele/http-api-document/wiki/查询单条记录)
* [查询某段时间内的所有记录](https://github.com/nxtele/http-api-document/wiki/查询某段时间内的所有记录)
* [上报FlashCall回填信息](https://github.com/nxtele/http-api-document/wiki/上报FlashCall回填信息)
* [FlashCall回执回调](https://github.com/nxtele/http-api-document/wiki/FlashCall回执回调)
  
<!--预测试外呼
* [新增队列](https://github.com/nxtele/http-api-document/wiki/新增队列)
* [修改队列](https://github.com/nxtele/http-api-document/wiki/修改队列)
* [查询队列状态](https://github.com/nxtele/http-api-document/wiki/查询队列状态)
* [修改队列状态](https://github.com/nxtele/http-api-document/wiki/修改队列状态)
* [呼叫状态管理](https://github.com/nxtele/http-api-document/wiki/呼叫状态管理)
* [呼叫话机接入队列](https://github.com/nxtele/http-api-document/wiki/呼叫话机接入队列)
* [预测试外呼回执回调](https://github.com/nxtele/http-api-document/wiki/预测试外呼回执回调)  -->

短链
* [生成短链](https://github.com/nxtele/http-api-document/wiki/生成短链)
* [查询短链](https://github.com/nxtele/http-api-document/wiki/查询短链)

邮件验证码
* [发送邮件验证码](https://github.com/nxtele/http-api-document/wiki/发送邮件验证码)
* [邮件验证码回执回调](https://github.com/nxtele/http-api-document/wiki/邮件验证码回执回调)
* [邮件验证码记录查询](https://github.com/nxtele/http-api-document/wiki/邮件验证码记录查询)

DID号码
* [DID号码进行短信下行v2](https://github.com/nxtele/http-api-document/wiki/DID号码进行短信下行v2)
* [DID短信结果回调(加签)](https://github.com/nxtele/http-api-document/wiki/DID短信结果回调(加签))
* [DID短信结果回调(无加签)](https://github.com/nxtele/http-api-document/wiki/DID短信结果回调(无加签))
* [DID呼入场景绑定Connect号码](https://github.com/nxtele/http-api-document/wiki/DID-API-Bind-Callin-With-Amazon-Connect)
* [DID呼入场景解绑Connect号码](https://github.com/nxtele/http-api-document/wiki/DID-API-Unbind-Callin-With-Amazon-Connect)
* [DID直拨呼出v1](https://github.com/nxtele/http-api-document/wiki/DID-API-Dialout-With-Amazon-Connect)
* [DID呼出前绑定v2](https://github.com/nxtele/http-api-document/wiki/DID-API-Bind-With-Amazon-Connect)
* [DID Connect通话中转接到用户](https://github.com/nxtele/http-api-document/wiki/DID-API-Call-Transfer-With-Amazon-Connect)
* [DID Connect通话中组建三方会议](https://github.com/nxtele/http-api-document/wiki/DID-API-Call-Conference-With-Amazon-Connect)

号码检测
* [提交号码检测](https://github.com/nxtele/http-api-document/wiki/Number-Check-API-submit)
* [号码检测结果批量查询](https://github.com/nxtele/http-api-document/wiki/Number-Check-API-query)
* [号码检测结果单个查询](https://github.com/nxtele/http-api-document/wiki/Number-Check-API-get)
* [号码检测回执](https://github.com/nxtele/http-api-document/wiki/Number-Check-API-callback)

WhatsApp
* [发送消息](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-mt)
* [发送otp消息](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-otp)
* [webhook](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-webhook)
* [标记入站消息已读](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-markMessageAsRead)
* [上传媒体文件](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-uploadMedia)
* [获取媒体文件](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-getMedia)
* [删除媒体文件](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-deleteMedia)
* [查询号码信息](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-getPhone)
* [查询消息模板](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-getTemplate)
* [创建消息模板](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-createTemplate)
* [异步创建消息模板](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-createTemplateAsync)
* [编辑消息模板](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-updateTemplate)
* [删除消息模板](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-deleteTemplate)
* [上传模板示例文件](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-uploadTemplateFile)
* [嵌入式页面登录](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-login)
* [创建客户应用](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-createApp)
* [客户应用的号码列表](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-phoneList)
* [获取验证码](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-getCode)
* [核验验证码](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-checkCode)
* [创建本地客户端](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-createClient)
* [flows-创建流](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-createFlow)
* [flows-更新流](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-updateFlow)
* [flows-根据流ID查询流信息](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-queryFlowsById)
* [flows-根据whatsapp号码查询流列表](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-queryFlowsByPhone)
* [flows-根据流ID查询流预览地址](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-getPreviewByFlowId)
* [flows-查询流JSON](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-getFlowJson)
* [flows-发布流](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-publishFlow)
* [flows-删除流草稿](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-deleteFlowDraft)
* [flows-废弃已发布的流](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-deprecateFlow)
* [flows-更新流JSON](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-updateFlowJson)
* [flows-上传业务公钥](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-uploadPublicKey)
* [flows-查询业务公钥](https://github.com/nxtele/http-api-document/wiki/WhatsApp-API-getBusinessPublicKey)


Viber
* [发送消息](https://github.com/nxtele/http-api-document/wiki/Viber-API-mt)
* [webhook](https://github.com/nxtele/http-api-document/wiki/Viber-webhook)


Messenger
* [发送消息](https://github.com/nxtele/http-api-document/wiki/Messenger-API-mt)
* [webhook](https://github.com/nxtele/http-api-document/wiki/Messenger-webhook)


Zalo ZNS
* [发送消息](https://github.com/nxtele/http-api-document/wiki/Zalo-API-mt)
* [初始化Journey Token](https://github.com/nxtele/http-api-document/wiki/Init‐Journey‐Token)
* [校验Journey Token](https://github.com/nxtele/http-api-document/wiki/Check‐Journey‐Token)
* [webhook](https://github.com/nxtele/http-api-document/wiki/Zalo-webhook)
* [查询OA Quality](https://github.com/nxtele/http-api-document/wiki/Query-Oa-Quality)

隐私号
* [提交AB进行绑定](https://github.com/nxtele/http-api-document/wiki/PNS-API-bind)
* [提交AX进行绑定](https://github.com/nxtele/http-api-document/wiki/PNS-API-bind-AX)
* [提交AB绑定（带分机号）](https://github.com/nxtele/http-api-document/wiki/PNS-API-bind-extension)
* [提交AXYB进行绑定](https://github.com/nxtele/http-api-document/wiki/PNS-API-bind-axyb)
* [解绑AB绑定关系](https://github.com/nxtele/http-api-document/wiki/PNS-API-unbind)
* [根据A或B查询对手号码](https://github.com/nxtele/http-api-document/wiki/PNS-API-query)
* [查询AXB关系列表](https://github.com/nxtele/http-api-document/wiki/PNS-API-list)
* [Webhook](https://github.com/nxtele/http-api-document/wiki/PNS-API-webhook)
* [错误码](https://github.com/nxtele/http-api-document/wiki/PNS-API-Error-Code)
* [错误信息推送](https://github.com/nxtele/http-api-document/wiki/PNS-API-Error-Webhook)

通用
* [余额查询](https://github.com/nxtele/http-api-document/wiki/Common-getbalance)
* [余额查询-旧版本](https://github.com/nxtele/http-api-document/wiki/余额查询)

NXLINK(HKG)
* [发送WhatsApp消息](https://github.com/nxtele/http-api-document/wiki/SAAS-WhatsApp-API-send)
* [webhook](https://github.com/nxtele/http-api-document/wiki/SAAS-WhatsApp-API-webhook)
* [发送Viber消息](https://github.com/nxtele/http-api-document/wiki/SAAS-Viber-API-send)
* [webhook-viber](https://github.com/nxtele/http-api-document/wiki/SAAS-Viber-API-webhook)
* [发送Line消息](https://github.com/nxtele/http-api-document/wiki/SAAS-Line-API-send) 
* [webhook-Line](https://github.com/nxtele/http-api-document/wiki/SAAS-Line-API-webhook)            
* [批量创建客户](https://github.com/nxtele/http-api-document/wiki/SAAS-saas_plat-openapi-batch_create)
* [批量创建客户sea](https://github.com/nxtele/http-api-document/wiki/SAAS-saas_sea_plat-openapi-batch_create)
* [查询客户字段接口](https://github.com/nxtele/http-api-document/wiki/SAAS-saas_plat-openapi-customer_fields)
* [查询、创建模板相关接口](https://github.com/nxtele/http-api-document/wiki/SAAS-saas_plat-openapi-template)
* [查询对话分析相关接口](https://github.com/nxtele/http-api-document/wiki/SAAS-saas_plat-openapi-stat)
* [查询通知分析相关接口](https://github.com/nxtele/http-api-document/wiki/SAAS-saas_plat-openapi-analysis)
* [查询聊天记录接口](https://github.com/nxtele/http-api-document/wiki/openapi‐chat‐records)
* [查询客户列表](https://github.com/nxtele/http-api-document/wiki/SAAS-saas_plat-openapi-customer_query)


NXLINK(IDN)
* [发送WhatsApp消息](https://github.com/nxtele/http-api-document/wiki/IDN-SAAS-WhatsApp-API-send)
* [webhook](https://github.com/nxtele/http-api-document/wiki/IDN-SAAS-WhatsApp-API-webhook)
* [发送Viber消息](https://github.com/nxtele/http-api-document/wiki/IDN-SAAS-Viber-API-send)
* [webhook-viber](https://github.com/nxtele/http-api-document/wiki/IDN-SAAS-Viber-API-webhook)
* [发送Line消息](https://github.com/nxtele/http-api-document/wiki/IDN-SAAS-Line-API-send) 
* [webhook-Line](https://github.com/nxtele/http-api-document/wiki/IDN-SAAS-Line-API-webhook)            
* [批量创建客户](https://github.com/nxtele/http-api-document/wiki/IDN-SAAS-saas_plat-openapi-batch_create)
* [批量创建客户sea](https://github.com/nxtele/http-api-document/wiki/IDN-SAAS-saas_sea_plat-openapi-batch_create)
* [查询客户字段接口](https://github.com/nxtele/http-api-document/wiki/IDN-SAAS-saas_plat-openapi-customer_fields)
* [查询、创建模板相关接口](https://github.com/nxtele/http-api-document/wiki/IDN-SAAS-saas_plat-openapi-template)
* [查询对话分析相关接口](https://github.com/nxtele/http-api-document/wiki/IDN-SAAS-saas_plat-openapi-stat)
* [查询通知分析相关接口](https://github.com/nxtele/http-api-document/wiki/IDN-SAAS-saas_plat-openapi-analysis)
* [查询聊天记录接口](https://github.com/nxtele/http-api-document/wiki/IDN-openapi‐chat‐records)
* [查询客户列表](https://github.com/nxtele/http-api-document/wiki/IDN-SAAS-saas_plat-openapi-customer_query)


NXLINK(CHL)
* [发送WhatsApp消息](https://github.com/nxtele/http-api-document/wiki/CHL-SAAS-WhatsApp-API-send)
* [webhook](https://github.com/nxtele/http-api-document/wiki/CHL-SAAS-WhatsApp-API-webhook)
* [发送Viber消息](https://github.com/nxtele/http-api-document/wiki/CHL-SAAS-Viber-API-send)
* [webhook-viber](https://github.com/nxtele/http-api-document/wiki/CHL-SAAS-Viber-API-webhook)
* [发送Line消息](https://github.com/nxtele/http-api-document/wiki/CHL-SAAS-Line-API-send) 
* [webhook-Line](https://github.com/nxtele/http-api-document/wiki/CHL-SAAS-Line-API-webhook)            
* [批量创建客户](https://github.com/nxtele/http-api-document/wiki/CHL-SAAS-saas_plat-openapi-batch_create)
* [批量创建客户sea](https://github.com/nxtele/http-api-document/wiki/CHL-SAAS-saas_sea_plat-openapi-batch_create)
* [查询客户字段接口](https://github.com/nxtele/http-api-document/wiki/CHL-SAAS-saas_plat-openapi-customer_fields)
* [查询、创建模板相关接口](https://github.com/nxtele/http-api-document/wiki/CHL-SAAS-saas_plat-openapi-template)
* [查询对话分析相关接口](https://github.com/nxtele/http-api-document/wiki/CHL-SAAS-saas_plat-openapi-stat)
* [查询通知分析相关接口](https://github.com/nxtele/http-api-document/wiki/CHL-SAAS-saas_plat-openapi-analysis)
* [查询聊天记录接口](https://github.com/nxtele/http-api-document/wiki/CHL-openapi‐chat‐records)
* [查询客户列表](https://github.com/nxtele/http-api-document/wiki/CHL-SAAS-saas_plat-openapi-customer_query)

坐席(旧版)
* [NXphone PC 使用说明](https://github.com/nxtele/http-api-document/wiki/NXPhone话机使用说明)
* [NXphone android 使用说明](https://github.com/nxtele/http-api-document/wiki/安卓版NXCall)
* [NXphone-SDK功能说明文档](https://github.com/nxtele/http-api-document/wiki/NXphone-SDK功能说明文档)
* [坐席系统sip链接调用方式(推荐)](https://github.com/nxtele/http-api-document/wiki/坐席系统sip链接调用方式(推荐))
* [坐席系统API调用接口说明(V1.0)](https://github.com/nxtele/http-api-document/wiki/坐席API调用接口说明(V1.0))
* [坐席系统号码脱敏处理](https://github.com/nxtele/http-api-document/wiki/号码脱敏处理)
* [修改话机密码接口](https://github.com/nxtele/http-api-document/wiki/修改话机密码接口)
* [话单CDR查询接口](https://github.com/nxtele/http-api-document/wiki/话单CDR查询接口)
* [话单CDR回调接口说明(V1.0)](https://github.com/nxtele/http-api-document/wiki/话单CDR回调接口说明(V1.0))
* [根据orderid查询话单CDR接口](https://github.com/nxtele/http-api-document/wiki/根据orderid查询话单CDR接口)
* [查询审批单](https://github.com/nxtele/http-api-document/wiki/查询审批单)
* [查询话机](https://github.com/nxtele/http-api-document/wiki/查询话机)
* [呼叫挂断原因解释](https://github.com/nxtele/http-api-document/wiki/呼叫挂断原因解释)
<!--* [呼叫状态回调推送接口(V1.0)](https://github.com/nxtele/http-api-document/wiki/呼叫状态回调推送接口(V1.0))-->

AI Agent
* [查询AI Agent列表](https://github.com/nxtele/http-api-document/wiki/NXLINK-AI-listFlow)
* [查询呼叫路由列表](https://github.com/nxtele/http-api-document/wiki/NXLINK-AI-listRoute)
* [创建外呼任务](https://github.com/nxtele/http-api-document/wiki/NXLINK-AI-taskCreate)
* [查询外呼任务列表](https://github.com/nxtele/http-api-document/wiki/NXLINK-AI-taskList)
* [查询外呼记录](https://github.com/nxtele/http-api-document/wiki/NXLINK-AI-callList)
* [删除号码名单](https://github.com/nxtele/http-api-document/wiki/NXLINK-AI-deleteOrder)
* [任务追加号码](https://github.com/nxtele/http-api-document/wiki/NXLINK-AI-callAppend)
* [任务状态回调](https://github.com/nxtele/http-api-document/wiki/NXLINK-AI-taskCallback)
* [通话记录回调](https://github.com/nxtele/http-api-document/wiki/NXLINK-AI-callback)
