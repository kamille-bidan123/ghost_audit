# 接口审计报告

## 1. 审计入口
- 审计函数：`api.memberSigninUrls.read`
- 路由/URL：`GET /ghost/api/admin/members/:id/signin_urls`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js:155`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | URL Path | Member ID | 是 | 目标 member 主键 |
| 认证头 | `Authorization` | Header | `Ghost <jwt>` | 是 | 可为 Admin API token |
| Cookie | `ghost-admin-api-session` | Header | Session Cookie | 是 | 后台会话 |
| 来源头 | `Origin` / `Referrer` | Header | URL | 是 | Session 模式下做来源绑定 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):155 注册为 `GET /ghost/api/admin/members/:id/signin_urls`，中间件为 `mw.authAdminApi`，处理器为 `http(api.memberSigninUrls.read)`。
2. `mw.authAdminApi` 定义于 [ghost/core/core/server/web/api/endpoints/admin/middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js):98，调用链为：
   - `auth.authenticate.authenticateAdminApi`
   - `auth.authorize.authorizeAdminApi`
   - `apiMw.updateUserLastSeen`
   - `apiMw.cors`
   - `adminSSLAndHostRedirect`
   - `prettyUrls`
   - `tokenPermissionCheck`
3. `tokenPermissionCheck` 只按 URL 第一段资源名做 integration token allowlist 判断；对于本接口，第一段资源名是 `members`，而 allowlist 对 `members` 放行 `GET`。因此 integration token 在路由层面可能被允许进入该接口。
4. endpoint 位于 [ghost/core/core/server/api/endpoints/member-signin-urls.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/member-signin-urls.js)：
   - `permissions: true`
   - 调用 `membersService.api.members.get(frame.data, frame.options)` 读取 member
   - 调用 `membersService.api.getMagicLink(model.get('email'), 'signin')`
   - 返回 `{ member_id, url }`
5. `getMagicLink()` 在 [ghost/core/core/server/services/members/members-api/members-api.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/members-api/members-api.js):247：
   - `magicLinkService.getMagicLink({ email, type, tokenData })`
   - 该 token 最终可用于 member 自动登录
6. 这意味着该接口的输出不是普通资料，而是“可直接登录目标 member 账户的 magic link”。
7. 敏感操作点：
   - 以路径参数指定任意 member
   - 生成该 member 的有效 sign-in magic link
   - 通过 API 直接返回给调用方

## 4. 漏洞列表

### 漏洞 1: 路由级授权边界疑似过宽，可能向 integration token 暴露 member 登录链接
- 结论：待验证
- 漏洞等级：高
- 漏洞原理：
  该接口本质上是“为任意 member 生成登录 URL”。如果 integration token 仅因资源名匹配 `members` 就能通过 `tokenPermissionCheck`，则某些本应只具备成员管理/同步能力的集成将额外获得“生成 member 登录链接”的高危能力，进而直接接管 member 账户。
- 漏洞触发数据流：
  `GET /ghost/api/admin/members/:id/signin_urls`
  -> `mw.authAdminApi`
  -> `tokenPermissionCheck`（资源名 `members` + `GET` allowlist）
  -> `api.memberSigninUrls.read`
  -> `membersService.api.members.get(...)`
  -> `membersService.api.getMagicLink(email, 'signin')`
  -> 返回 magic link
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/members/64f0123456789abcdef0123/signin_urls HTTP/1.1
Host: target
Authorization: Ghost INTEGRATION_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/members/64f0123456789abcdef0123/signin_urls' \
  -H 'Authorization: Ghost REDACTED'
```
返回值中的 `url` 若可用，则可直接访问：
```bash
open 'https://target/members/?token=...&action=signin'
```
- 影响：
  若验证成立，拥有 integration token 的攻击者或被攻陷的第三方集成可以直接接管任意 member。
- 利用前提：
  需要一个有效 integration token，且 endpoint 级权限未额外拒绝。
- 现有防护：
  `mw.authAdminApi` 与 endpoint `permissions: true`。
- 绕过/失败原因分析：
  当前最大不确定点在于 Ghost 权限系统是否会在 endpoint 层再拒绝 integration token；但从路由 allowlist 设计看，风险值得优先验证。

## 5. 待验证点
- integration token 实际调用该接口的结果。
- staff token、session admin、owner 对该接口的授权边界是否符合预期。
- magic link 的有效期、使用次数和是否含 OTC 约束。

## 6. 结论
该接口功能非常敏感，因为它直接返回 member 登录链接。当前最重要的风险不是输入污染，而是授权边界是否足够严格，尤其是 integration token 是否被误放行。
