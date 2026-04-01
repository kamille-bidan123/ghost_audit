# 接口审计报告

## 1. 审计入口
- 审计函数：`api.invites.browse`
- 路由/URL：`GET /ghost/api/admin/invites`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L325)
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | integration token 会被拒绝 |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |
| 查询参数 | `page` | `req.query.page` | number | 是 | 分页 |
| 查询参数 | `limit` | `req.query.limit` | number/string | 是 | 分页大小 |
| 查询参数 | `fields` | `req.query.fields` | CSV/string | 是 | 返回列筛选 |
| 查询参数 | `filter` | `req.query.filter` | string | 是 | 模型过滤 |
| 查询参数 | `order` | `req.query.order` | string | 是 | 排序 |
| 查询参数 | `debug` | `req.query.debug` | boolean | 是 | 调试输出 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L325) 注册为 `GET /ghost/api/admin/invites`。
2. `mw.authAdminApi` 会执行 `authenticateAdminApi`、`authorizeAdminApi`、`tokenPermissionCheck` 等鉴权链；`invites` 不在 integration token `GET` allowlist 中，因此 integration token 在 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js#L45) 之后会被拒绝。
3. 控制器 [invites.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/invites.js#L17) 允许 `include/page/limit/fields/filter/order/debug` 进入 `frame.options`。
4. `browse.query(frame)` 直接调用 `models.Invite.findPage(frame.options)`，见 [invites.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/invites.js#L36)。
5. `Invite.toJSON()` 会在返回前删除 `token` 字段，避免把邀请 token 暴露给前端，见 [invite.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/invite.js#L28)。
6. 因为列表返回的是邀请记录本身，所以响应中仍会包含被邀请邮箱、角色、状态、过期时间等后台敏感元数据。

## 4. 漏洞列表

### 漏洞 1: 未发现可确认的高可信可利用漏洞
- 结论：未发现
- 漏洞等级：无
- 漏洞原理：
  该接口是后台邀请列表读取面。integration token 被显式拦截，且 `Invite.toJSON()` 会删除最敏感的 `token` 字段。当前静态代码中没有看到 SQL 注入、token 直出或匿名可读路径。
- 漏洞触发数据流：
  不适用。
- 漏洞触发 URL 参数构造：
  不适用。
- 漏洞利用脚本或命令行：
  不适用。
- 影响：
  当前静态审计下未发现可直接利用的安全缺陷。
- 现有防护：
  `mw.authAdminApi`、integration token `GET` 拒绝、`Invite.toJSON()` 自动剔除 token。

## 5. 待验证点
- 需要运行态确认 staff token 是否也被允许读取全部邀请记录；这取决于 `authorizeAdminApi` 的权限装配。
- 需要确认 `fields` 请求是否可读取非预期列，但从 `toJSON()` 删除 token 的逻辑看，token 仍不应被返回。

## 6. 结论
这个接口的授权边界相对干净，核心敏感字段 token 也做了输出剔除。当前未见明确漏洞。
