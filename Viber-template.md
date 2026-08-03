# Viber 消息模板

通过 API 管理 Viber 消息模板的创建、查询、删除与语言列表查询。模板适用于需要预先审核的 Viber 通知类消息和验证码消息；模板审核通过后，可在 Viber 消息下发接口中通过 `templateId` 引用。

## 接口说明

- **请求方式**：`POST`
- **Content-Type**：`application/json`
- **接口域名**：`https://api2.nxcloud.com`

### 使用流程

1. 调用「获取消息模板语言列表」确认可用语言代码。
2. 调用「创建消息模板」提交模板内容、变量定义和变量示例。
3. 模板进入 Viber 官方审核流程，初始状态为 `PENDING`。
4. 通过「查询消息模板」或模板审核回调获取审核结果。
5. 模板状态为 `APPROVED` 后，在「发送 Viber 消息」接口中使用 `templateId`、`templateParams` 和 `templateLang` 下发模板消息。

## 功能

此 API 包含 4个接口：
| 功能             | 请求路径                          | action        |
| ---------------- | --------------------------------- | ---------------- |
| 创建消息模板     | `/api/viber/template/create`      | `templateCreate` |
| 查询消息模板     | `/api/viber/template/get`         | `templateGet`    |
| 删除消息模板     | `/api/viber/template/delete`      | `templateDelete` |
| 获取模板语言列表 | `/api/viber/template/getLangList` | `templateLang`   |

## 鉴权机制

鉴权规则请参考：[API接口调用约定](/document/common/interface-contract)

### Header 参数（四个接口通用）

| 参数名    | 类型   | 必选 | 示例值                           | 说明                                                         |
| --------- | ------ | ---- | -------------------------------- | ------------------------------------------------------------ |
| accessKey | String | 是   | fme2na3kdi3ki                    | 用户身份标识                                                 |
| ts        | String | 是   | 1655710885431                    | 当前请求时间戳（毫秒），服务端允许最大误差 60 秒             |
| bizType   | String | 是   | 7                                | Viber 业务类型，固定值 `7`                                   |
| action    | String | 是   | templateCreate                   | 业务操作标识                         |
| sign      | String | 是   | 6e9506557d1f289501d333ee2c365826 | 签名，[签名算法](/document/common/interface-contract)  |

---

## 1. 创建消息模板

- **URL**：`https://api2.nxcloud.com/api/viber/template/create`
- **action**：`templateCreate`

> 提交后模板进入 Viber 官方审核流程，初始状态为 `PENDING`。审核结果通过回调通知（`APPROVED` / `DECLINED`）。

### 适用场景

- **OTP**：用于一次性验证码、登录验证、支付验证等强身份校验场景。
- **Transactional**：用于订单通知、物流通知、账户变更提醒、服务状态通知等事务性消息。

### 创建规则

- `category` 仅支持 `OTP` 和 `Transactional`，区分大小写。传入 `otp`、`transactional` 等其他形式将返回错误码 `11012`。
- `locales` 当前仅支持提交 1 条语言内容。如需多语言模板，请分别创建不同模板。
- 模板变量使用双大括号格式，例如 `{{pin}}`、`{{user_name}}`。
- `params` 中声明的变量必须全部出现在 `locales.template` 中；模板内容中的变量也必须全部在 `params` 中声明。
- `varExample` 用于辅助 Viber 官方审核，变量名称需与 `params.name` 一一对应。
- 静态模板不包含变量时，`params` 和 `varExample` 均传空数组 `[]`。
- `category=OTP` 时，模板变量中必须包含 `{{pin}}`，并在 `params` 与 `varExample` 中提供对应定义和示例。
- 不建议将变量放在模板文本末尾；部分模板内容规则会拒绝以占位符作为最后一个词的文本。

### 请求参数

| 参数名     | 类型            | 必选 | 示例值        | 说明                                                         |
| ---------- | --------------- | ---- | ------------- | ------------------------------------------------------------ |
| appkey     | String          | 是   | pem28kje      | 应用 appkey，用于确定客户应用及供应商 service_id             |
| category   | String          | 是   | Transactional | 模板类型：`OTP`（验证码）/ `Transactional`（事务性）         |
| params     | Array\<Object\> | 是   | 见下方        | 动态参数列表，静态模板（无变量）传空数组 `[]`，最多 5 个     |
| locales    | Array\<Object\> | 是   | 见下方        | 语言与模板内容，当前仅支持 1 条                              |
| varExample | Array\<Object\> | 是   | 见下方        | 变量示例列表，与 `params` 一一对应，静态模板传空数组 `[]`，最多 5 个 |

#### params 元素结构

| 参数名 | 类型   | 必选 | 示例值 | 说明                            |
| ------ | ------ | ---- | ------ | ------------------------------- |
| name   | String | 是   | pin    | 变量名称，最大 50 字符。category=OTP 时，params 中必须定义名称为 pin 的变量，并且 locales.template 中必须包含 {{pin}}。         |
| type   | String | 是   | TEXT   | 变量数据类型，当前固定为 `TEXT` |

#### locales 元素结构

| 参数名   | 类型   | 必选 | 示例值                | 说明                                                |
| -------- | ------ | ---- | --------------------- | --------------------------------------------------- |
| lang     | String | 是   | en                    | Viber 模板语言代码，请使用“获取消息模板语言列表”接口返回的 lang 值。 |
| template | String | 是   | Your code is {{pin}}. | 模板内容（含占位符），长度 1-875 字符               |

#### varExample 元素结构

| 参数名  | 类型   | 必选 | 示例值 | 说明                                                   |
| ------- | ------ | ---- | ------ | ------------------------------------------------------ |
| name    | String | 是   | pin    | 变量名称，须与 `params` 中的 `name` 一致，最大 50 字符 |
| example | String | 是   | 123456 | 变量示例值，用于辅助审核，最大 100 字符                |

### 请求示例

#### 创建单变量模板：

适用于验证码、订单号、金额等单个动态字段的通知模板。示例中的 `pin` 同时出现在 `params`、`locales.template` 和 `varExample` 中。

```json
{
    "appkey": "pem28kje",
    "category": "OTP",
    "params": [
        {
            "name": "pin",
            "type": "TEXT"
        }
    ],
    "locales": [
        {
            "lang": "en",
            "template": "Your verification code is {{pin}}. Do not share it with anyone."
        }
    ],
    "varExample": [
        {
            "name": "pin",
            "example": "123456"
        }
    ]
}
```

#### 创建多变量模板

适用于需要同时替换用户名、验证码、订单号等多个字段的模板。每个变量都需要提供变量声明和审核示例。

```json
{
    "appkey": "rBzPWOjN",
    "category": "OTP",
    "params": [
        {
            "name": "user_name",
            "type": "TEXT"
        },
        {
            "name": "pin",
            "type": "TEXT"
        }
    ],
    "locales": [
        {
            "lang": "en",
            "template": "Hello {{user_name}}. Your pin is {{pin}}.Viber teams"
        }
    ],
    "varExample": [
        {
            "name": "user_name",
            "example": "John"
        },
        {
            "name": "pin",
            "example": "12345"
        }
    ]
}
```

#### 静态模板（无变量）：

适用于内容固定的通知，例如物流说明、服务通知或固定文案提醒。静态模板仍需提交 `locales`，但 `params` 和 `varExample` 传空数组。

```json
{
    "appkey": "pem28kje",
    "category": "Transactional",
    "params": [],
    "locales": [
        {
            "lang": "en",
            "template": "Your order has been shipped and will arrive within 3 business days."
        }
    ],
    "varExample": []
}
```

### 响应参数

| 参数名     | 类型            | 说明                                                         |
| ---------- | --------------- | ------------------------------------------------------------ |
| templateId | String          | 模板唯一 ID，后续查询 / 删除 / 消息下发时使用                |
| category   | String          | 模板类型：`OTP` / `Transactional`                            |
| status     | String          | 模板状态：`PENDING`（审核中）/ `APPROVED`（通过）/ `DECLINED`（拒绝） |
| params     | Array\<Object\> | 动态参数列表（`name`、`type`）                               |
| locales    | Array\<Object\> | 语言与模板内容列表（`lang`、`template`）                     |
| varExample | Array\<Object\> | 变量示例列表（`name`、`example`）                            |

### 状态说明

| 状态     | 含义     | 说明                                                         |
| -------- | -------- | ------------------------------------------------------------ |
| PENDING  | 审核中   | 模板已提交至 Viber 官方审核，暂不可用于正式模板消息下发       |
| APPROVED | 审核通过 | 模板可用于消息下发，请使用创建接口返回的 `templateId`         |
| DECLINED | 审核拒绝 | 模板未通过审核，请根据拒绝原因调整模板内容后重新提交           |

### 响应示例  

#### 单变量模板创建成功：

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "templateId": "gef11yb2-9c7e-4b7a-958d-961b8f03db4c",
        "category": "OTP",
        "status": "PENDING",
        "params": [
            { "name": "pin", "type": "TEXT" }
        ],
        "locales": [
            { "lang": "en", "template": "Your verification code is {{pin}}. Do not share it with anyone." }
        ],
        "varExample": [
            { "name": "pin", "example": "123456" }
        ]
    },
    "traceId": "77f8709b545f4fee93fd7f098be9df04"
}
```

#### 简易模板创建成功：

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "templateId": "a22decc7-8b47-47d3-a586-75ecf0cdbdbd",
        "category": "Transactional",
        "status": "PENDING",
        "params": [],
        "locales": [
            {
                "lang": "en",
                "template": "Your order has been shipped."
            }
        ],
        "varExample": []
    },
    "traceId": "2abaa57160794a25adcb1fc607ddc9b9"
}
```

#### 变量缺失创建失败：

当模板正文中的占位符与 `params` 声明不一致时，会返回类似错误。请检查变量名称、大小写和数量是否完全一致。

```json
{
    "code": 11011,
    "message": "Viber template api error: Parameters in the text doesn't match specified parameters",
    "traceId": "9dfcd0a71f134292a612db155bdf6d8f"
}
```

#### 模板内容不合理

当模板内容不符合 Viber 官方规则时，会返回具体错误原因。请根据错误信息调整文案后重新提交。

```json
{
    "code": 11011,
    "message": "Viber template api error: Last word in the template text cannot be a placeholder",
    "traceId": "f4c53fae86b748e4befccd250bdf97c6"
}
```



## 2. 查询消息模板

- **URL**：`https://api2.nxcloud.com/api/viber/template/get`
- **action**：`templateGet`

> 根据 `templateId` 查询模板详情及当前审核状态。模板状态通过 Viber 审核回调异步更新，可能存在短暂延迟。

### 查询说明

- 创建模板后，建议保存响应中的 `templateId`，用于后续查询、删除和消息下发。
- 查询接口返回当前模板内容、变量定义、变量示例和审核状态。
- 如果模板仍为 `PENDING`，表示 Viber 官方尚未完成审核；可稍后再次查询或等待审核回调。
- 如果模板为 `DECLINED`，请根据回调或错误信息调整模板内容后重新创建。

### 请求参数

| 参数名     | 类型   | 必选 | 示例值                               | 说明                                            |
| ---------- | ------ | ---- | ------------------------------------ | ----------------------------------------------- |
| appkey     | String | 是   | pem28kje                             | 应用 appkey                                     |
| templateId | String | 是   | gef11yb2-9c7e-4b7a-958d-961b8f03db4c | 模板 ID，由创建接口响应的 `templateId` 字段获取 |

### 请求示例

```json
{
    "appkey": "pem28kje",
    "templateId": "gef11yb2-9c7e-4b7a-958d-961b8f03db4c"
}
```

### 响应参数

| 参数名     | 类型            | 说明                                                         |
| ---------- | --------------- | ------------------------------------------------------------ |
| templateId | String          | 模板唯一 ID，后续查询 / 删除 / 消息下发时使用                |
| category   | String          | 模板类型：`OTP` / `Transactional`                            |
| status     | String          | 模板状态：`PENDING`（审核中）/ `APPROVED`（通过）/ `DECLINED`（拒绝） |
| params     | Array\<Object\> | 动态参数列表（`name`、`type`）                               |
| locales    | Array\<Object\> | 语言与模板内容列表（`lang`、`template`）                     |
| varExample | Array\<Object\> | 变量示例列表（`name`、`example`）                            |

### 响应示例  

#### 查询成功

```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "templateId": "gef11yb2-9c7e-4b7a-958d-961b8f03db4c",
        "category": "Transactional",
        "status": "APPROVED",
        "params": [
            { "name": "pin", "type": "TEXT" }
        ],
        "locales": [
            { "lang": "en", "template": "Your verification code is {{pin}}. Do not share it with anyone." }
        ],
        "varExample": [
            { "name": "pin", "example": "123456" }
        ]
    },
    "traceId": "77f8709b545f4fee93fd7f098be9df04"
}
```

#### 查询失败

当 `templateId` 不存在、已删除或不属于当前 `appkey` 时，可能返回模板不存在。

```json
{
    "code": 11011,
    "message": "Viber template api error: template not found or deleted",
    "traceId": "01d979456a494cc09ebfbc6e77b5a7a2"
}
```



---



## 3. 删除消息模板

- **URL**：`https://api2.nxcloud.com/api/viber/template/delete`
- **action**：`templateDelete`

> **注意**：删除操作**永久不可恢复**。`APPROVED` 状态的模板删除后将无法继续用于消息下发，请谨慎操作。

### 删除说明

- 删除模板前，请确认业务系统中不再引用该 `templateId`。
- 删除后再次使用该模板 ID 下发消息将失败。
- 如需恢复相同文案，需要重新创建模板并等待审核通过，新的模板会生成新的 `templateId`。
- 建议仅删除误创建、废弃或审核拒绝后不再使用的模板。

### 请求参数

| 参数名     | 类型   | 必选 | 示例值                               | 说明                                            |
| ---------- | ------ | ---- | ------------------------------------ | ----------------------------------------------- |
| appkey     | String | 是   | pem28kje                             | 应用 appkey                                     |
| templateId | String | 是   | gef11yb2-9c7e-4b7a-958d-961b8f03db4c | 模板 ID，由创建接口响应的 `templateId` 字段获取 |

### 请求示例

```json
{
    "appkey": "pem28kje",
    "templateId": "gef11yb2-9c7e-4b7a-958d-961b8f03db4c"
}
```

### 响应参数

| 参数名  | 类型    | 说明                              |
| ------- | ------- | --------------------------------- |
| code    | Integer | code=0 删除成功 其他值则失败      |
| message | String  | Success/具体失败原因 |

### 响应示例 

#### 删除成功

```json
{
    "code": 0,
    "message": "Success",
    "traceId": "7425eff2d99042c2bc38f827ef297c1f"
}
```

#### 删除失败--模板不存在

```json
{
    "code": 11011,
    "message": "Viber template api error: TemplateNotFound",
    "traceId": "3efa19451f8d47cc8e523de94b965a88"
}
```

---

## 4. 获取消息模板语言列表

- **URL**：`https://api2.nxcloud.com/api/viber/template/getLangList`
- **action**：`templateLang`

> 查询创建模板和模板消息下发时可使用的语言代码。创建模板时，`locales.lang` 需要使用该接口返回的 `lang` 值。

### 使用说明

- 该接口不需要 Body 参数，传空 JSON 对象即可。
- 返回的 `lang` 用于创建模板的 `locales.lang`，也用于消息下发时的 `messageData.templateLang`。
- 不同语言需要分别创建模板；当前创建接口一次仅支持 1 条 `locales`。

### 请求参数

{}

### 请求示例

```json
{
   
}
```

### 响应参数

| 参数名  | 类型    | 说明                              |
| ------- | ------- | --------------------------------- |
| code    | Integer | code=0 查询成功 其他值则失败      |
| message | String  | Success/具体失败原因 |
| data    | Array<Object>  | 支持的模板语言列表                          |

#### data 元素结构

| 参数名  | 类型    | 说明                              |
| ------- | ------- | --------------------------------- |
| name    | String | 语言全称      |
| lang | String  | 语言简称，创建模板和模板消息下发 使用该值 |

### 响应示例

```json
{
    "code": 0,
    "message": "Success",
    "data": [
        {
            "name": "English",
            "lang": "en"
        },
        {
            "name": "Arabic",
            "lang": "ar"
        },
        {
            "name": "Bulgarian",
            "lang": "bg"
        },
        {
            "name": "Croatian",
            "lang": "hr"
        },
        {
            "name": "Czech",
            "lang": "cs"
        },
        {
            "name": "Danish",
            "lang": "da"
        },
        {
            "name": "German",
            "lang": "de"
        },
        {
            "name": "Greek",
            "lang": "el"
        },
        {
            "name": "Spanish",
            "lang": "es"
        },
        {
            "name": "Finnish",
            "lang": "fi"
        },
        {
            "name": "French",
            "lang": "fr"
        },
        {
            "name": "Hebrew",
            "lang": "he"
        },
        {
            "name": "Burmese",
            "lang": "my"
        },
        {
            "name": "Hungarian",
            "lang": "hu"
        },
        {
            "name": "Indonesian",
            "lang": "id"
        },
        {
            "name": "Italian",
            "lang": "it"
        },
        {
            "name": "Norwegian",
            "lang": "nb"
        },
        {
            "name": "Dutch",
            "lang": "nl"
        },
        {
            "name": "Polish",
            "lang": "pl"
        },
        {
            "name": "Portuguese(Portugal)",
            "lang": "pt"
        },
        {
            "name": "Portuguese (Brazil)",
            "lang": "br"
        },
        {
            "name": "Romanian",
            "lang": "ro"
        },
        {
            "name": "Russian",
            "lang": "ru"
        },
        {
            "name": "Slovak",
            "lang": "sk"
        },
        {
            "name": "Serbian",
            "lang": "sr"
        },
        {
            "name": "Swedish",
            "lang": "sv"
        },
        {
            "name": "Thai",
            "lang": "th"
        },
        {
            "name": "Turkish",
            "lang": "tr"
        },
        {
            "name": "Ukrainian",
            "lang": "uk"
        },
        {
            "name": "Vietnamese",
            "lang": "vi"
        },
        {
            "name": "Persian",
            "lang": "fa"
        },
        {
            "name": "Belarusian",
            "lang": "be"
        },
        {
            "name": "Japanese",
            "lang": "ja"
        }
    ],
    "traceId": "9b626ba9de6045fcb47376e0ee9fa8d4"
}
```
## 响应码说明

接口统一返回 `code`、`message` 和 `traceId`。排查问题时，请优先根据 `code` 判断错误类型，并在联系技术支持时提供 `traceId`。

| code       | message                                             | 解决办法                                        |
| ---------- | --------------------------------------------------- | ----------------------------------------------- |
| 0          | Success                                             | —                                               |
| -1         | Failure                                             | 请联系技术人员排查问题                          |
| 1000～100X | Authentication failed                               | 详见 API 鉴权部分                               |
| 9000       | Request parameter error                             | 参数缺失或不合法，检查必填参数                  |
| 9001       | System business error                               | 系统业务错误，请联系技术人员                    |
| 9003       | Customer APP does not exist / Status is unavailable | 应用状态异常，联系业务人员处理                  |
| 11010      | Viber template auth error                           | 请联系技术人员检查配置                          |
| 11011      | Viber template api error: {0}                       | 请联系技术人员                                  |
| 11012      | Template category must be 'OTP' or 'Transactional'  | category 不合法，仅支持 `OTP` / `Transactional` |
| 11013      | Viber customer app config error                     | appkey 对应的应用配置有误                       |
| 11014      | Do not support template maintenance                 | 不支持模板维护功能                       |

---

## 常见问题

### 1. 模板创建成功后是否可以立即下发？

不可以。创建成功仅表示模板已进入审核流程，状态通常为 `PENDING`。只有状态变为 `APPROVED` 后，才能在消息下发接口中使用该模板。

### 2. `params`、`locales.template`、`varExample` 之间如何对应？

三者通过变量名对应。例如模板内容包含 `{{pin}}`，则 `params` 中需要有 `"name": "pin"`，`varExample` 中也需要有 `"name": "pin"`。变量名称应完全一致，包括大小写和下划线。

### 3. 静态模板是否需要传 `params` 和 `varExample`？

需要传字段，但值为空数组 `[]`。不要省略字段。

### 4. 查询语言列表中的 `br` 如何使用？

语言列表返回的 `lang` 值即接口入参可用值。创建葡萄牙语（巴西）模板时，使用接口返回的 `br`。

### 5. 模板审核被拒绝后可以修改原模板吗？

当前接口不提供更新模板能力。请根据拒绝原因调整内容后，重新调用创建接口提交新模板。

## 附录：模板下发说明

模板审核通过（`APPROVED`）后，可在 [发送 Viber 消息](/document/viber/Viber-API-mt) 接口中使用该模板：

- 将 `templateId`填入 `messageData.templateId`
- 将模板变量的实际值填入 `messageData.templateParams`
- 将语言代码填入 `messageData.templateLang`

```json
{
    "appkey": "pem28kje",
    "phone": "791xxxxxxx30",
    "functionType": "text",
    "messageData": {
        "rateType": "Transactional",
        "templateId": "gef11yb2-9c7e-4b7a-958d-961b8f03db4c",
        "templateParams": {
            "pin": "123456"
        },
        "templateLang": "en"
    }
}
```

## 附录：模板审核回调

模板提交后，Viber 官方会通过回调通知审核结果，回调参数说明如下：

| 字段       | 类型    | 说明                                                         |
| ---------- | ------- | ------------------------------------------------------------ |
| status     | String  | 模板状态 PENDING / APPROVED / DECLINED                       |
| type       | Integer | 事件类型：`1002`（提交成功进入队列）/ `1000`（审核通过）/ `1001`（审核拒绝） |
| timestamp  | Long    | 事件时间戳（毫秒）                                           |
| templateId | String  | 模板 UUID                                                    |

回调 Payload 示例：

```json
{
    "status": "APPROVED",
    "type": 1000,
    "timestamp": 1768566169817,
    "templateId": "gef11yb2-9c7e-4b7a-958d-961b8f03db4c"
}
```

| type 值 | 事件名称               | 对应模板状态 |
| ------- | ---------------------- | ------------ |
| 1002    | templateCreated        | PENDING      |
| 1000    | templateStatusApproved | APPROVED     |
| 1001    | templateStatusRejected | DECLINED     |