# 接口审计报告

## 1. 审计入口
- 审计函数：`api.session.add`
- 路由/URL：`POST /ghost/api/admin/session`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js:268`
- 认证要求：匿名可访问，受 `shared.middleware.brute.globalBlock` 与 `shared.middleware.brute.userLogin` 限制

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Body | `username` | JSON Body | string/email | 是 | 登录用户名 |
| Body | `password` | JSON Body | string | 是 | 登录密码 |
| Body | `token` | JSON Body | 6 位验证码 | 是 | 可选，随首次登录一并提交 |
| Header | `Origin` / `Referrer` | Header | URL | 是 | 用于新建 session 的来源绑定 |
| Header | `User-Agent` | Header | string | 是 | 写入 session，并进入验证码邮件内容 |
| 网络层 | `req.ip` | 反向代理/连接信息 | IP | 条件可控 | 参与 session 记录与限速 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):268 注册为 `POST /ghost/api/admin/session`，依次经过：
   - `shared.middleware.brute.globalBlock`
   - `shared.middleware.brute.userLogin`
   - `http(api.session.add)`
2. endpoint 位于 [ghost/core/core/server/api/endpoints/session.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/session.js):11 的 `add(frame)`：
   - 检查 `frame.data.username/password`
   - 调用 `models.User.getByEmail(object.username)` 读取用户
   - 若用户存在且 `!user.hasLoggedIn()`，设置 `skipVerification = true`
   - 调用 `models.User.check({email: object.username, password: object.password})` 校验口令
3. 认证成功后返回一个中间件函数：
   - 执行 `req.brute.reset()`
   - 写入 `req.user` 与 `req.skipVerification`
   - 进入 `auth.session.createSession(req, res, next)`
4. `createSession` 位于 [ghost/core/core/server/services/auth/session/middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/auth/session/middleware.js):4：
   - `req.skipVerification === true` 时直接走 `createVerifiedSessionForUser`
   - 否则走 `createSessionForUser`
   - 若 session 已验证则返回 `201`
   - 否则调用 `sendAuthCodeToUser` 发送邮件验证码，再抛出 `Needs2FAError`
5. `createSessionForUser` 位于 [ghost/core/core/server/services/auth/session/session-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/auth/session/session-service.js):105：
   - 通过 `express-session` 取当前 session
   - 读取 `Origin` 或 `Referrer`，写入 `session.origin`
   - 写入 `session.user_id`、`session.user_agent`、`session.ip`
   - 若 body 带 `token`，调用 `otp.verify(session.user_id, req.body.token, secret)`，成功则直接 `session.verified = true`
6. OTP 逻辑位于 [ghost/core/core/server/services/auth/otp.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/auth/otp.js):1：
   - token 仅由 `admin_session_secret + userId` 派生
   - `totp.options = {digits: 6, step: 60, window: [10, 10]}`
7. session cookie 配置位于 [ghost/core/core/server/services/auth/session/express-session.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/auth/session/express-session.js):13：
   - 名称 `ghost-admin-api-session`
   - `HttpOnly`
   - HTTPS 下 `SameSite=None`、`Secure=true`
   - `maxAge = 6 months`

## 4. 漏洞列表

### 漏洞 1: 首次登录用户绕过设备/邮箱二次验证
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  登录入口在密码校验前先读取用户对象，只要目标账号满足 `!user.hasLoggedIn()`，就会把 `skipVerification` 置为 `true`。后续 `createSession` 会直接调用 `createVerifiedSessionForUser`，不再执行邮件验证码挑战。对于“首次登录的有效账号”，只要攻击者已经知道密码，就能绕过新设备验证直接取得已验证后台 session。
- 漏洞触发数据流：
  `POST /ghost/api/admin/session`
  -> `api.session.add`
  -> `models.User.getByEmail`
  -> `if (user && !user.hasLoggedIn()) skipVerification = true`
  -> `models.User.check`
  -> `auth.session.createSession`
  -> `createVerifiedSessionForUser`
  -> `session.verified = true`
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/session HTTP/1.1
Host: target
Origin: https://target
Content-Type: application/json

{
  "username": "invited-admin@example.com",
  "password": "KnownOrReusedPassword123!"
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/session' \
  -X POST \
  -H 'Origin: https://target' \
  -H 'Content-Type: application/json' \
  --data '{"username":"invited-admin@example.com","password":"KnownOrReusedPassword123!"}'
```
- 影响：
  降低后台账号首登保护强度。若邀请链路、密码重用、弱密码或凭证泄露已经发生，这个逻辑会放大入侵成功率。
- 利用前提：
  攻击者需要知道首次登录用户的正确密码。
- 现有防护：
  登录口令校验、全局/IP 限速、来源头要求。
- 修复建议：
  不要基于 `hasLoggedIn()` 跳过验证；首次登录反而应强制二次验证或邀请令牌绑定校验。

### 漏洞 2: 登录接口允许把 OTP 与口令在同一请求中合并提交，压缩验证链路
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  `createSessionForUser` 会在创建 session 时直接消费 `req.body.token`。这意味着攻击者如果已拿到某个用户当前有效 OTP，无需先走“口令登录 -> 收到待验证状态 -> 再调用 verify”两步流程，可以在一次请求中同时提交密码与 OTP，直接拿到 `201` 已验证会话。
- 漏洞触发数据流：
  `POST /ghost/api/admin/session`
  -> `models.User.check`
  -> `createSessionForUser`
  -> `otp.verify(session.user_id, req.body.token, secret)`
  -> `session.verified = true`
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/session HTTP/1.1
Host: target
Origin: https://target
Content-Type: application/json

{
  "username": "admin@example.com",
  "password": "Password123!",
  "token": "123456"
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/session' \
  -X POST \
  -H 'Origin: https://target' \
  -H 'Content-Type: application/json' \
  --data '{"username":"admin@example.com","password":"Password123!","token":"123456"}'
```
- 影响：
  本身不是独立高危漏洞，但会缩短攻击链，方便自动化撞库后直接尝试验证码联动攻击。
- 利用前提：
  需要正确密码，且同时掌握有效 OTP。
- 现有防护：
  `userLogin` 限速。
- 修复建议：
  将 OTP 验证固定在独立接口和独立 challenge 状态上，不在主登录接口直接接受 `token`。

## 5. 待验证点
- `userLogin` 仅按固定 key `user_login` + IP 限速，是否足以抑制针对单一账号的分布式密码猜测，需要运行态验证。
- `window: [10,10]` 的 TOTP 容忍范围较大，实际可接受时间窗口需要结合 `otplib` 运行时确认。
- 若代理层错误信任客户端 IP，`req.ip` 记录和限速强度会下降。

## 6. 结论
该接口的核心风险在于“首次登录自动跳过设备/邮箱验证”。这不是边界噪音，而是明确的认证强度下降点。其次，主登录接口直接接受 OTP 会压缩攻击链路。建议优先修复首次登录绕过逻辑。
