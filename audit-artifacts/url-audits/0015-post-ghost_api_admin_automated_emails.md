# 接口审计报告

## 1. 审计入口
- 审计函数：`api.automatedEmails.add`
- 路由/URL：`POST /ghost/api/admin/automated_emails`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L190)
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | integration token 会被拒绝 |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |
| Body | `automated_emails[0].name` | JSON Body | string | 是 | 仅允许两个固定值 |
| Body | `automated_emails[0].slug` | JSON Body | string | 是 | 仅允许两个固定值 |
| Body | `automated_emails[0].status` | JSON Body | string | 是 | `active` / `inactive` |
| Body | `automated_emails[0].subject` | JSON Body | string | 是 | 写入数据库 |
| Body | `automated_emails[0].lexical` | JSON Body | string(JSON) | 是 | 邮件模板内容 |
| Body | `automated_emails[0].sender_name` | JSON Body | string | 是 | 可写入但当前发送链未直接使用 |
| Body | `automated_emails[0].sender_email` | JSON Body | string/email | 是 | schema 约束 email |
| Body | `automated_emails[0].sender_reply_to` | JSON Body | string/email | 是 | schema 约束 email |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L190) 注册为 `POST /ghost/api/admin/automated_emails`。
2. 管理 API 全局 body parser 位于 [app.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/app.js#L22)，JSON 请求体上限为 `50mb`。
3. 认证链仍为 `mw.authAdminApi`；integration token 因 URL 首段 `automated_emails` 不在 allowlist 中而被拒绝，见 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js#L45)。
4. 输入校验位于 [automated_emails.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/validators/input/automated_emails.js#L22)：
   - `name` 必须属于两个固定名称
   - `slug` 必须属于两个固定 slug
   - `status` 必须为 `active` 或 `inactive`
   - `lexical` 仅做 `JSON.parse()` 语法校验
5. 控制器 [automated-emails.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/automated-emails.js#L55) 直接取 `frame.data.automated_emails[0]` 并调用 `models.AutomatedEmail.add(data, frame.options)`。
6. 模型基类会先对 `data` 执行 `filterData()`，仅保留 schema 中声明的字段，见 [sanitize.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/base/plugins/sanitize.js#L55)。
7. `AutomatedEmail.formatOnWrite()` 位于 [automated-email.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/automated-email.js#L29)，会对 `lexical` 执行 `urlUtils.lexicalToTransformReady(...)` 做 URL 标准化后写入数据库。
8. 持久化目标表 `automated_emails.lexical` 在 schema 中是 long text，字段层最大值非常大，但真正入口受 `50mb` body parser 限制，见 [schema.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/data/schema/schema.js#L1139)。

## 4. 漏洞列表

### 漏洞 1: 大体积 `lexical` 请求体可导致后台资源消耗放大
- 结论：可能存在
- 漏洞等级：低
- 漏洞原理：
  该接口允许提交最大 `50mb` 的 JSON body，且对 `automated_emails[0].lexical` 会先做 `JSON.parse()`，后续在模型写入阶段还会执行 `lexicalToTransformReady()`。这意味着单次请求即可触发较重的 JSON 解析与内容遍历。虽然这是已认证后台接口，但在管理员会话、staff token 或内部自动化被滥用时，仍可能形成应用层 CPU/内存消耗面。
- 漏洞触发数据流：
  `POST /ghost/api/admin/automated_emails`
  -> `bodyParser.json({limit:'50mb'})`
  -> `validators/input/automated_emails.add`
  -> `JSON.parse(data.lexical)`
  -> `api.automatedEmails.add`
  -> `models.AutomatedEmail.add`
  -> `AutomatedEmail.formatOnWrite`
  -> `urlUtils.lexicalToTransformReady(...)`
  -> 数据库写入
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/automated_emails HTTP/1.1
Host: target
Content-Type: application/json
Cookie: ghost-admin-api-session=<valid-session>

{
  "automated_emails": [
    {
      "name": "Welcome Email (Free)",
      "slug": "member-welcome-email-free",
      "status": "inactive",
      "subject": "hello",
      "lexical": "{\"root\":{\"children\":[...超大 JSON 字符串...]}}"
    }
  ]
}
```
- 漏洞利用脚本或命令行：
```bash
python3 - <<'PY'
import json
payload = {
  "automated_emails": [{
    "name": "Welcome Email (Free)",
    "slug": "member-welcome-email-free",
    "status": "inactive",
    "subject": "hello",
    "lexical": json.dumps({"root": {"children": [{"type": "paragraph", "children": [{"type": "text", "text": "A" * 20_000_000, "version": 1}], "direction": None, "format": "", "indent": 0, "version": 1}], "direction": None, "format": "", "indent": 0, "type": "root", "version": 1}})
  }]
}
print(json.dumps(payload))
PY
```
- 影响：
  可放大应用层解析和写入开销，影响后台 API 可用性。
- 利用前提：
  需要有效后台会话或具备权限的 staff token。
- 现有防护：
  管理接口鉴权；全局 body 大小上限为 `50mb`；字段白名单过滤。
- 修复建议：
  为 `lexical` 单独设置更小的业务上限，并在写入前做结构层级、节点数量与文本长度约束。

## 5. 待验证点
- 需要运行态压测确认 `JSON.parse + lexicalToTransformReady` 对大模板的 CPU/内存曲线。
- 需要确认数据库唯一键冲突时的错误响应是否会暴露过多内部细节，但这更偏错误处理问题，不是主漏洞。

## 6. 结论
该接口主要风险不在经典注入，而在大对象写入导致的资源消耗。由于只有后台高权限身份才能调用，它更适合作为低优先级 DoS 硬化项，而不是当前批次里的首要高危入口。
