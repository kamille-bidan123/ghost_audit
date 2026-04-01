# 接口审计报告

## 1. 审计入口
- 审计函数：`api.commentsMembers.unlike`
- 路由/URL：`DELETE /members/api/comments/:id/like`
- 文件位置：`ghost/core/core/server/web/comments/routes.js`
- 认证要求：需要 member session，且 `checkMemberCommenting` 允许评论能力

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Path | `id` | `frame.options.id` | comment id | 是 | 被取消点赞的评论 |
| Cookie | 成员 session | `loadMemberSession` | Session Cookie | 是 | 决定 member.id |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/comments/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/comments/routes.js):50 注册为 `DELETE /members/api/comments/:id/like`。
2. endpoint 位于 [ghost/core/core/server/api/endpoints/comments-members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/comments-members.js):153 的 `unlike`：
   - `permissions: false`
   - 调用 `commentsService.controller.unlike(frame)`
3. `controller.unlike()` 位于 [ghost/core/core/server/services/comments/comments-controller.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-controller.js):310：
   - `#checkMember(frame)`
   - 调用 `service.unlikeComment(commentId, member, options)`
4. `unlikeComment()` 位于 [ghost/core/core/server/services/comments/comments-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-service.js):110：
   - `checkEnabled()`
   - `CommentLike.destroy({destroyBy:{member_id, comment_id}, require:true})`
   - 若无记录则返回 `NotFoundError('Unable to find like')`

## 4. 漏洞列表

### 漏洞 1: unlike 错误返回可区分“是否点过赞”，可被本人会话用于互动状态探测
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  当当前 member 未对该评论点过赞时，接口会返回 `NotFoundError('Unable to find like')`；若已点赞则返回 `204`。这使得接口成为一个精确的“我是否点赞过此评论”探针。对单个成员来说影响有限，但这是可区分状态的接口行为。
- 漏洞触发数据流：
  `DELETE /members/api/comments/:id/like`
  -> `service.unlikeComment`
  -> `CommentLike.destroy({member_id,comment_id,require:true})`
  -> 成功 `204` / 失败 `NotFoundError`
- 漏洞触发 URL 参数构造：
```http
DELETE /members/api/comments/COMMENT_ID/like HTTP/1.1
Host: target
Cookie: MEMBERS_SESSION=...
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/members/api/comments/COMMENT_ID/like' \
  -X DELETE \
  -H 'Cookie: MEMBERS_SESSION=REDACTED'
```
- 影响：
  主要是状态可区分性，不构成高危越权。
- 利用前提：
  需要 member session。
- 现有防护：
  destroyBy 绑定当前 member_id。

## 5. 待验证点
- unlike 已删除/隐藏评论时的行为。
- 被禁言成员是否应被禁止 like/unlike，当前逻辑会一并禁止。

## 6. 结论
该接口权限模型较清晰，主要问题是成功/失败语义可区分，形成轻微状态探测面。
