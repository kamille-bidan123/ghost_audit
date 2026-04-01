# 接口审计报告

## 1. 审计入口
- 审计函数：`api.automatedEmails.sendTestEmail`
- 路由/URL：`POST /ghost/api/admin/automated_emails/:id/test`
- 文件位置：
  - `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js`
  - `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/automated-emails.js`
  - `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/member-welcome-emails/service.js`
- 认证要求：需要 `shared.middleware.brute.previewEmailLimiter` + `mw.authAdminApi` + API 权限检查（`permissions: {method: 'edit'}`）

## 2. 外部输入列表
| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | `req.params.id` | 字符串 | 是 | 自动化邮件记录 ID |
| Body | `email` | `frame.data.email` | Email 字符串 | 是 | 测试邮件接收人 |
| Body | `subject` | `frame.data.subject` | 非空字符串 | 是 | 测试主题 |
| Body | `lexical` | `frame.data.lexical` | JSON 字符串 | 是 | 邮件正文的 Lexical 内容 |
| Header | `Authorization` / Cookie | `mw.authAdminApi` | 字符串 | 是 | 管理员 session 或 admin token |
| Header | `Origin` / `Referrer` | session 认证链 | URL | 是 | session 路径下参与来源校验 |

## 3. 数据流分析
1. 路由定义在 `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js`：
   `router.post('/automated_emails/:id/test', shared.middleware.brute.previewEmailLimiter, mw.authAdminApi, http(api.automatedEmails.sendTestEmail));`
2. 首先经过 `shared.middleware.brute.previewEmailLimiter`，定义在 `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/shared/middleware/brute.js`。该限流器以固定 key `preview_email_blocked` 进行限制，主要用于防止测试邮件被滥用发送。
3. 随后进入 `mw.authAdminApi`，定义在 `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js`。该链包括：
   - `auth.authenticate.authenticateAdminApi`
   - `auth.authorize.authorizeAdminApi`
   - `apiMw.updateUserLastSeen`
   - `apiMw.cors`
   - `adminSSLAndHostRedirect`
   - `prettyUrls`
   - `tokenPermissionCheck`
4. 对于 session 认证，`session.authenticate` 会调用 `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/auth/session/session-service.js` 中的 `getUserForSession()`，其中执行 `cookieCsrfProtection(req, session)`，要求 `Origin/Referrer` 与 session.origin 一致。
5. `http(api.automatedEmails.sendTestEmail)` 进入 `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/automated-emails.js`。该 endpoint 声明：
   - `options: ['id']`
   - `data: ['email', 'subject', 'lexical']`
   - `permissions: {method: 'edit'}`
6. 输入验证由 `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/validators/input/automated_emails.js` 的 `sendTestEmail()` 处理：
   - `email` 必须满足 `validator.isEmail`
   - `subject` 必须是非空字符串
   - `lexical` 必须是非空字符串且可被 `JSON.parse`
7. 通过验证后，endpoint 调用 `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/member-welcome-emails/service.js` 中 `memberWelcomeEmailService.api.sendTestEmail({email, subject, lexical, automatedEmailId: frame.options.id})`。
8. `sendTestEmail()` 先执行 `AutomatedEmail.findOne({id: automatedEmailId})` 确认目标自动化邮件存在；然后以调用者提供的 `subject` 和 `lexical` 构造测试成员对象 `{name: 'Jamie Larson', email}`。
9. 接着调用 `this.#renderer.render({lexical, subject, member: testMember, siteSettings: this.#getSiteSettings()})` 渲染 HTML/TEXT 邮件内容；之后获取当前 newsletter sender 配置并调用 `GhostMailer.send()` 发件。
10. 该接口的敏感操作点包括：
   - 管理员权限验证
   - 解析并渲染 Lexical 邮件内容
   - 向外部邮箱发送邮件
   - 使用 URL/站点配置拼接邮件内容

## 4. 漏洞列表

### 漏洞 1: 管理员可向任意邮箱发送自定义测试邮件
- 结论：存在
- 漏洞等级：低
- 漏洞原理：该接口设计上允许已授权管理员提交任意 `email`、`subject` 和 `lexical`，并触发真实发信。这不属于未授权漏洞，但它意味着拥有该权限的账户可把 Ghost 当作“低频自定义邮件发信器”使用。
- 漏洞触发数据流：`POST body(email,subject,lexical) -> validator -> memberWelcomeEmailService.sendTestEmail -> renderer.render -> GhostMailer.send`。
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/automated_emails/664f2f1234567890abcdef12/test HTTP/1.1
Content-Type: application/json

{
  "email": "attacker@example.com",
  "subject": "custom subject",
  "lexical": "{\"root\":{\"children\":[],\"direction\":null,\"format\":\"\",\"indent\":0,\"type\":\"root\",\"version\":1}}"
}
```
- 漏洞利用脚本或命令行：
```bash
curl 'https://target/ghost/api/admin/automated_emails/664f2f1234567890abcdef12/test' \
  -X POST \
  -H 'Content-Type: application/json' \
  -H 'Cookie: ghost-admin-api-session=REDACTED' \
  --data '{"email":"attacker@example.com","subject":"custom subject","lexical":"{\"root\":{\"children\":[],\"direction\":null,\"format\":\"\",\"indent\":0,\"type\":\"root\",\"version\":1}}"}'
```
- 影响：具备权限的管理员可对任意收件人发送测试邮件，可能被滥用于钓鱼演练、品牌滥用或邮件内容探测。
- 利用前提：需要有效后台权限。
- 现有防护：管理员认证、权限检查、预览邮件限流。
- 绕过/失败原因分析：没有未授权绕过路径；风险来自授权后能力范围本身。

### 漏洞 2: 邮件内容渲染安全依赖下游 Lexical 渲染器
- 结论：待验证
- 漏洞等级：中
- 漏洞原理：接口直接接受调用者提供的 `lexical` JSON 并交给邮件渲染器处理。若渲染器在节点白名单、URL 方案限制、HTML 转义或卡片渲染上存在缺陷，可能产生邮件 HTML 注入、恶意链接注入或品牌滥用。
- 漏洞触发数据流：`body.lexical -> validators/input/automated_emails.js (仅 JSON.parse) -> MemberWelcomeEmailRenderer.render(...) -> HTML/TEXT 输出 -> GhostMailer.send()`。
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/automated_emails/664f2f1234567890abcdef12/test HTTP/1.1
Content-Type: application/json

{
  "email": "attacker@example.com",
  "subject": "test",
  "lexical": "{\"root\":{\"children\":[{\"type\":\"paragraph\",\"children\":[{\"type\":\"link\",\"url\":\"javascript:alert(1)\",\"children\":[{\"type\":\"text\",\"text\":\"click\"}]}],\"version\":1}],\"direction\":null,\"format\":\"\",\"indent\":0,\"type\":\"root\",\"version\":1}}"
}
```
- 漏洞利用脚本或命令行：
```bash
curl 'https://target/ghost/api/admin/automated_emails/664f2f1234567890abcdef12/test' \
  -X POST \
  -H 'Content-Type: application/json' \
  -H 'Cookie: ghost-admin-api-session=REDACTED' \
  --data @payload.json
```
- 影响：若渲染器存在缺陷，可能生成恶意邮件 HTML、危险链接或污染邮件模板。
- 利用前提：需要后台权限，且渲染器存在实际输出安全缺陷。
- 现有防护：仅验证 `lexical` 是合法 JSON；此处未见内容级安全校验。
- 绕过/失败原因分析：当前证据只能确认“原样交给渲染器处理”，是否可利用需结合 `MemberWelcomeEmailRenderer` 与相关 lexical 渲染链进一步验证。

## 5. 待验证点
- `MemberWelcomeEmailRenderer.render()` 对 Lexical 节点、URL 协议和 HTML 输出的具体约束。
- `GhostMailer.send()` 是否会对 HTML 再做额外处理。
- 该接口对应的 `edit automated_emails` 权限是否会授予集成 token，若会则能力外溢面更大。

## 6. 结论
该接口的主风险不是传统注入，而是“已授权高权限用户可触发真实发信”和“渲染安全依赖下游 Lexical 邮件渲染器”。当前代码在认证、权限和基础参数校验上较完整，但对 `lexical` 只做 JSON 级验证，内容安全需继续下钻渲染链确认。
