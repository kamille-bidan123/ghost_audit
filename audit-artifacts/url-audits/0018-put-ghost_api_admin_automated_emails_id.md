# 接口审计报告

## 1. 审计入口
- 审计函数：`api.automatedEmails.edit`
- 路由/URL：`PUT /ghost/api/admin/automated_emails/:id`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L191)
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | `req.params.id` | string | 是 | 自动邮件主键 |
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | integration token 会被拒绝 |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |
| Body | `automated_emails[0].name` | JSON Body | string | 是 | 仅允许两个固定值 |
| Body | `automated_emails[0].slug` | JSON Body | string | 是 | 仅允许两个固定值 |
| Body | `automated_emails[0].status` | JSON Body | string | 是 | `active` / `inactive` |
| Body | `automated_emails[0].subject` | JSON Body | string | 是 | 写入数据库 |
| Body | `automated_emails[0].lexical` | JSON Body | string(JSON) | 是 | 邮件模板内容 |
| Body | `automated_emails[0].sender_name` | JSON Body | string | 是 | 可持久化字段 |
| Body | `automated_emails[0].sender_email` | JSON Body | string/email | 是 | schema email 校验 |
| Body | `automated_emails[0].sender_reply_to` | JSON Body | string/email | 是 | schema email 校验 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L191) 注册为 `PUT /ghost/api/admin/automated_emails/:id`。
2. 管理 API 请求体先经过 [app.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/app.js#L22) 的 `bodyParser.json({limit:'50mb'})`。
3. 鉴权中间件 `mw.authAdminApi` 会拒绝 integration token，因为 `automated_emails` 不在 allowlist 中，见 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js#L45)。
4. 输入校验位于 [validators/input/automated_emails.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/validators/input/automated_emails.js#L22)：
   - 强制 `name`、`slug`、`status` 落在固定集合
   - `lexical` 仅做 JSON 语法解析
5. 控制器 [automated-emails.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/automated-emails.js#L67) 从 `frame.data.automated_emails[0]` 取出可控对象，并调用 `models.AutomatedEmail.edit(data, frame.options)`。
6. 模型层 `edit()` 位于 [crud.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/base/plugins/crud.js#L197)：
   - 先按 `id` 拉取对象
   - `filterData()` 过滤为 schema 白名单字段
   - 调用 `object.save(data, options)` 更新
7. `AutomatedEmail.formatOnWrite()` 会对 `lexical` 做 URL 转换标准化，`onSaved()` 会在欢迎邮件启用/停用时写日志，见 [automated-email.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/automated-email.js#L29)。

## 4. 漏洞列表

### 漏洞 1: 大体积 `lexical` 更新可导致后台资源消耗放大
- 结论：可能存在
- 漏洞等级：低
- 漏洞原理：
  该接口与新增接口类似，对 `lexical` 仅做 JSON 语法校验，没有节点数、深度、文本长度等业务级限制。攻击者一旦获得管理员会话或具备权限的 staff token，就可以反复提交接近 `50mb` 上限的模板更新，请求在校验与 `formatOnWrite()` 阶段都会消耗明显 CPU/内存。
- 漏洞触发数据流：
  `PUT /ghost/api/admin/automated_emails/:id`
  -> `bodyParser.json({limit:'50mb'})`
  -> `validators/input/automated_emails.edit`
  -> `JSON.parse(data.lexical)`
  -> `api.automatedEmails.edit`
  -> `models.AutomatedEmail.edit`
  -> `AutomatedEmail.formatOnWrite`
  -> `urlUtils.lexicalToTransformReady(...)`
  -> `object.save(...)`
- 漏洞触发 URL 参数构造：
```http
PUT /ghost/api/admin/automated_emails/6645f31c9c8d3a0012345678 HTTP/1.1
Host: target
Content-Type: application/json
Cookie: ghost-admin-api-session=<valid-session>

{
  "automated_emails": [
    {
      "name": "Welcome Email (Paid)",
      "slug": "member-welcome-email-paid",
      "status": "active",
      "subject": "welcome",
      "lexical": "{\"root\":{\"children\":[...超大 JSON 字符串...]}}"
    }
  ]
}
```
- 漏洞利用脚本或命令行：
```bash
curl 'https://target/ghost/api/admin/automated_emails/6645f31c9c8d3a0012345678' \
  -X PUT \
  -H 'Content-Type: application/json' \
  -H 'Cookie: ghost-admin-api-session=<valid-session>' \
  --data-binary @large-automated-email.json
```
- 影响：
  可能拖慢后台 API 工作进程，形成低门槛的已认证 DoS 面。
- 利用前提：
  需要有效后台会话或具备权限的 staff token。
- 现有防护：
  后台鉴权；JSON body 上限 `50mb`；字段白名单；固定枚举值校验。
- 修复建议：
  对 `lexical` 设置更小业务阈值，并在服务端增加节点数量、最大深度和纯文本总长度限制。

## 5. 待验证点
- 需要确认前端编辑器自身是否已有更小的客户端限制；若有，服务端仍应保持独立限制。
- 需要在运行态确认高频切换 `status` 时日志写入和缓存更新是否会产生额外可用性影响。

## 6. 结论
这个更新接口没有表现出直接的注入或越权缺陷，但存在一个明确的已认证资源消耗面。相比高危漏洞，它更偏后台可用性硬化问题，优先级可放在认证与外联类问题之后。
