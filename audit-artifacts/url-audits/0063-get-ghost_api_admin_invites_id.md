# 接口审计报告

## 1. 审计入口
- 审计函数：`api.invites.read`
- 路由/URL：`GET /ghost/api/admin/invites/:id`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L326)
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | `req.params.id` | string | 是 | invite 主键 |
| 查询参数 | `email` | `req.query.email` / frame.data | string/email | 是 | 控制器允许按 email 查 |
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | integration token 会被拒绝 |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L326) 注册为 `GET /ghost/api/admin/invites/:id`。
2. 控制器 [invites.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/invites.js#L41) 允许 `data: ['id', 'email']`，随后调用 `models.Invite.findOne(frame.data, frame.options)`。
3. 因为 `Invite.toJSON()` 会删除 `token` 字段，单对象读取返回时也不会带出 invitation token，见 [invite.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/invite.js#L28)。
4. `tokenPermissionCheck` 不允许 integration token 对 `invites` 发起 `GET`，因此读取范围不向第三方 integration 暴露。

## 4. 漏洞列表

### 漏洞 1: 未发现可确认的高可信可利用漏洞
- 结论：未发现
- 漏洞等级：无
- 漏洞原理：
  该接口的主要敏感数据是 invitation token，但模型输出时会删掉 token，integration token 也不能读取。当前静态代码中未见高可信可利用点。
- 漏洞触发数据流：
  不适用。
- 漏洞触发 URL 参数构造：
  不适用。
- 漏洞利用脚本或命令行：
  不适用。
- 影响：
  当前静态审计下未发现可直接利用的安全缺陷。
- 现有防护：
  `mw.authAdminApi`、integration token `GET` 拒绝、`Invite.toJSON()` 删除 token。

## 5. 待验证点
- 需要确认 `email` 查询条件是否真的会被 REST 层从 query string 映射到 `frame.data`，如果会，可能让后台用户按邮箱直接检索 invite；但这仍属于后台预期功能，不构成独立漏洞。

## 6. 结论
这个读取接口没有暴露出明显的授权或敏感字段泄露问题。
