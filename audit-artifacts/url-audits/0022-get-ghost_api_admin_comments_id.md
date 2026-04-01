# 接口审计报告

## 1. 审计入口
- 审计函数：`api.commentReplies.read`
- 路由/URL：`GET /ghost/api/admin/comments/:id`
- 文件位置：
  - `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js`
  - `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/comment-replies.js`
  - `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-controller.js`
- 认证要求：`mw.authAdminApi` + `permissions: true`

## 2. 外部输入列表
| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | `frame.data.id` / `frame.options.id` | 字符串 | 是 | 评论 ID |
| Query | `include` | `frame.options.withRelated` | 列表 | 是 | 白名单见 endpoint |
| Query | `impersonate_member_uuid` | `frame.options.impersonate_member_uuid` | UUID 字符串 | 是 | 用于计算 liked 等上下文 |
| Header | `Authorization` / Cookie | `mw.authAdminApi` | 字符串 | 是 | 后台认证 |

## 3. 数据流分析
1. 路由定义：`router.get('/comments/:id', mw.authAdminApi, http(api.commentReplies.read));`
2. `mw.authAdminApi` 完成后台认证与授权。
3. endpoint 位于 `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/comment-replies.js`：
   - `options: ['include', 'impersonate_member_uuid']`
   - `data: ['id', 'email']`
   - `validation.options.include = ALLOWED_INCLUDES`
4. `query(frame)` 里先设置 `frame.options.isAdmin = true`，再调用 `commentsService.controller.read(frame)`。
5. `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-controller.js` 中，`read(frame)` 先执行 `#setImpersonationContext(frame.options)`：
   - 如果请求提供 `impersonate_member_uuid`，则调用 `this.service.getMemberIdByUUID(uuid)` 查出成员 ID
   - 并写入 `options.context.member.id`
6. 之后 `read(frame)` 调用 `commentsService.getCommentByID(frame.data.id, frame.options)`。
7. `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-service.js` 中，`getCommentByID(id, options)` 调用 `models.Comment.findOne({id}, options)`。
8. `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/comment.js` 会根据 `defaultRelations()` 自动附加 member、reply 计数、likes、liked 等关系；若 `context.member.id` 存在，则 `countRelations().liked()` 会统计该成员是否点赞过该评论。
9. 最终默认输出序列化器返回评论对象及其允许关系。

## 4. 漏洞列表

### 漏洞 1: `impersonate_member_uuid` 带来的上下文模拟能力
- 结论：存在
- 漏洞等级：低
- 漏洞原理：管理员可通过 `impersonate_member_uuid` 指定任意成员上下文，从而让响应中的 `liked` 等与成员身份相关的派生字段按该成员视角计算。
- 漏洞触发数据流：`query.impersonate_member_uuid -> CommentsController.#setImpersonationContext -> service.getMemberIdByUUID -> options.context.member.id -> models.Comment.countRelations().liked()`。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/comments/664f2f1234567890abcdef12?impersonate_member_uuid=5b2f9a6d-1111-2222-3333-444444444444 HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl 'https://target/ghost/api/admin/comments/664f2f1234567890abcdef12?impersonate_member_uuid=5b2f9a6d-1111-2222-3333-444444444444' \
  -H 'Cookie: ghost-admin-api-session=REDACTED'
```
- 影响：管理员可模拟任意成员视角读取派生状态。
- 利用前提：需要后台权限。
- 现有防护：仅管理员接口可用；UUID 必须能解析为有效成员。
- 绕过/失败原因分析：这是显式设计能力，不是未授权越权。

### 漏洞 2: 关系展开过度暴露
- 结论：待验证
- 漏洞等级：中
- 漏洞原理：该 endpoint 对 `include` 提供白名单，但响应仍依赖默认 Comment 模型关系与默认输出序列化。如果某些关联模型的 `toJSON()` 暴露超出后台评论查看所需的字段，可能造成过度数据暴露。
- 漏洞触发数据流：`query.include -> withRelated -> models.Comment.findOne({id}, options) -> 关联模型 toJSON(frame.options)`。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/comments/664f2f1234567890abcdef12?include=member,post,parent,in_reply_to HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl 'https://target/ghost/api/admin/comments/664f2f1234567890abcdef12?include=member,post,parent,in_reply_to' \
  -H 'Cookie: ghost-admin-api-session=REDACTED'
```
- 影响：可能暴露 member/post/parent/in_reply_to 关联中的更多字段。
- 利用前提：需要后台权限，且相关模型序列化未做最小化。
- 现有防护：`include` 白名单。
- 绕过/失败原因分析：是否构成问题取决于关联模型的最终输出字段，当前未继续深挖所有关联模型序列化。

## 5. 待验证点
- `member` 关联在后台评论查看场景下返回了哪些字段。
- 低权限后台角色是否同样拥有该读取能力。

## 6. 结论
该接口的数据流较短，主要是后台读取单条评论并可选择成员视角计算派生状态。未发现直接注入类漏洞，风险主要在模拟上下文和关系输出边界。
