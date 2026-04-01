# 接口审计报告

## 1. 审计入口
- 审计函数：`api.authentication.resetAllPasswords`
- 路由/URL：`POST /ghost/api/admin/authentication/global_password_reset`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js:293`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| URL | 无业务参数 | HTTP Path | 固定路径 | 否 | 主要风险来自调用权限 |
| 认证头 | `Authorization` | Header | `Ghost <jwt>` | 是 | 可走 Admin API token |
| Cookie | `ghost-admin-api-session` | Header | Session Cookie | 是 | 可走后台 Session |
| 查询参数 | `god_mode` | Query | 布尔 | 是 | 仅开发环境下对 integration token 有特殊分支 |
| 会话来源 | `Origin`/`Referrer` | Header | URL | 是 | Session 认证时用于 CSRF 保护 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):293 注册为 `POST /ghost/api/admin/authentication/global_password_reset`，中间件为 `mw.authAdminApi`，最终处理器为 `http(api.authentication.resetAllPasswords)`。
2. `mw.authAdminApi` 定义在 [ghost/core/core/server/web/api/endpoints/admin/middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js):98，调用链为：
   - `auth.authenticate.authenticateAdminApi`
   - `auth.authorize.authorizeAdminApi`
   - `apiMw.updateUserLastSeen`
   - `apiMw.cors`
   - `adminSSLAndHostRedirect`
   - `prettyUrls`
   - `tokenPermissionCheck`
3. `authenticateAdminApi` 来自 [ghost/core/core/server/services/auth/authenticate.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/auth/authenticate.js):6，会依次尝试：
   - `apiKeyAuth.admin.authenticate`
   - `session.authenticate`
4. Session 认证最终进入 [ghost/core/core/server/services/auth/session/session-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/auth/session/session-service.js):337 的 `getUserForSession()`，其中会执行 `cookieCsrfProtection(req, session)`，要求 `Origin/Referrer` 与创建 session 时保存的 `session.origin` 一致。
5. 若使用 API token，则会先经过 [ghost/core/core/server/services/auth/api-key/admin.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/auth/api-key/admin.js) 对 `kid`、secret、audience、maxAge 做校验。
6. 认证通过后，`tokenPermissionCheck` 仅限制 integration token 的允许资源，以及 staff token 的 `/db` 和 `/users/owner` 两个敏感路径；本接口不在 integration token allowlist 中，因此 integration token 默认无法调用，但 staff token/session 用户可以继续进入权限系统。
7. 接口主体在 [ghost/core/core/server/api/endpoints/authentication.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/authentication.js):206 的 `resetAllPasswords`，调用：
   - `userService.resetAllPasswords(frame.options)`
   - `deleteAllSessions()`
8. `userService.resetAllPasswords` 位于 [ghost/core/core/server/services/users.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/users.js):54，逻辑是：
   - 开启事务
   - 查询所有用户
   - 将所有用户 `status` 更新为 `locked`
   - 为每个用户生成密码重置 token
   - 发送重置邮件
9. 事务结束后，`deleteAllSessions()` 清空会话存储，导致所有现有管理员会话失效。
10. 该接口的敏感操作点为：
   - 批量锁定全部用户
   - 批量发送密码重置邮件
   - 删除所有会话

## 4. 漏洞列表

### 漏洞 1: 高影响管理操作的权限边界需重点验证
- 结论：待验证
- 漏洞等级：中
- 漏洞原理：
  该接口会锁定所有用户并清空所有会话，属于全局破坏性管理动作。源码中路由层要求 `mw.authAdminApi`，endpoint 层使用 `permissions: true`，但本次静态分析没有继续展开 Ghost 权限框架对 `authentication.resetAllPasswords` 的精细授权映射，因此无法仅凭当前代码片段确认是否仅限 Owner，还是其他高权限 staff 也可触发。
- 漏洞触发数据流：
  `POST /ghost/api/admin/authentication/global_password_reset`
  -> `mw.authAdminApi`
  -> `api.authentication.resetAllPasswords`
  -> `Users.resetAllPasswords`
  -> 锁定所有用户
  -> 发送所有重置邮件
  -> `deleteAllSessions()`
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/authentication/global_password_reset HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=...
Origin: https://target
Content-Length: 0
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/authentication/global_password_reset' \
  -X POST \
  -H 'Origin: https://target' \
  -H 'Cookie: ghost-admin-api-session=REDACTED'
```
- 影响：
  若权限边界过宽，具备普通管理员或 staff token 的攻击者可触发站点级拒绝服务和强制密码重置流程。
- 利用前提：
  需要可通过 `mw.authAdminApi` 的身份。
- 现有防护：
  Session CSRF 来源校验、Admin API token 校验、Ghost 权限系统。
- 绕过/失败原因分析：
  目前没有证据表明匿名用户或 integration token 可以直接触发；风险集中在“已认证但权限可能过宽”的情形，需运行环境验证不同角色是否可调用。

## 5. 待验证点
- `permissions: true` 对本接口在 Ghost 权限系统中的具体资源/动作映射是什么。
- Owner、Admin、Editor、Staff token 对该接口的真实访问结果。
- 若使用 staff token，`tokenPermissionCheck` 只屏蔽了 `/db` 和 `/users/owner`，是否会对本接口放行。

## 6. 结论
该接口本身未见匿名可利用的数据注入点，但它是一个高破坏性全局管理动作。当前最重要的问题不是输入校验，而是“谁可以调用它”。建议优先做角色级授权验证和操作审计。
