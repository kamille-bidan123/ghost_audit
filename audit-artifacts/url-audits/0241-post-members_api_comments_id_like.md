# 接口审计报告

## 1. 审计入口
- 审计函数：`api.commentsMembers.like`
- 路由/URL：`POST /members/api/comments/:id/like`
- 文件位置：`ghost/core/core/server/web/comments/routes.js`
- 认证要求：需要 member session，且 `checkMemberCommenting` 允许评论能力

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Path | `id` | `frame.options.id` | comment id | 是 | 被点赞的评论 ID |
| Cookie | 成员 session | `loadMemberSession` | Session Cookie | 是 | 确定 member.id |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/comments/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/comments/routes.js):49 注册为 `POST /members/api/comments/:id/like`。
2. endpoint 位于 [ghost/core/core/server/api/endpoints/comments-members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/comments-members.js):138 的 `like`。
3. `controller.like()` 位于 [ghost/core/core/server/services/comments/comments-controller.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-controller.js):284：
   - `#checkMember(frame)`
   - 调用 `service.likeComment(id, member, options)`
4. `likeComment()` 位于 [ghost/core/core/server/services/comments/comments-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-service.js):84：
   - `Member.findOne({id: member.id}, {withRelated:['products']})`
   - `checkCommentAccess(memberModel)`
   - 查重 `CommentLike.findOne({member_id, comment_id})`
   - 已存在则抛 `BadRequestError('This comment was liked already')`
   - 否则 `CommentLike.add({member_id, comment_id})`

## 4. 漏洞列表

### 漏洞 1: like 接口通过错误消息暴露当前成员与评论的互动状态
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  若成员已经点过赞，接口会返回 `BadRequestError('This comment was liked already')`；否则返回 `204`。和 unlike 类似，这提供了一个可区分的互动状态探针。
- 漏洞触发数据流：
  `POST /members/api/comments/:id/like`
  -> `service.likeComment`
  -> `CommentLike.findOne({member_id,comment_id})`
  -> 已存在报错 / 不存在则新增
- 漏洞触发 URL 参数构造：
```http
POST /members/api/comments/COMMENT_ID/like HTTP/1.1
Host: target
Cookie: MEMBERS_SESSION=...
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/members/api/comments/COMMENT_ID/like' \
  -X POST \
  -H 'Cookie: MEMBERS_SESSION=REDACTED'
```
- 影响：
  主要是当前成员互动状态的可区分性。
- 利用前提：
  需要 member session。
- 现有防护：
  去重检查、member 绑定。

## 5. 待验证点
- 是否允许对已删除/隐藏评论点赞。
- 评论关闭或付费评论模式切换时，旧 session 的 like 行为边界。

## 6. 结论
该接口未见越权问题，主要是重复点赞时的错误回显可区分互动状态。
