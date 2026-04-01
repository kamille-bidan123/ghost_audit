# 接口审计报告

## 1. 审计入口
- 审计函数：`api.emails.read`
- 路由/URL：`GET /ghost/api/admin/emails/:id`
- 文件位置：
  - [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):357
  - [ghost/core/core/server/api/endpoints/emails.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/emails.js):31
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | URL path | string | 是 | 邮件主键 |
| 查询参数 | `fields` | query string | string | 是 | endpoint 显式允许 `html`, `plaintext`, `subject` |
| 认证上下文 | session / admin token | `mw.authAdminApi` | cookie / Authorization | 是 | integration token 不可调用 |

## 3. 数据流分析

1. 路由位于 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):357。
2. 控制器 [ghost/core/core/server/api/endpoints/emails.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/emails.js):31：
   - 接收 `id`
   - 允许 `fields`
   - validation 层显式允许的字段为 `html`、`plaintext`、`subject`
   - 通过 `models.Email.findOne(frame.data, frame.options)` 读取模型
3. 若模型不存在则返回 `NotFoundError`。
4. 由于 endpoint 层允许 `html/plaintext`，客户端可以直接请求邮件正文内容，而不只是元数据。

## 4. 漏洞列表

### 漏洞 1: 接口显式允许读取 `html`/`plaintext` 正文，存在敏感邮件内容暴露风险
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  `read` 接口的 `fields` 白名单明确包含 `html` 和 `plaintext`。这意味着任何能访问后台的操作者都可按邮件 ID 拉取完整邮件正文，包括营销内容、个性化模板、跟踪链接设计和潜在内部文案。
- 漏洞触发数据流：
  `GET /emails/:id?fields=html,plaintext,subject` -> `models.Email.findOne(frame.data, frame.options)` -> 返回指定邮件内容字段。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/emails/EMAIL_ID?fields=html,plaintext,subject HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/ghost/api/admin/emails/EMAIL_ID?fields=html,plaintext,subject' \
    -H 'Authorization: Ghost STAFF_TOKEN'
  ```
- 影响：
  可泄露完整营销邮件内容、跟踪链接布局和运营策略细节。
- 利用前提：
  需要后台权限。
- 现有防护：
  integration token 不可用；仅限后台鉴权。
- 绕过/失败原因分析：
  这是接口设计显式允许的暴露面。

### 漏洞 2: 通过顺序枚举 `id` 可批量抽取历史邮件内容，形成高价值内容抓取面
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  接口按 `id` 精确读取邮件内容，没有看到额外的对象级访问限制。具备后台访问权的攻击者可以先从列表接口拿到 ID，再逐一请求正文内容。
- 漏洞触发数据流：
  `GET /emails` 枚举 ID -> `GET /emails/:id?fields=html,plaintext` -> 逐封抽取内容。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/emails/:id?fields=html,plaintext HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  for id in $(cat email_ids.txt); do
    curl -s "https://target/ghost/api/admin/emails/$id?fields=html,plaintext" \
      -H 'Authorization: Ghost TOKEN' >> emails.json
  done
  ```
- 影响：
  支持对历史邮件库进行系统性内容抓取。
- 利用前提：
  需要后台权限。
- 现有防护：
  无匿名访问。
- 绕过/失败原因分析：
  这是与列表接口组合后的自然攻击路径。

### 漏洞 3: `subject`/`html`/`plaintext` 的返回可能包含可复用跟踪和退订链接模式
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  邮件正文中可能带有成员级跟踪、退订或点击跳转 URL 模式。虽然单封邮件模板未必包含可直接复用的令牌，但接口暴露了模板构造和链接参数模式，有助于后续钓鱼仿造。
- 漏洞触发数据流：
  `fields=html,plaintext` -> 返回邮件正文 -> 攻击者分析链接结构。
- 漏洞触发 URL 参数构造：
  ```http
  GET /ghost/api/admin/emails/EMAIL_ID?fields=html,plaintext HTTP/1.1
  Host: target
  ```
- 漏洞利用脚本或命令行：
  ```bash
  curl -s 'https://target/ghost/api/admin/emails/EMAIL_ID?fields=html,plaintext' \
    -H 'Authorization: Ghost TOKEN' | jq .
  ```
- 影响：
  主要是情报价值和仿冒价值提升。
- 利用前提：
  需要邮件正文中实际存在这类链接。
- 现有防护：
  endpoint 只允许固定字段。
- 绕过/失败原因分析：
  需运行态验证邮件正文内容结构。

## 5. 待验证点
- 需要确认默认读取是否会附带额外字段。
- 需要对实际邮件样本验证是否包含敏感链接模式或外部供应商标识。

## 6. 结论
`GET /ghost/api/admin/emails/:id` 是邮件内容暴露面最直接的接口。风险不在于认证绕过，而在于后台任何具备该权限的主体都可读取完整邮件正文，情报价值较高。
