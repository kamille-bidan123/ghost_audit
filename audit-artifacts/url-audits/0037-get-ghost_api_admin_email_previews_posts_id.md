# 接口审计报告

## 1. 审计入口
- 审计函数：`api.email_previews.read`
- 路由/URL：`GET /ghost/api/admin/email_previews/posts/:id`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js:351`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Path | `id` | `frame.options.id` | post id | 是 | 目标文章 ID |
| Query | `fields` | `frame.options.fields` | `html/plaintext/subject` | 是 | 预览返回字段 |
| Query | `memberSegment` | `frame.options.memberSegment` | string | 是 | 模拟发送分组 |
| Query | `newsletter` | `frame.options.newsletter` | slug | 是 | 指定 newsletter |
| Header | `Authorization` / Cookie | Header | token/session | 是 | 后台认证 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):351 注册为 `GET /ghost/api/admin/email_previews/posts/:id`。
2. endpoint 位于 [ghost/core/core/server/api/endpoints/email-previews.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/email-previews.js):6：
   - 接受 `fields/memberSegment/newsletter`
   - `permissions: true`
   - 调用 `emailService.controller.previewEmail(frame)`
3. controller 位于 [ghost/core/core/server/services/email-service/email-controller.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/email-service/email-controller.js):25：
   - 通过 `_getFrameData(frame)` 读取目标 post，查询条件带 `status: 'all'`
   - 若指定 newsletter slug，则查询 `Newsletter.findOne({slug}, {require: true})`
   - 否则使用文章关联 newsletter 或默认 newsletter
4. `previewEmail()` 位于 [ghost/core/core/server/services/email-service/email-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/email-service/email-service.js):297：
   - `getExampleMember(null, segment)` 生成示例 member
   - `#emailRenderer.getSubject(post)`
   - `#emailRenderer.renderBody(post, newsletter, segment, {clickTrackingEnabled:false})`
   - 对 html/plaintext 做 token replacement
5. 关键边界：
   - 该接口允许预览 `status: all` 的文章，包含 draft/scheduled 内容
   - 渲染结果是完整邮件 HTML/纯文本，不带点击追踪

## 4. 漏洞列表

### 漏洞 1: 邮件预览接口可读取未发布文章的完整邮件内容，是高价值内容泄露面
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  `_getFrameData()` 读取文章时显式使用 `status: 'all'`，意味着只要具备后台鉴权，就能预览任何未发布、定时发送或内部草稿文章的邮件渲染内容。对邮件运营场景，这些内容通常比普通文章正文更敏感，因为包含尚未公开的营销活动、定价或链接。
- 漏洞触发数据流：
  `GET /ghost/api/admin/email_previews/posts/:id`
  -> `api.email_previews.read`
  -> `emailController._getFrameData(status:'all')`
  -> `emailService.previewEmail`
  -> 返回完整邮件 `subject/html/plaintext`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/email_previews/posts/POST_ID?fields=html,plaintext,subject HTTP/1.1
Host: target
Authorization: Ghost ADMIN_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/admin/email_previews/posts/POST_ID?fields=html,plaintext,subject' \
  -H 'Authorization: Ghost REDACTED'
```
- 影响：
  在后台凭证泄露场景中，可直接窃取尚未发布的邮件内容与主题。
- 利用前提：
  需要后台权限。
- 现有防护：
  `mw.authAdminApi`。

### 漏洞 2: `newsletter` 与 `memberSegment` 可由调用方切换，存在内容探测面
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  预览逻辑允许切换 newsletter slug 和 member segment。若后台角色或 integration token 权限过宽，调用方可将其作为内容探针，预演不同 newsletter/segment 下的邮件变体和个性化占位替换结果。
- 漏洞触发数据流：
  `newsletter/memberSegment`
  -> `_getFrameData()`
  -> `emailService.previewEmail(post, newsletter, segment)`
  -> 返回对应变体
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/email_previews/posts/POST_ID?newsletter=weekly&memberSegment=status:free HTTP/1.1
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/admin/email_previews/posts/POST_ID?newsletter=weekly&memberSegment=status:free' \
  -H 'Authorization: Ghost REDACTED'
```
- 影响：
  更偏后台信息探测和运营数据泄露，而非直接执行型漏洞。
- 利用前提：
  需要后台权限。
- 现有防护：
  newsletter slug 必须存在。

## 5. 待验证点
- 哪些后台角色能访问 `email_previews.read`。
- `memberSegment` 是否存在昂贵查询或可引发异常渲染的输入边界。
- 渲染 HTML 中是否会包含外部资源 URL、个性化链接或其他敏感 token。

## 6. 结论
该接口本身是合法运营能力，但它暴露的是未发布邮件内容与运营变体，因此应视为高敏感读取面。核心风险来自后台凭证泄露后的内容外流。
