# 接口审计报告

## 1. 审计入口
- 审计函数：`api.comments.add`
- 路由/URL：`POST /ghost/api/admin/comments`
- 文件位置：
  - `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js`
  - `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/comments.js`
  - `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-service.js`
  - `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/comment.js`
- 认证要求：`mw.authAdminApi` + API 权限检查（`permissions: true`）

## 2. 外部输入列表
| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Body | `member_id` | `frame.data.comments[0].member_id` | 字符串 | 是 | 必填，评论归属成员 |
| Body | `html` | `frame.data.comments[0].html` | HTML 字符串 | 是 | 必填，评论内容 |
| Body | `post_id` | `frame.data.comments[0].post_id` | 字符串 | 是 | 顶级评论必填 |
| Body | `parent_id` | `frame.data.comments[0].parent_id` | 字符串 | 是 | 回复场景必填 |
| Body | `in_reply_to_id` | `frame.data.comments[0].in_reply_to_id` | 字符串 | 是 | 回复回复时可选 |
| Body | `created_at` | `frame.data.comments[0].created_at` | 日期字符串/Date | 是 | 可选，自定义时间戳 |
| Query/Body | `include` | `frame.options.withRelated` | 列表 | 是 | 白名单：`post/member/replies/...` |
| Header | `Authorization` / Cookie | `mw.authAdminApi` | 字符串 | 是 | 后台认证 |

## 3. 数据流分析
1. 路由位于 `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js`：`router.post('/comments', mw.authAdminApi, http(api.comments.add));`
2. 请求先经过 `mw.authAdminApi` 完成后台认证与授权；session 模式下包含来源绑定的 CSRF 样式校验。
3. endpoint `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/comments.js` 中，`add` 声明：
   - 允许 `include`
   - validation 要求 `member_id` 与 `html`
   - `include` 仅允许 `post`、`member`、`replies`、`replies.member`
4. `query(frame)` 先读取 `frame.data.comments[0]`，执行本地校验：
   - `validateCommentData(data)`：要求 `post_id` 或 `parent_id` 至少一个存在
   - `validateCreatedAt(data.created_at)`：仅接受字符串或 Date，且不能是未来时间
5. 然后它强制设置 `frame.options.context.internal = true`，注释写明“prevent notifications”。这意味着通过 admin API 注入的评论不会触发正常新评论通知邮件。
6. 根据是否存在 `parent_id`：
   - 顶级评论走 `commentsService.api.commentOnPost(post_id, member_id, html, frame.options, validatedCreatedAt)`
   - 回复走 `commentsService.api.replyToComment(parent_id, in_reply_to_id, member_id, html, frame.options, validatedCreatedAt)`
7. `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-service.js` 中：
   - 会先校验评论功能是否启用
   - 通过 `models.Member.findOne({id: member})` 获取成员并检查是否允许评论
   - 加载目标 Post 或父评论并进行访问控制校验
   - 组装 `commentData` 后调用 `models.Comment.add(commentData, options)`
8. `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/comment.js` 的 `onSaving()` 会对 `html` 执行 `sanitize-html`：
   - 允许标签：`p`、`br`、`a`、`blockquote`
   - 仅允许链接属性 `href,target,rel`
   - 对 `a` 强制加 `target=_blank` 和 `ugc noopener noreferrer nofollow`
   - 空评论会抛 `ValidationError`
9. 写入成功后，因为 `options.context.internal` 已被强制设置，`commentsService` 不会发送新评论通知邮件；随后再次 `findOne` 读取完整模型并返回。
10. 敏感操作点包括：以任意 `member_id` 代表成员发评论、写入数据库、对评论 HTML 做白名单清洗、阻断通知发送。

## 4. 漏洞列表

### 漏洞 1: 后台管理员可代表任意成员发评论
- 结论：存在
- 漏洞等级：低
- 漏洞原理：接口显式要求调用者提交 `member_id`，服务端按该 `member_id` 查找成员并代其发表评论。对管理员来说这大概率是设计能力，但从审计角度看，这是“代成员操作”接口，不应误认为普通 member 自助接口。
- 漏洞触发数据流：`body.member_id -> comments endpoint -> commentsService.commentOnPost/replyToComment -> models.Member.findOne({id: member_id}) -> models.Comment.add(...)`。
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/comments HTTP/1.1
Content-Type: application/json

{
  "comments": [{
    "post_id": "664f2f1234567890abcdef12",
    "member_id": "665a1b1234567890abcdef34",
    "html": "<p>admin-forged comment</p>"
  }]
}
```
- 漏洞利用脚本或命令行：
```bash
curl 'https://target/ghost/api/admin/comments' \
  -X POST \
  -H 'Content-Type: application/json' \
  -H 'Cookie: ghost-admin-api-session=REDACTED' \
  --data '{"comments":[{"post_id":"664f2f1234567890abcdef12","member_id":"665a1b1234567890abcdef34","html":"<p>admin-forged comment</p>"}]}'
```
- 影响：拥有后台权限的操作者可模拟任意成员发布评论。
- 利用前提：需要后台权限。
- 现有防护：仅后台管理员可调用；仍会校验目标成员与目标文章访问权限。
- 绕过/失败原因分析：不是未授权漏洞，而是高权限业务能力。

### 漏洞 2: 评论 HTML 注入导致 XSS 的担忧
- 结论：不存在
- 漏洞等级：低
- 漏洞原理：评论内容最终进入 HTML 输出链，但 `models.Comment.onSaving()` 会使用 `sanitize-html` 严格限制标签和属性。
- 漏洞触发数据流：`body.html -> commentsService -> models.Comment.add -> Comment.onSaving -> sanitize-html -> DB`。
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/comments HTTP/1.1
Content-Type: application/json

{
  "comments": [{
    "post_id": "664f2f1234567890abcdef12",
    "member_id": "665a1b1234567890abcdef34",
    "html": "<img src=x onerror=alert(1)><script>alert(1)</script><p>ok</p>"
  }]
}
```
- 漏洞利用脚本或命令行：
```bash
curl 'https://target/ghost/api/admin/comments' \
  -X POST \
  -H 'Content-Type: application/json' \
  -H 'Cookie: ghost-admin-api-session=REDACTED' \
  --data '{"comments":[{"post_id":"664f2f1234567890abcdef12","member_id":"665a1b1234567890abcdef34","html":"<img src=x onerror=alert(1)><script>alert(1)</script><p>ok</p>"}]}'
```
- 影响：当前代码显示危险标签和属性会被清洗，未见直接存储型 XSS 证据。
- 利用前提：需要清洗器被绕过。
- 现有防护：`sanitize-html` 白名单、空评论检测、链接属性约束。
- 绕过/失败原因分析：当前白名单非常收敛，直接脚本注入难以落地。

### 漏洞 3: 审计/通知绕过型业务特征
- 结论：可能存在
- 漏洞等级：低
- 漏洞原理：endpoint 主动设置 `frame.options.context.internal = true`，从而抑制评论通知。若组织把“通过后台代发评论”也视为应通知的用户操作，则该路径可形成通知绕过。
- 漏洞触发数据流：`comments endpoint -> frame.options.context.internal = true -> commentsService.commentOnPost/replyToComment -> if (!options.context.internal) sendNewCommentNotifications(model)`。
- 漏洞触发 URL 参数构造：与普通新增评论相同。
- 漏洞利用脚本或命令行：
```bash
curl 'https://target/ghost/api/admin/comments' \
  -X POST \
  -H 'Content-Type: application/json' \
  -H 'Cookie: ghost-admin-api-session=REDACTED' \
  --data '{"comments":[{"post_id":"664f2f1234567890abcdef12","member_id":"665a1b1234567890abcdef34","html":"<p>silent injected comment</p>"}]}'
```
- 影响：管理员代发评论时不触发正常通知流程。
- 利用前提：需要后台权限。
- 现有防护：代码中这是显式设计，不是绕过 bug。
- 绕过/失败原因分析：是否算漏洞取决于业务期望。

## 5. 待验证点
- 评论渲染到前端时是否还会经过二次清洗/编码。
- 后台权限模型是否允许某些较低权限角色调用该接口。

## 6. 结论
该接口本质是后台代成员创建评论的管理能力。当前实现对 HTML 做了较严格清洗，未见直接 XSS 或注入问题。主要风险是高权限业务能力本身，以及强制 `internal=true` 带来的通知绕过特征。
