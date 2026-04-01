# 接口审计报告

## 1. 审计入口
- 审计函数：`api.members.logout`
- 路由/URL：`DELETE /ghost/api/admin/members/:id/sessions`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js:149`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | URL Path | Member ID | 是 | 目标 member 主键 |
| 认证头 | `Authorization` | Header | `Ghost <jwt>` | 是 | 可使用 Admin API token |
| Cookie | `ghost-admin-api-session` | Header | Session Cookie | 是 | 后台 session |
| 查询参数 | 无业务参数 | Query | 无 | 否 | 主要风险在授权 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):149 注册为 `DELETE /ghost/api/admin/members/:id/sessions`，中间件为 `mw.authAdminApi`，处理器为 `http(api.members.logout)`。
2. `mw.authAdminApi` 定义于 [ghost/core/core/server/web/api/endpoints/admin/middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js):98，允许：
   - Admin session
   - Staff/Admin API token
   - integration token 进入 `authorizeAdminApi` 分支
3. 尤其需要注意 `tokenPermissionCheck`：
   - 对 integration token，仅按 URL 第一段资源名做 allowlist 匹配。
   - `members` 资源在 allowlist 中允许 `DELETE`。
   - 因此从路由层看，integration token 可能被允许访问所有 `DELETE /members/...` 子路径，而不只限于 `DELETE /members/:id`。
4. endpoint 位于 [ghost/core/core/server/api/endpoints/members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/members.js):153 的 `logout`：
   - 校验 `options.id` 必填
   - `permissions: { method: 'edit' }`
   - 调用 `membersService.api.memberBREADService.logout(frame.options)`
5. `memberBREADService.logout()` 在 [ghost/core/core/server/services/members/members-api/services/member-bread-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/members-api/services/member-bread-service.js):457：
   - 调用 `this.memberRepository.cycleTransientId(options)`
6. `cycleTransientId` 的业务效果是轮换 member 的 `transient_id`，从而使该 member 的所有基于 transient_id 的 member session 失效。
7. 敏感操作点：
   - 对指定 member 执行全量会话失效
   - 目标由路径参数 `:id` 决定

## 4. 漏洞列表

### 漏洞 1: integration token 路由级授权可能过宽，疑似可触发成员会话失效
- 结论：待验证
- 漏洞等级：中
- 漏洞原理：
  `tokenPermissionCheck` 仅看第一段资源名。对于 `DELETE /ghost/api/admin/members/:id/sessions`，第一段资源名仍然是 `members`，而 allowlist 为 integration token 放行了 `members: ['GET', 'PUT', 'DELETE', 'POST']`。这意味着路由级控制可能会把“删除 member 本体”与“删除 member sessions”视为同一类能力，导致 integration token 拥有不必要的 session 失效权限。
- 漏洞触发数据流：
  `DELETE /ghost/api/admin/members/:id/sessions`
  -> `mw.authAdminApi`
  -> `tokenPermissionCheck`
  -> 资源名匹配 `members`
  -> `DELETE` 被 allowlist 允许
  -> `api.members.logout`
  -> `memberBREADService.logout`
  -> `memberRepository.cycleTransientId`
- 漏洞触发 URL 参数构造：
```http
DELETE /ghost/api/admin/members/64f.../sessions HTTP/1.1
Host: target
Authorization: Ghost INTEGRATION_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/members/64f0123456789abcdef0123/sessions' \
  -X DELETE \
  -H 'Authorization: Ghost REDACTED'
```
- 影响：
  若验证成立，拥有 integration token 的调用方可让任意 member 强制退出所有会话，形成拒绝服务或权限边界扩大。
- 利用前提：
  需要一个有效 integration token。
- 现有防护：
  `permissions: {method:'edit'}` 仍可能在后续权限系统中进一步限制。
- 绕过/失败原因分析：
  该问题是否真正成立，取决于 Ghost 权限系统对 integration token 调用 `members.logout` 的最终判定。当前代码已经显示路由级边界偏宽，但还需运行态确认 endpoint 级权限是否补上限制。

## 5. 待验证点
- integration token 实际调用该接口时的返回结果。
- `permissions: {method:'edit'}` 对 integration token 的最终授权逻辑。
- 是否存在专门的 action-level permission，将 `logout sessions` 视为高于普通 member delete/edit 的能力。

## 6. 结论
该接口本身没有输入注入问题，但存在明显的授权边界可疑点：integration token 的路由级 allowlist 很可能过宽。建议优先做实测确认。
