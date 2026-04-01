# 接口审计报告

## 1. 审计入口
- 审计函数：`api.users.destroy`
- 路由/URL：`DELETE /ghost/api/admin/users/:id`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L104)
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | `req.params.id` | string | 是 | 用户主键 |
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | integration token 会被拒绝 |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L104) 注册为 `DELETE /ghost/api/admin/users/:id`。
2. `tokenPermissionCheck` 不允许 integration token 对 `users` 发起 `DELETE`，因此只有后台用户会话或 staff token 可继续。
3. 控制器 [users.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/users.js#L164) 调用 `userService.destroyUser(frame.options)`。
4. `Users.destroyUser()` 位于 [services/users.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/users.js#L145)，会在事务里执行：
   - 备份数据库
   - 清理 post revisions 作者
   - 创建 `#author-slug` tag 并分配给其文章
   - 将文章重分配给 owner
   - 删除该用户 API key
   - 删除用户本身
5. `User.permissible(action='destroy')` 会拒绝删除 Owner，且 Editor 只能删除自己、Author 或 Contributor，见 [user.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/user.js#L823)。

## 4. 漏洞列表

### 漏洞 1: 未发现可确认的高可信可利用漏洞
- 结论：未发现
- 漏洞等级：无
- 漏洞原理：
  删除接口不对 integration token 开放，且模型层对 Owner 和低权限角色有额外限制。当前静态代码未见明显越权或注入路径。
- 漏洞触发数据流：
  不适用。
- 漏洞触发 URL 参数构造：
  不适用。
- 漏洞利用脚本或命令行：
  不适用。
- 影响：
  当前静态审计下未发现可直接利用的安全缺陷。
- 现有防护：
  integration token 拒绝、Owner 不可删、角色边界检查、事务化删除。

## 5. 待验证点
- 需要运行态确认 staff token 在 `destroy` 场景的实际角色覆盖范围。

## 6. 结论
这个接口更多是高影响运维面，但当前静态代码未显示出独立漏洞。
