# 接口审计报告

## 1. 审计入口
- 审计函数：`api.commentsMembers.report`
- 路由/URL：`POST /members/api/comments/:id/report`
- 文件位置：`ghost/core/core/server/web/comments/routes.js`
- 认证要求：需要 member session；即使 commenting 被禁用也允许举报

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Path | `id` | `frame.options.id` | comment id | 是 | 被举报评论 ID |
| Cookie | 成员 session | `loadMemberSession` | Session Cookie | 是 | 举报者 member.id |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/comments/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/comments/routes.js):53 注册为 `POST /members/api/comments/:id/report`。
2. 该路由不会经过 `checkMemberCommenting`，因为被禁言成员仍允许举报。
3. endpoint 位于 [ghost/core/core/server/api/endpoints/comments-members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/comments-members.js):168 的 `report`。
4. `controller.report()` 位于 [ghost/core/core/server/services/comments/comments-controller.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-controller.js):334：
   - `#checkMember(frame)`
   - 调用 `service.reportComment(id, member)`
5. `reportComment()` 位于 [ghost/core/core/server/services/comments/comments-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-service.js):130：
   - 读取 comment，必须存在
   - 检查同一 reporter 是否已举报过该 comment
   - 若已举报则静默返回
   - 否则创建 `CommentReport`
   - 发送 moderation 通知邮件 `emails.notifyReport(comment, reporter)`

## 4. 漏洞列表

### 漏洞 1: 举报接口可触发 moderation 通知邮件，成员会话被控后可用于后台骚扰
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  每次新的举报都会创建 `CommentReport` 并发送举报通知邮件。攻击者如果控制多个成员会话，或批量注册成员后发起举报，可对后台 moderation 邮箱形成持续噪音。
- 漏洞触发数据流：
  `POST /members/api/comments/:id/report`
  -> `commentsService.controller.report`
  -> `service.reportComment`
  -> `CommentReport.add`
  -> `emails.notifyReport(...)`
- 漏洞触发 URL 参数构造：
```http
POST /members/api/comments/COMMENT_ID/report HTTP/1.1
Host: target
Cookie: MEMBERS_SESSION=...
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/members/api/comments/COMMENT_ID/report' \
  -X POST \
  -H 'Cookie: MEMBERS_SESSION=REDACTED'
```
- 影响：
  可制造 moderation 通知噪音和工单疲劳。
- 利用前提：
  需要一个或多个 member session。
- 现有防护：
  同一成员对同一评论的重复举报会被静默忽略。

## 5. 待验证点
- 举报通知的速率限制与邮件目标范围。
- comment 不存在、已删除或已隐藏时的举报行为。
- 是否有反滥用逻辑限制同一成员短时间举报多个评论。

## 6. 结论
该接口最明显的风险是举报邮件副作用，而非越权本身。对于开放会员站点，这是现实的 moderation 滥用面。
