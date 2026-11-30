# Mail.tm 临时邮箱 API 教程（给 AI 执行用）

**目标：** 用程序创建一个邮箱地址，用它去注册网站，然后自动轮询收件箱、提取验证码。全程只有 HTTP 请求，没有网页表单，不需要申请开发者账号或 API Key。

**Base URL：** `https://api.mail.tm`，所有请求/响应都是 JSON。

## 关键事实

- 邮箱地址不会自动过期，直到手动删除为止；但**邮件只保留 7 天**。
- 密码丢了无法找回，创建后必须立刻保存好地址+密码。
- 只能收信，不能发信。限流 8 次/秒，轮询每 5 秒一次足够。
- 可用域名会变，不要写死，先查再用。

## 步骤 1：查可用域名

```http
GET https://api.mail.tm/domains
```

无需鉴权。

响应（取 `hydra:member[0].domain`）：

```json
{
  "hydra:member": [
    {
      "id": "...",
      "domain": "euploading.com",
      "isActive": true
    }
  ],
  "hydra:totalItems": 1
}
```

## 步骤 2：创建邮箱

本地部分自己随机生成（如 `agnes` + 8 位小写字母数字），密码随机生成（如 16 位以上，含大小写和符号）。

```http
POST https://api.mail.tm/accounts
Content-Type: application/json
```

```json
{
  "address": "agnesxxxxxxxx@euploading.com",
  "password": "<随机密码>"
}
```

成功响应 `201 Created`：

```json
{
  "id": "6b0d18532b5b0fbcf7063f50",
  "address": "agnesxxxxxxxx@euploading.com",
  "quota": 40000000,
  "used": 0,
  "isDisabled": false,
  "isDeleted": false,
  "createdAt": "2026-11-30T06:31:47+00:00"
}
```

地址已被占用会返回 `422`，换一个本地部分重试即可。创建成功后立即把 `address` 和 `password` 存到文件里。

## 步骤 3：拿 token

```http
POST https://api.mail.tm/token
Content-Type: application/json
```

```json
{
  "address": "agnesxxxxxxxx@euploading.com",
  "password": "<密码>"
}
```

响应 `200`：

```json
{
  "id": "...",
  "token": "<一长串 JWT>"
}
```

之后所有请求都带请求头：

```http
Authorization: Bearer <token>
```

## 步骤 4：轮询收件箱等验证码

没有专门的“验证码接口”，靠轮询列表实现：

```http
GET https://api.mail.tm/messages
Authorization: Bearer <token>
```

空收件箱响应：

```json
{
  "hydra:member": [],
  "hydra:totalItems": 0
}
```

每 5 秒查一次；发现 `hydra:member` 里出现新邮件，记下它的 `id`。

## 步骤 5：读邮件全文并提取验证码

```http
GET https://api.mail.tm/messages/{id}
Authorization: Bearer <token>
```

响应包含 `subject`、`from.address`、`text`（纯文本正文）、`html` 等字段。对 `text` 用正则 `\b\d{4,8}\b` 提取第一个 4–8 位数字，即为验证码；找不到就把正文全文输出给用户看。

## 完整流程（一句话）

`GET /domains` → `POST /accounts` → 保存地址+密码 → `POST /token` → 每 5 秒 `GET /messages` → 有新邮件就 `GET /messages/{id}` → 正则提取验证码。

## 备用

Mail.gw（`https://api.mail.gw`）接口协议与 Mail.tm 完全相同，Mail.tm 不可用时把 Base URL 换过去即可，代码不用改。
