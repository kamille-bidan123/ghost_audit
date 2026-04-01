# 接口审计报告

## 1. 审计入口
- 审计函数：`api.automatedEmails.destroy`
- 路由/URL：`DELETE /ghost/api/admin/automated_emails/:id`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L192)
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | `req.params.id` | string | 是 | 自动邮件主键 |
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | integration token 会被拒绝 |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |
| 请求头 | `Origin` / `Host` | CORS / redirect | string | 是 | 参与后台来源与域名约束 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L192) 注册为 `DELETE /ghost/api/admin/automated_emails/:id`。
2. 认证链是 `mw.authAdminApi`；integration token 不在 allowlist 之内，因此不能调用此接口，见 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js#L45)。
3. 控制器 [automated-emails.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/automated-emails.js#L95)：
   - 要求 `frame.options.id`
   - 调用 `models.AutomatedEmail.destroy({...frame.options, require: true})`
4. 模型基类 `destroy()` 位于 [crud.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/base/plugins/crud.js#L276)：
   - 先按 `id` `fetch`
   - 再对取回对象调用 `obj.destroy(options)`
5. 该数据流没有把 `id` 拼接进原始 SQL，也没有可见的额外外部请求、副作用 webhook 或文件系统写入。

## 4. 漏洞列表

### 漏洞 1: 未发现可确认的高可信可利用漏洞
- 结论：未发现
- 漏洞等级：无
- 漏洞原理：
  这是一个受后台鉴权保护的主键删除接口。路径参数 `id` 仅进入 Bookshelf/Knex 的对象查询和删除流程，当前静态代码中没有看到 SQL 注入、任意对象越权删除或外联副作用。
- 漏洞触发数据流：
  不适用。
- 漏洞触发 URL 参数构造：
  不适用。
- 漏洞利用脚本或命令行：
  不适用。
- 影响：
  当前静态审计下未发现可直接利用的安全缺陷。
- 现有防护：
  `mw.authAdminApi`、对象级权限检查、`require: true` 强制目标存在。

## 5. 待验证点
- 需要运行态确认删除后 welcome email 缓存是否会被及时刷新，避免出现“界面已删除但服务仍继续使用旧模板”的一致性问题。
- 需要确认不存在对 `automated_email_recipients` 的外键级联副作用异常；这更偏数据完整性，不是直接安全问题。

## 6. 结论
这个删除接口在当前静态审计中没有暴露出明确的安全漏洞。若后续继续深挖，重点应放在删除后状态同步与缓存一致性，而不是注入或权限绕过。
