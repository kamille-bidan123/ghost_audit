# 接口审计报告

## 1. 审计入口
- 审计函数：`api.automatedEmails.browse`
- 路由/URL：`GET /ghost/api/admin/automated_emails`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L188)
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | 可为 staff token 或 admin token |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |
| 查询参数 | `filter` | `req.query.filter` | string | 是 | 传入模型层查询过滤 |
| 查询参数 | `fields` | `req.query.fields` | CSV/string | 是 | 控制返回列 |
| 查询参数 | `limit` | `req.query.limit` | number/string | 是 | 分页大小 |
| 查询参数 | `order` | `req.query.order` | string | 是 | 排序条件 |
| 查询参数 | `page` | `req.query.page` | number | 是 | 页码 |
| 请求头 | `Origin` / `Host` | CORS / redirect | string | 是 | 参与后台域名与来源约束 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L188) 注册为 `router.get('/automated_emails', mw.authAdminApi, http(api.automatedEmails.browse))`。
2. `mw.authAdminApi` 位于 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js#L98)，依次执行：
   - `authenticateAdminApi`
   - `authorizeAdminApi`
   - `updateUserLastSeen`
   - `cors`
   - `adminSSLAndHostRedirect`
   - `prettyUrls`
   - `tokenPermissionCheck`
3. `tokenPermissionCheck` 对 integration token 采用 URL 首段 allowlist；`automated_emails` 不在 allowlist 中，因此 integration token 会在 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js#L45) 之后被拒绝。
4. endpoint 控制器位于 [automated-emails.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/automated-emails.js#L14)，`browse.query(frame)` 直接调用 `models.AutomatedEmail.findPage(frame.options)`。
5. `frame.options` 仅允许 `filter / fields / limit / order / page` 五类查询参数进入模型层，见 [automated-emails.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/automated-emails.js#L18)。
6. 模型层 `findPage()` 位于 [crud.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/base/plugins/crud.js#L81)：
   - `fields` 会与模型 `permittedAttributes()` 求交集，避免直接任意列读取
   - `order` 通过集合层解析
   - 返回前再按请求字段裁剪 `model.attributes`
7. `AutomatedEmail.parse()` 位于 [automated-email.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/automated-email.js#L18)，会把持久化的 `__GHOST_URL__` 形式链接恢复为绝对地址，因此响应中的 `lexical` 会包含可直接使用的站点绝对 URL。

## 4. 漏洞列表

### 漏洞 1: 未发现可确认的高可信可利用漏洞
- 结论：未发现
- 漏洞等级：无
- 漏洞原理：
  该接口是一个受后台鉴权保护的列表读取接口。integration token 被 `tokenPermissionCheck` 明确阻断，模型层又对 `fields` 做了列白名单交集处理，目前没有看到直接的 SQL 注入、越权读取或 SSRF 数据流。
- 漏洞触发数据流：
  不适用。
- 漏洞触发 URL 参数构造：
  不适用。
- 漏洞利用脚本或命令行：
  不适用。
- 影响：
  当前静态审计下未见可直接利用的安全缺陷。
- 现有防护：
  `mw.authAdminApi`、integration token allowlist、模型字段白名单过滤。

## 5. 待验证点
- 需要运行态确认 `authorizeAdminApi` 是否只授予 Administrator 角色访问 `automated_email.browse` 权限。
- 需要确认响应中 `lexical` 是否会在前端管理界面被二次危险渲染；当前接口本身仅返回数据，风险主要取决于消费端。

## 6. 结论
该接口当前更像是一个权限边界清晰的后台配置读取面。静态代码中未发现高可信可利用漏洞，后续可把重点放在消费这些模板数据的前端渲染链，而不是这个列表接口本身。
