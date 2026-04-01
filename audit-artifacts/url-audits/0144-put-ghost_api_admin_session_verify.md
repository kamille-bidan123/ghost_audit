# 接口审计报告

## 1. 审计入口
- 审计函数：`api.session.verify`
- 路由/URL：`PUT /ghost/api/admin/session/verify`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js:274`
- 认证要求：无显式 `mw.authAdminApi`；依赖当前后台 session 上下文，受 `shared.middleware.brute.userVerification` 限制

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Body | `token` | JSON Body | 6 位验证码 | 是 | 用户输入验证码 |
| Cookie | `ghost-admin-api-session` | Header | Session Cookie | 是 | 指向待验证后台会话 |
| Header | `Origin` / `Referrer` | Header | URL | 是 | 本接口本身未显式校验 |
| 网络层 | `req.ip` | 反向代理/连接信息 | IP | 条件可控 | 参与限速 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):274 注册为 `PUT /ghost/api/admin/session/verify`，仅经过 `shared.middleware.brute.userVerification`。
2. `userVerification` 位于 [ghost/core/core/server/web/shared/middleware/brute.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/shared/middleware/brute.js):59：
   - key 固定为 `user_verification`
   - 限速粒度是 IP，不绑定 user、session 或验证码挑战 ID
3. endpoint 位于 [ghost/core/core/server/api/endpoints/session.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/session.js):69 的 `verify()`：
   - 调用 `auth.session.verifyAuthCode(req, res, next)`
4. `verifyAuthCode` 位于 [ghost/core/core/server/services/auth/session/middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/auth/session/middleware.js):63：
   - 调用 `sessionService.verifyAuthCodeForUser(req, res)`
   - 若返回 true，则 `sessionService.verifySession(req, res)` 并返回 `200`
   - 否则返回 `401`
5. `verifyAuthCodeForUser` 位于 [ghost/core/core/server/services/auth/session/session-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/auth/session/session-service.js):151：
   - 通过 `getSession(req,res)` 取当前 session
   - 读取 `session.user_id`
   - 调用 `otp.verify(session.user_id, req.body.token, secret)`
6. OTP 校验位于 [ghost/core/core/server/services/auth/otp.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/auth/otp.js):1：
   - token 种子只有 `admin_session_secret + userId`
   - 未绑定 session id、origin、UA、nonce 或 challenge
   - `window: [10, 10]`，容忍较大的时间偏移
7. 验证成功后 `verifySession(req,res)` 仅把当前 session 的 `verified = true`，不会使验证码失效或与单一 challenge 绑定。

## 4. 漏洞列表

### 漏洞 1: 邮件验证码仅绑定用户，不绑定具体登录会话，可用于并行待验证 session 复用
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  该接口校验 OTP 时只使用 `userId + admin_session_secret` 作为种子，没有把验证码和某一次特定的登录挑战、session id、origin 或随机 nonce 绑定。结果是，同一用户在验证码有效窗口内产生的 6 位码可被复用于该用户任意一个并行的待验证 session。若攻击者已经知道用户密码并能拿到一次有效验证码，就可以把这枚验证码用于自己创建的另一条待验证 session，而不是必须接管受害者原始登录会话。
- 漏洞触发数据流：
  攻击者先用正确密码创建自己的待验证 session
  -> 受害者或攻击者获取该用户当前有效 OTP
  -> `PUT /ghost/api/admin/session/verify`
  -> `verifyAuthCodeForUser`
  -> `otp.verify(session.user_id, token, secret)`
  -> `verifySession`
  -> 攻击者自己的 session 被置为 `verified = true`
- 漏洞触发 URL 参数构造：
```http
PUT /ghost/api/admin/session/verify HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=attacker_pending_session
Content-Type: application/json

{
  "token": "123456"
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/session/verify' \
  -X PUT \
  -H 'Content-Type: application/json' \
  -H 'Cookie: ghost-admin-api-session=ATTACKER_PENDING_SESSION' \
  --data '{"token":"123456"}'
```
- 影响：
  降低邮件验证码的“设备绑定”与“单次挑战绑定”效果，使其退化为“只要拿到该用户当前验证码，就能验证任何并行登录会话”。
- 利用前提：
  攻击者需要先知道用户密码并创建一个待验证 session，同时获取有效 OTP。
- 现有防护：
  密码校验、IP 级验证码尝试限速。
- 修复建议：
  将验证码与具体 session/challenge nonce 绑定；验证成功后立即使该 challenge 失效，避免跨 session 复用。

### 漏洞 2: 验证接口限速未绑定用户或 session，可能放大分布式验证码穷举
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  `userVerification` 中间件 key 固定为 `user_verification`，仅按 IP 限流。对于验证码这种低熵输入，如果攻击者能分布式轮换 IP，对同一个待验证账号发起尝试时不会共享同一个“按用户”配额。
- 漏洞触发数据流：
  `PUT /ghost/api/admin/session/verify`
  -> `shared.middleware.brute.userVerification`
  -> key 固定为 `user_verification`
  -> 不区分目标用户/session
- 漏洞触发 URL 参数构造：
```http
PUT /ghost/api/admin/session/verify HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=...
Content-Type: application/json

{
  "token": "000000"
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/session/verify' \
  -X PUT \
  -H 'Content-Type: application/json' \
  -H 'Cookie: ghost-admin-api-session=REDACTED' \
  --data '{"token":"000000"}'
```
- 影响：
  单机上影响有限，但在代理池或多节点来源下，验证码穷举成本会低于“按用户/session 绑定限速”的设计。
- 利用前提：
  需要持有某个待验证 session。
- 现有防护：
  IP 级别验证码限速。
- 绕过/失败原因分析：
  具体可行性取决于底层 `spamPrevention.userVerification()` 的阈值与封禁时长，需运行态确认。

## 5. 待验证点
- `window: [10,10]` 在当前 `otplib` 版本下对应的真实可接受时间窗口，需要运行态确认；若接近 20 个时间步，则 OTP 有效时长会明显偏大。
- 本接口是否会被浏览器跨站 `PUT` 成功命中，取决于 CORS/preflight 与前置代理设置，需要运行态验证。
- session 中 `user_id` 为空、过期或异常时的报错路径是否会泄露可区分状态。

## 6. 结论
该接口最关键的问题是 OTP 只绑定“用户”，没有绑定“具体会话挑战”。这会削弱 Ghost 设计中新设备验证的安全目标。建议优先改为 challenge-based 验证，并把限速粒度从 IP 收紧到 user/session。
