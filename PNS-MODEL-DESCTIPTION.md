## 模式说明

### AX模式
<img src="https://github.com/nxtele/http-api-document/blob/main/ax_process.png" title="AX模式流程" width="600">

- **呼叫体验**: 为A号码绑定一个隐私号码X,任何用户B都可以通过拨打X联系到A。A、B双方真实号码均被隐藏。
- **模式约束**: 该模式不支持A拨打X，且X号码只能被一个号码绑定。
- **绑定数量**: 可绑定次数为1
- **适用场景**: 咨询行业、房产中介等。

### AXB模式
<img src="https://github.com/nxtele/http-api-document/blob/main/axb_process.png" title="AXB模式流程" width="600">

- **呼叫体验**: 为A号码、B号码绑定一个隐私号码X,A可以通过拨打X联系到B,B可以通过拨打X联系到A。A、B双方真实号码均被隐藏。
- **模式约束**: X号码可以重复绑定,但AX、BX不能重复,例如: 同时允许A1X1B1、A2X1B2,但不允许同时绑定A1X1B1,A1X1B2(因为A1X1重复)。 
- **绑定数量**: 可绑定次数为3000。
- **适用场景**: 网约打车、短租、外卖派送、线上医生问诊等

### AXE模式
<img src="https://github.com/nxtele/http-api-document/blob/main/axe_process.png" title="AXE模式流程" width="600">

- **呼叫体验**: 为A号码绑定一个隐私号码X和一个分机号E,任何用户B可以通过拨打X并输入分机号E联系到A。A、B双方真实号码均被隐藏。
- **模式约束**: 该模式不支持A拨打X。X可以重复被绑定，XE不能重复。
- **绑定数量**: 可绑定次数为3000。
- **适用场景**: 快递服务、电商、外卖等

### AXYB模式
<img src="https://github.com/nxtele/http-api-document/blob/main/axyb_process.png" title="AXYB模式流程" width="600">

- **呼叫体验**: 为A号码绑定一个隐私号X,B号码绑定一个隐私号Y。A可通过拨打X，呼通B,显号为Y。B可通过拨打Y,呼通A，显号为X。A、B双方真实号码均被隐藏
- **模式约束**: X、Y可以重复被绑定。AX不能重复、BY不能重复。例如: 同时允许A1X1Y1B1、A2X1Y1B2,但不允许同时绑定A1X1Y1B1、A1X1Y1B2(因为A1X1重复)
- **绑定数量**: 可绑定次数为3000。
- **延迟分配**: 支持当A呼入X时,再分配Y。注意:延迟分配Y将导致B无法先通过拨打Y呼通A。
- **适用场景**: 适用于需要更高级别隐私保护的场景，如医疗咨询、法律咨询等领域

### AXEYB模式
<img src="https://github.com/nxtele/http-api-document/blob/main/axeyb_process.png" title="AXEYB模式流程" width="600">

- **呼叫体验**: 为A号码绑定一个隐私号X和一个分机号E,B号码绑定一个隐私号Y。A可通过拨打X，输入E,呼通B,显号为Y。B可通过拨打Y,呼通A，显号为X。A、B双方真实号码均被隐藏
- **模式约束**: X、Y可以重复被绑定。BY不能重复，XE不能重复。例如: 同时允许A1X1E1Y1B1、A2X1E2Y1B2,但不允许同时绑定A1X1E1Y1B1、A2X1E1Y1B2(因为X1E1重复)
- **绑定数量**: 可绑定次数为3000。
- **延迟分配**: 支持当A呼入X时,再分配Y。注意:延迟分配Y将导致B无法先通过拨打Y呼通A。
- **主叫未知**: 支持绑定时A未知。当用户拨打X并正确输入E后,再将A绑定。
- **适用场景**: 适用于需要更高级别隐私保护的场景，如医疗咨询、法律咨询等领域

### NXEYB模式
<img src="https://github.com/nxtele/http-api-document/blob/main/nxeyb_process.png" title="NXEYB模式流程" width="600">

- **呼叫体验**: 绑定时只形成XEB关系，任意用户A可通过拨打X，输入E后，系统自动分配Y，接通B，显号Y，形成AXEYB。例如: A1拨打X,输入E后,Y1呼通B，新增A1XEY1B关系，B回拨时,拨打Y1,X呼通A1,显号X;  A2拨打X,输入E后,Y2呼通B，新增A2XEY2B，B回拨时,拨打Y2,X呼通A2,显号X。A、B双方真实号码均被隐藏。
- **绑定数量**: 可绑定次数为3000。
- **延迟分配**: 该模式Y只能呼入时分配。无法在绑定时分配Y。
- **主叫未知**: 该模式A仅能通过呼入X时绑定。
- **适用场景**: 适用于电商、外卖商家和客户场景、快递。如一个订单显示X和E,多个客服通过该XE联系到客户。且支持客户回拨。


### XYB模式
<img src="https://github.com/nxtele/http-api-document/blob/main/xyb_process.png" title="XYB模式流程" width="600">

- **呼叫体验**: X号码只允许存在一个XYB绑定关系中,等有用户A呼入X号,Y呼通B,显号Y,XYB形成了AXYB时，X号码才允许存在其他的XYB关系。B回拨时,拨打Y,X呼通A,显号X。A、B双方真实号码均被隐藏。
- **模式约束**: 当X号码是被绑定XYB时,X号码将不在允许其他号码绑定。等有用户A呼入X号,XYB形成了AXYB时，X号码才允许其他号码进行绑定。该模式有个扩展参数customerUserId(客户用户唯一标识),customerUserIdX不能重复,YB不能重复。
- **绑定数量**: 可绑定次数为3000。
- **延迟分配**: 可在有号码呼入X时，再延迟分配Y。
- **主叫未知**: 该模式A仅能通过呼入X时绑定，且只有在首次呼入。例如: 已有绑定关系XYB。此时A1拨打X,通话正常。XYB变成了A1XYB关系。A2在A1后拨打X，将提示绑定关系不存在。
- **适用场景**: 适用于电商、外卖、快递。

