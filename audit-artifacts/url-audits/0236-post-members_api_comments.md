# 接口审计报告

## 1. 审计入口
- 审计函数：`api.commentsMembers.add`
- 路由/URL：`POST /members/api/comments`
- 文件位置：`ghost/core/core/server/web/comments/routes.js`
- 认证要求：需要 member session，且 `checkMemberCommenting` 允许评论能力

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| JSON Body | `comments[0].post_id` / `parent_id` / `in_reply_to_id` / `html` | `frame.data.comments[0]` | object/string | 是 | 新建评论或回复 |
| Query | `include` | `frame.options.include` | 关联列表 | 是 | 控制返回内容 |
| Cookie | 成员 session | `loadMemberSession` | Session Cookie | 是 | 确定 member.id |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/comments/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/comments/routes.js):47 注册为 `POST /members/api/comments`：
   - 先过 `loadMemberSession`
   - `checkMemberCommenting`
   - `http(api.commentsMembers.add)`
2. endpoint 位于 [ghost/core/core/server/api/endpoints/comments-members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/comments-members.js):90：
   - `permissions: false`
   - 要求 `post_id`
   - 调用 `commentsService.controller.add(frame)`
3. `controller.add()` 位于 [ghost/core/core/server/services/comments/comments-controller.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-controller.js):220：
   - `#checkMember(frame)` 要求 `context.member.id`
   - 顶层评论走 `service.commentOnPost`
   - 回复走 `service.replyToComment`
4. `commentOnPost()` / `replyToComment()` 位于 [ghost/core/core/server/services/comments/comments-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-service.js):300 与 360：
   - 读取 member 并 `checkCommentAccess()`
   - 读取目标 post 或 parent comment 并 `checkPostAccess()`
   - 保存 `Comment.add(...)`
   - 非 internal context 下会发送评论通知邮件
5. 回复逻辑还会校验：
   - 不能回复 reply
   - `in_reply_to_id` 只能指向同 parent 下的已发布评论

## 4. 漏洞列表

### 漏洞 1: 评论写入会触发通知邮件，凭证或会话被控后可被用于邮件骚扰
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  正常成员评论后，`commentOnPost()/replyToComment()` 会在非 internal 场景调用 `sendNewCommentNotifications()`，向作者或父评论作者发送通知邮件。若攻击者获取成员会话，便可借评论接口对目标作者/评论者反复触发通知，形成低成本邮件骚扰面。
- 漏洞触发数据流：
  `POST /members/api/comments`
  -> `checkMemberCommenting`
  -> `commentsService.controller.add`
  -> `commentOnPost()/replyToComment()`
  -> `sendNewCommentNotifications()`
  -> 评论通知邮件发送
- 漏洞触发 URL 参数构造：
```http
POST /members/api/comments HTTP/1.1
Host: target
Cookie: MEMBERS_SESSION=...
Content-Type: application/json

{
  "comments": [
    {
      "post_id": "POST_ID",
      "html": "<p>spam</p>"
    }
  ]
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/members/api/comments' \
  -X POST \
  -H 'Content-Type: application/json' \
  -H 'Cookie: MEMBERS_SESSION=REDACTED' \
  --data '{"comments":[{"post_id":"POST_ID","html":"<p>spam</p>"}]}'
```
- 影响：
  可产生评论垃圾与邮件通知骚扰。
- 利用前提：
  需要有效成员 session。
- 现有防护：
  评论功能开关、付费评论限制、post 访问控制、成员 commenting 能力开关。

## 5. 待验证点
- HTML 评论内容的净化边界。
- 是否存在评论写入频率限制或反垃圾机制。
- 成员评论禁用状态 `can_comment` 的来源与一致性。

## 6. 结论
该接口核心是成员会话下的评论写入与通知链路。未见明显越权，但通知邮件副作用使其在会话泄露场景中具备现实骚扰价值。
