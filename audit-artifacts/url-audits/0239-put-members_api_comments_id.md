# 接口审计报告

## 1. 审计入口
- 审计函数：`api.commentsMembers.edit`
- 路由/URL：`PUT /members/api/comments/:id`
- 文件位置：`ghost/core/core/server/web/comments/routes.js`
- 认证要求：需要 member session，且 `checkMemberCommenting` 允许评论能力

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Path | `id` | `frame.options.id` | comment id | 是 | 目标评论 ID |
| JSON Body | `comments[0].html` / `comments[0].status` | `frame.data.comments[0]` | string | 是 | 编辑内容或逻辑删除 |
| Cookie | 成员 session | `loadMemberSession` | Session Cookie | 是 | 决定 comment owner |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/comments/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/comments/routes.js):48 注册为 `PUT /members/api/comments/:id`。
2. endpoint 位于 [ghost/core/core/server/api/endpoints/comments-members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/comments-members.js):70：
   - `permissions: false`
   - 调用 `commentsService.controller.edit(frame)`
3. `controller.edit()` 位于 [ghost/core/core/server/services/comments/comments-controller.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-controller.js):196：
   - `#checkMember(frame)` 要求登录 member
   - 若 `status === 'deleted'`，调用 `service.deleteComment(id, memberId, options)`
   - 否则调用 `service.editCommentContent(id, memberId, html, options)`
4. `deleteComment()` / `editCommentContent()` 位于 [ghost/core/core/server/services/comments/comments-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-service.js):446 与 469：
   - 先读取现有 comment
   - 比较 `existingComment.member_id === member`
   - 不匹配则 `NoPermissionError`
   - 删除实际上是把 `status` 置为 `deleted`

## 4. 漏洞列表

### 漏洞 1: 成员评论删除被编码为 PUT `status=deleted`，容易被忽视为“普通编辑”路径
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  与 REST 直觉不同，成员删除评论不走 DELETE，而是走 PUT 并把 `status` 改为 `deleted`。这会让客户端、审计规则和安全策略更容易漏掉真正的删除能力，尤其在只审 DELETE 的情况下。
- 漏洞触发数据流：
  `PUT /members/api/comments/:id`
  -> `commentsService.controller.edit`
  -> `if status==='deleted'`
  -> `service.deleteComment(...)`
  -> `models.Comment.edit({status:'deleted'})`
- 漏洞触发 URL 参数构造：
```http
PUT /members/api/comments/COMMENT_ID HTTP/1.1
Host: target
Cookie: MEMBERS_SESSION=...
Content-Type: application/json

{
  "comments": [
    {
      "status": "deleted"
    }
  ]
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/members/api/comments/COMMENT_ID' \
  -X PUT \
  -H 'Cookie: MEMBERS_SESSION=REDACTED' \
  -H 'Content-Type: application/json' \
  --data '{"comments":[{"status":"deleted"}]}'
```
- 影响：
  主要是接口语义与审计理解偏差，不是直接越权。
- 利用前提：
  需为该评论作者本人。
- 现有防护：
  `existingComment.member_id` 必须等于当前 member。

## 5. 待验证点
- 删除后的评论是否仍保留部分可见元数据或可通过 read 接口枚举。
- 编辑 `html` 的净化边界。
- `checkMemberCommenting` 是否会导致被禁言成员无法删除自己的历史评论，形成产品逻辑问题。

## 6. 结论
该接口是真正的成员评论修改与删除入口。权限校验主要依赖评论作者一致性，当前未见明显越权，但删除语义隐藏在 PUT 中需要特别注意。
