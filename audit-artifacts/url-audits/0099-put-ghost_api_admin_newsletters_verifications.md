# 接口审计报告

## 1. 审计入口
- 审计函数：`api.newsletters.verifyPropertyUpdate`
- 路由/URL：`PUT /ghost/api/admin/newsletters/verifications`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js:379`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求体 | `token` | JSON Body | Magic-link token 字符串 | 是 | 用于确认 newsletter 属性更新 |
| 认证头 | `Authorization` | Header | `Ghost <jwt>` | 是 | 可为 Admin API token |
| Cookie | `ghost-admin-api-session` | Header | Session Cookie | 是 | 后台会话 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):379 注册为 `PUT /ghost/api/admin/newsletters/verifications`，中间件为 `mw.authAdminApi`。
2. 认证流程经由 `mw.authAdminApi`，与其他 admin API 相同。
3. endpoint 位于 [ghost/core/core/server/api/endpoints/newsletters.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/newsletters.js):108 的 `verifyPropertyUpdate`：
   - `permissions: { method: 'edit' }`
   - 读取 `frame.data.token`
   - 调用 `newslettersService.verifyPropertyUpdate(frame.data.token)`
4. `verifyPropertyUpdate()` 在 [ghost/core/core/server/services/newsletters/newsletters-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/newsletters/newsletters-service.js):245：
   - `magicLinkService.getDataFromToken(token)` 解析 token 数据
   - 从 token 中取出 `{id, property, value}`
   - 构造 `attrs[property] = value`
   - 调用 `this.NewsletterModel.edit(attrs, {id})`
   - 设置 `updatedNewsletter.meta.email_verified = property`
5. 这意味着真正决定“改哪个 newsletter、改哪个字段、改成什么值”的核心输入，不来自请求体的普通字段，而是来自 token 解码后的数据。
6. 当前代码未见对 `property` 做显式 allowlist 校验；它依赖上游 token 生成逻辑保证 `property` 只会是预期值，如 `sender_email` 或相关邮箱字段。
7. 敏感操作点：
   - 使用 bearer token 执行 newsletter 属性写入
   - 写入字段名由 token 内容决定

## 4. 漏洞列表

### 漏洞 1: token 解码后的 `property` 未在落库前显式白名单校验
- 结论：待验证
- 漏洞等级：中
- 漏洞原理：
  `verifyPropertyUpdate()` 直接对 token 解码结果做：
  `attrs[property] = value`
  然后调用 `NewsletterModel.edit(attrs, {id})`。如果上游 `magicLinkService.getDataFromToken(token)` 的 token 生成逻辑、签名边界或可重放场景出现问题，攻击面将不是“确认一个邮箱属性”，而是“按 token 指定任意字段写入”。当前函数自身没有做字段白名单收束。
- 漏洞触发数据流：
  `PUT /ghost/api/admin/newsletters/verifications`
  -> `api.newsletters.verifyPropertyUpdate`
  -> `newslettersService.verifyPropertyUpdate(token)`
  -> `magicLinkService.getDataFromToken(token)`
  -> 读取 `{id, property, value}`
  -> `attrs[property] = value`
  -> `NewsletterModel.edit(attrs, {id})`
- 漏洞触发 URL 参数构造：
```http
PUT /ghost/api/admin/newsletters/verifications HTTP/1.1
Host: target
Authorization: Ghost ADMIN_TOKEN
Content-Type: application/json

{
  "token": "MAGIC_LINK_TOKEN"
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/newsletters/verifications' \
  -X PUT \
  -H 'Authorization: Ghost REDACTED' \
  -H 'Content-Type: application/json' \
  -d '{"token":"MAGIC_LINK_TOKEN"}'
```
- 影响：
  若 token 来源或内容可控，将可能扩大为对 newsletter 任意字段更新。
- 利用前提：
  需要能够获取或伪造有效 token。
- 现有防护：
  Admin 认证、magic link token 解码与签名体系、endpoint `permissions`。
- 绕过/失败原因分析：
  目前未见 token 可直接伪造的证据，因此这更像“防御纵深缺口”；问题在于落库前没有最后一道字段白名单约束。

### 漏洞 2: bearer token 模式导致确认链接泄露后可被重放
- 结论：可能存在
- 漏洞等级：低
- 漏洞原理：
  该接口只接受 token 并按 token 内容修改 newsletter 属性。若该 token 出现在邮件、日志、浏览器历史或第三方代理中，被他人获取后即可代为完成属性确认。当前函数自身未见一次性消费或绑定当前管理员身份的逻辑。
- 漏洞触发数据流：
  `PUT /ghost/api/admin/newsletters/verifications`
  -> `token`
  -> `magicLinkService.getDataFromToken`
  -> newsletter 属性更新
- 漏洞触发 URL 参数构造：
```http
PUT /ghost/api/admin/newsletters/verifications HTTP/1.1
Host: target
Authorization: Ghost ADMIN_TOKEN
Content-Type: application/json

{"token":"LEAKED_VERIFICATION_TOKEN"}
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/newsletters/verifications' \
  -X PUT \
  -H 'Authorization: Ghost REDACTED' \
  -H 'Content-Type: application/json' \
  -d '{"token":"LEAKED_VERIFICATION_TOKEN"}'
```
- 影响：
  使 newsletter 邮件属性确认流程变为“持有 token 即可操作”，存在令牌泄露后的重放风险。
- 利用前提：
  需要获取 token。
- 现有防护：
  Admin 认证和 token 签名体系。
- 绕过/失败原因分析：
  若 token 是一次性的或带有短有效期，则风险可下降；需继续验证。

## 5. 待验证点
- token 生成逻辑对 `property` 的约束范围。
- token 是否一次性消费、是否可重放。
- integration token 是否能调用该接口并结合泄露 token 完成属性确认。

## 6. 结论
当前未见直接的公开利用链，但该接口把“写哪个字段”完全交给 token 解码结果，而函数自身没有白名单校验，属于值得继续深挖的关键确认接口。
