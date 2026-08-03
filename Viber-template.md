# Viber 消息模板

通过 API 管理 Viber 消息模板的创建、查询、删除与语言列表查询。模板适用于需要预先审核的 Viber 通知类消息和验证码消息；模板审核通过后，可在 Viber 消息下发接口中通过 `templateId` 引用。

- 接口域名：`https://api2.nxcloud.com`
- Method：`POST`
- Content-Type：`application/json`
- 需要鉴权：`是`

### 使用流程

1. 调用「获取模板语言列表」确认可用语言代码。
2. 调用「创建消息模板」提交模板内容、变量定义和变量示例。
3. 模板进入 Viber 官方审核流程，初始状态为 `PENDING`。
4. 通过「查询消息模板」或模板审核回调获取审核结果。
5. 模板状态为 `APPROVED` 后，在「发送 Viber 消息」接口中使用 `templateId`、`templateParams` 和 `templateLang` 下发模板消息。


## 功能

此 API 包含 4个接口：
| 功能             | 请求路径                          | action         |
| ---------------- | --------------------------------- | ---------------- |
| 创建消息模板     | `/api/viber/template/create`      | `templateCreate` |
| 查询消息模板     | `/api/viber/template/get`         | `templateGet`    |
| 删除消息模板     | `/api/viber/template/delete`      | `templateDelete` |
| 获取模板语言列表 | `/api/viber/template/getLangList` | `templateLang`   |

## 鉴权机制

鉴权规则请参考：[API接口调用约定](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A)

### Header 参数（四个接口通用）

| 参数名    | 类型   | 必选 | 示例值                           | 说明                                                         |
| --------- | ------ | ---- | -------------------------------- | ------------------------------------------------------------ |
| accessKey | String | 是   | fme2na3kdi3ki                    | 用户身份标识                                                 |
| ts        | String | 是   | 1655710885431                    | 当前请求时间戳（毫秒），服务端允许最大误差 60 秒             |
| bizType   | String | 是   | 7                                | Viber 业务类型，固定值 `7`                                   |
| action    | String | 是   | templateCreate                   | 业务操作标识，各接口取值见下方说明                           |
| sign      | String | 是   | 6e9506557d1f289501d333ee2c365826 | 签名，[签名算法](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A) |

---

## 1. 创建消息模板

- **URL**：`https://api2.nxcloud.com/api/viber/template/create`
- **action**：`templateCreate`

> 提交后模板进入 Viber 官方审核流程，初始状态为 `PENDING`。审核结果通过回调通知（`APPROVED` / `DECLINED`）。

### 请求参数

| 参数名     | 类型            | 必选 | 示例值        | 说明                                                         |
| ---------- | --------------- | ---- | ------------- | ------------------------------------------------------------ |
| appkey     | String          | 是   | pem28kje      | 应用 appkey，用于确定客户应用及供应商 service_id             |
| category   | String          | 是   | Transactional | 模板类型，仅支持 `OTP`（验证码）或 `Transactional`（事务性），区分大小写         |
| params     | Array\<Object\> | 是   | 见下方        | 动态参数列表，静态模板（无变量）传空数组 `[]`，最多 5 个     |
| locales    | Array\<Object\> | 是   | 见下方        | 语言与模板内容，当前仅支持 1 条                              |
| varExample | Array\<Object\> | 是   | 见下方        | 变量示例列表，与 `params` 一一对应，静态模板传空数组 `[]`，最多 5 个 |

#### params 元素结构

| 参数名 | 类型   | 必选 | 示例值 | 说明                            |
| ------ | ------ | ---- | ------ | ------------------------------- |
| name   | String | 是   | pin    | 变量名称，最大 50 字符。category=OTP 时，params 中必须定义名称为 pin 的变量，模板内容中必须包含 {{pin}}         |
| type   | String | 是   | TEXT   | 变量数据类型，当前固定为 `TEXT` |

#### locales 元素结构

| 参数名   | 类型   | 必选 | 示例值                | 说明                                                |
| -------- | ------ | ---- | --------------------- | --------------------------------------------------- |
| lang     | String | 是   | en                    | 语言代码，ISO 639-1 二字母代码，如 `en`、`zh`、`ru` |
| template | String | 是   | Your code is {{pin}}. | 模板内容（含占位符），长度 1-875 字符               |

#### varExample 元素结构

| 参数名  | 类型   | 必选 | 示例值 | 说明                                                   |
| ------- | ------ | ---- | ------ | ------------------------------------------------------ |
| name    | String | 是   | pin    | 变量名称，须与 `params` 中的 `name` 一致，最大 50 字符 |
| example | String | 是   | 123456 | 变量示例值，用于辅助审核，最大 100 字符                |

### 请求示例

#### 创建单变量模板：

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

```json
{
    "code": 11011,
    "message": "Viber template api error: Parameters in the text doesn't match specified parameters",
    "traceId": "9dfcd0a71f134292a612db155bdf6d8f"
}
```

#### 模板内容不合理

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

> 根据 `templateId` 查询模板详情及当前审核状态。模板状态通过审核回调异步更新，可能存在短暂延迟。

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
| code    | Integer | `0` 表示查询成功，其他值表示失败      |
| message | String  | Success/具体失败原因 |
| data    | Array<Object>  |       支持的模板语言列表      |

- data 元素结构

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
| 11012      | Template category must be 'OTP' or 'Transactional'  | `category` 仅支持 `OTP` 或 `Transactional`，并且区分大小写 |
| 11013      | Viber customer app config error                     | appkey 对应的应用配置有误                       |
| 11014      | Do not support template maintenance                 | 不支持模板维护功能                       |

---

## 附录：模板下发说明

模板审核通过（`APPROVED`）后，可在 [发送 Viber 消息] 接口中使用该模板：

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