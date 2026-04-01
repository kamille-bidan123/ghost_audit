# 接口审计报告

## 1. 审计入口
- 审计函数：`api.session.delete`
- 路由/URL：`DELETE /ghost/api/admin/session`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js:274`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Cookie | `ghost-admin-api-session` | Header | Session Cookie | 是 | 后台会话 |
| 认证头 | `Authorization` | Header | `Ghost <jwt>` | 是 | Admin API token |
| 来源头 | `Origin` / `Referrer` | Header | URL | 是 | Session 认证时做来源绑定 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):274 注册为 `DELETE /ghost/api/admin/session`，中间件为 `mw.authAdminApi`，处理器为 `http(api.session.delete)`。
2. `mw.authAdminApi` 允许两种主要认证方式：
   - Admin session
   - Admin API token
3. endpoint 位于 [ghost/core/core/server/api/endpoints/session.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/session.js):62 的 `delete()`：
   - 返回中间件 `logoutSessionMw`
   - 调用 `auth.session.logout(req, res, next)`
4. `auth.session.logout` 在 [ghost/core/core/server/services/auth/session/middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/auth/session/middleware.js):29：
   - 调用 `sessionService.removeUserForSession(req, res)`
   - 然后 `res.sendStatus(204)`
5. `removeUserForSession` 在 [ghost/core/core/server/services/auth/session/session-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/auth/session/session-service.js):320：
   - 读取当前 session
   - 若启用 email MFA，则清空 `session.verified`
   - 将 `session.user_id = undefined`
6. 这个接口只会注销“当前请求绑定的后台 session”。它不删除所有 session，也不接受目标用户 ID。
7. 若调用者走 Admin API token 而不是 session，则 `mw.authAdminApi` 可能通过，但 `removeUserForSession()` 仍依赖 `getSession(req,res)`，最终效果取决于请求里是否同时存在 session cookie。

## 4. 漏洞列表

### 漏洞 1: API token 可进入会话注销路径，行为边界不清晰
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  该接口的认证中间件允许 API token 通过，但真正的注销逻辑操作的是服务端 session。若请求使用 API token 且未附带 session cookie，函数语义就变得不清晰：它究竟应该拒绝、空操作，还是错误地创建/修改一个空 session。当前代码未在入口处强制“仅 session 调用”。
- 漏洞触发数据流：
  `DELETE /ghost/api/admin/session`
  -> `mw.authAdminApi`
  -> `api.session.delete`
  -> `auth.session.logout`
  -> `sessionService.removeUserForSession`
  -> 依赖当前 session 存在
- 漏洞触发 URL 参数构造：
```http
DELETE /ghost/api/admin/session HTTP/1.1
Host: target
Authorization: Ghost ADMIN_API_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/session' \
  -X DELETE \
  -H 'Authorization: Ghost REDACTED'
```
- 影响：
  更偏向接口语义和边界一致性问题，而不是直接高危漏洞；但若运行态出现异常分支，可能引入不可预期的 session 行为。
- 利用前提：
  需要有效 token 或 session。
- 现有防护：
  Session 来源绑定、Admin API token 校验。
- 绕过/失败原因分析：
  在正常场景下，这个接口大概率只会注销当前 session，不具备越权注销他人的能力。

## 5. 待验证点
- 仅携带 Admin API token、不带 cookie 调用该接口时的真实返回和副作用。
- 带 token + 别人的 session cookie 的混合请求是否可能影响 cookie 对应会话。
- 前端是否只通过 session 场景调用该接口。

## 6. 结论
该接口当前未见明确高危漏洞，主要是一个“会话接口对 token 请求是否处理得足够干净”的边界问题。建议在实现上明确要求 session-only，减少语义歧义。
