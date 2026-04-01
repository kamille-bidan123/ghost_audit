# 接口审计报告

## 1. 审计入口
- 审计函数：`api.invites.destroy`
- 路由/URL：`DELETE /ghost/api/admin/invites/:id`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L328)
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | `req.params.id` | string | 是 | invite 主键 |
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | integration token 会被拒绝 |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L328) 注册为 `DELETE /ghost/api/admin/invites/:id`。
2. `tokenPermissionCheck` 不允许 integration token 对 `invites` 发起 `DELETE`，因此只有后台用户会话或 staff token 可继续进入权限系统。
3. 控制器 [invites.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/invites.js#L70) 要求 `options.id`，随后调用 `models.Invite.destroy({...frame.options, require: true})`。
4. `Invite.permissible()` 对非 `add` 操作统一要求 `hasUserPermission && hasApiKeyPermission`，见 [invite.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/invite.js#L57)，因此删除权限仍受后台角色边界约束。

## 4. 漏洞列表

### 漏洞 1: 未发现可确认的高可信可利用漏洞
- 结论：未发现
- 漏洞等级：无
- 漏洞原理：
  删除接口本身只有主键输入，integration token 也无法调用。当前静态代码未见越权删除或注入路径。
- 漏洞触发数据流：
  不适用。
- 漏洞触发 URL 参数构造：
  不适用。
- 漏洞利用脚本或命令行：
  不适用。
- 影响：
  当前静态审计下未发现可直接利用的安全缺陷。
- 现有防护：
  `mw.authAdminApi`、integration token `DELETE` 拒绝、模型权限判断。

## 5. 待验证点
- 需要运行态确认 staff token 是否可以删除非自己创建的 invite；这取决于权限模型的装配结果。

## 6. 结论
这个接口的授权边界比创建接口更收敛，当前没有发现明确的安全漏洞。
