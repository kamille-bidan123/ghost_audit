# 接口审计报告

## 1. 审计入口
- 审计函数：`api.automatedEmails.read`
- 路由/URL：`GET /ghost/api/admin/automated_emails/:id`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L189)
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | `req.params.id` | string | 是 | 自动邮件主键 |
| 查询参数 | `filter` | `req.query.filter` | string | 是 | 允许附加过滤条件 |
| 查询参数 | `fields` | `req.query.fields` | CSV/string | 是 | 控制返回列 |
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | integration token 会被拒绝 |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L189) 注册为 `GET /ghost/api/admin/automated_emails/:id`。
2. `mw.authAdminApi` 先做 `authenticateAdminApi` / `authorizeAdminApi`，再通过 `tokenPermissionCheck` 拦截 integration token，见 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js#L98)。
3. 控制器 [automated-emails.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/automated-emails.js#L31) 允许 `filter` 和 `fields`，并把路径参数 `id` 放入 `frame.data`。
4. `read.query(frame)` 调用 `models.AutomatedEmail.findOne(frame.data, frame.options)`；找不到时抛出 `NotFoundError`。
5. `findOne()` 位于 [crud.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/base/plugins/crud.js#L168)：
   - `frame.data` 先经 `filterData()`，仅保留 schema 中存在的字段
   - `fields` 会与 permitted attributes 求交集
   - `filter` 若存在则交给模型层的过滤机制
6. `AutomatedEmail.parse()` 会把 `lexical` 中的 transform-ready URL 转回绝对地址，见 [automated-email.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/automated-email.js#L18)。

## 4. 漏洞列表

### 漏洞 1: 未发现可确认的高可信可利用漏洞
- 结论：未发现
- 漏洞等级：无
- 漏洞原理：
  该接口是单对象读取面。`id`、`fields`、`filter` 最终都进入已有白名单和模型过滤机制，integration token 也被明确拦截，当前静态代码中未见注入、越权读取或敏感信息意外外泄到低权限令牌的路径。
- 漏洞触发数据流：
  不适用。
- 漏洞触发 URL 参数构造：
  不适用。
- 漏洞利用脚本或命令行：
  不适用。
- 影响：
  当前静态审计下未发现可直接利用的安全缺陷。
- 现有防护：
  `mw.authAdminApi`、integration token 拦截、字段白名单过滤。

## 5. 待验证点
- 需要确认 `filter` 在单对象读取场景下是否可能被前端误用为额外的授权绕过条件；当前从静态代码看未见明显问题。
- 需要确认返回的 `lexical` 内容在管理端预览组件里是否做了安全渲染；接口本身只是读取数据。

## 6. 结论
这个单对象读取接口当前未表现出明确的安全问题。真正值得继续审的是模板内容的消费端渲染链，而不是这个读取入口本身。
