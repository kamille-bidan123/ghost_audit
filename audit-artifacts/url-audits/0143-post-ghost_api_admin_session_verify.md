# 接口审计报告

## 1. 审计入口
- 审计函数：`api.session.sendVerification`
- 路由/URL：`POST /ghost/api/admin/session/verify`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js:273`
- 认证要求：无显式 `mw.authAdminApi`；依赖当前后台 session 上下文，受 `shared.middleware.brute.sendVerificationCode` 限制

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Cookie | `ghost-admin-api-session` | Header | Session Cookie | 是 | 用于定位待验证后台会话 |
| Header | `Origin` / `Referrer` | Header | URL | 是 | 本接口本身未显式校验 |
| Header | `User-Agent` | Header | string | 是 | 已在登录阶段写入 session，用于邮件设备描述 |
| 网络层 | `req.ip` | 反向代理/连接信息 | IP | 条件可控 | 参与限速与邮件内容 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):273 注册为 `POST /ghost/api/admin/session/verify`，仅经过 `shared.middleware.brute.sendVerificationCode`。
2. `sendVerificationCode` 位于 [ghost/core/core/server/web/shared/middleware/brute.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/shared/middleware/brute.js):48：
   - key 固定为 `send_verification_code`
   - 仅按 IP 限速，不绑定具体 session 或 user
3. endpoint 位于 [ghost/core/core/server/api/endpoints/session.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/session.js):64 的 `sendVerification()`：
   - 直接调用 `auth.session.sendAuthCode(req, res, next)`
4. `sendAuthCode` 位于 [ghost/core/core/server/services/auth/session/middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/auth/session/middleware.js):54：
   - 调用 `sessionService.sendAuthCodeToUser(req, res)`
   - 成功后返回 `200`
5. `sendAuthCodeToUser` 位于 [ghost/core/core/server/services/auth/session/session-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/auth/session/session-service.js):229：
   - 通过 `getSession(req,res)` 读取当前 session
   - `generateAuthCodeForUser` 根据 `session.user_id` 和 `admin_session_secret` 生成 6 位 TOTP
   - `findUserById({id: session.user_id})` 读取后台用户邮箱
   - 构造设备/位置邮件并发送给用户
6. 该路径未经过 `getUserForSession()`，因此不会触发 `cookieCsrfProtection(req, session)`；也没有单独校验 `session.origin` 与当前请求 `Origin/Referrer` 一致。
7. session cookie 在 HTTPS 下配置为 `SameSite=None`，见 [ghost/core/core/server/services/auth/session/express-session.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/auth/session/express-session.js):19。

## 4. 漏洞列表

### 漏洞 1: 验证码重发接口缺少 session 级来源校验，可被跨站触发邮件轰炸
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  此接口直接基于 cookie 里的后台 session 发送验证码邮件，但没有走 `getUserForSession()` 的 `cookieCsrfProtection`。在 HTTPS 部署下，cookie `SameSite=None`，浏览器可在跨站请求中自动带上 `ghost-admin-api-session`。因此，第三方站点可以诱导已登录或待验证的管理员浏览器向该接口发起 POST，请求命中后会持续向管理员邮箱发送登录验证码邮件，形成跨站邮件轰炸或社工干扰。
- 漏洞触发数据流：
  第三方页面发起跨站 POST
  -> 浏览器自动附带 `ghost-admin-api-session`
  -> `POST /ghost/api/admin/session/verify`
  -> `sendVerificationCode` 限速
  -> `api.session.sendVerification`
  -> `sessionService.sendAuthCodeToUser`
  -> 邮件发送到 `session.user_id` 对应邮箱
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/session/verify HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=...
Origin: https://evil.example
```
- 漏洞利用脚本或命令行：
```html
<form action="https://target/ghost/api/admin/session/verify" method="POST">
</form>
<script>
document.forms[0].submit();
</script>
```
```bash
curl -i 'https://target/ghost/api/admin/session/verify' \
  -X POST \
  -H 'Origin: https://evil.example' \
  -H 'Cookie: ghost-admin-api-session=REDACTED'
```
- 影响：
  可造成管理员邮箱验证码轰炸、社工混淆和认证流程干扰。若与其他钓鱼场景联动，可能提高验证码骗取成功率。
- 利用前提：
  目标管理员浏览器中存在可用后台 session，且站点通过 HTTPS 使 cookie 为 `SameSite=None`。
- 现有防护：
  按 IP 的发送限速。
- 绕过/失败原因分析：
  固定 key + IP 限速只能降低单源频率，无法阻断低速跨站触发，也不能识别针对某个用户的重复骚扰。
- 修复建议：
  在该接口引入和后台 session 鉴权一致的 origin/session CSRF 校验；同时将限速 key 绑定 session 或 user。

## 5. 待验证点
- 浏览器端实际是否允许跨站表单或 `fetch(credentials: "include")` 命中该接口，需要结合响应头与 CORS 行为运行态确认。
- session 中 `user_id` 为空但 cookie 存在时，接口返回与副作用如何。
- 邮件基础设施是否还有额外的频率限制，可能影响实际可利用性。

## 6. 结论
该接口的主要问题不是验证码算法，而是“发送验证码”这一步没有复用后台 session 的来源校验。对于管理员邮箱，这足以构成现实的骚扰与社工辅助面，应优先补上 CSRF/session origin 检查。
