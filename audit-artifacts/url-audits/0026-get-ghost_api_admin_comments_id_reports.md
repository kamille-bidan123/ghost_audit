# 接口审计报告

## 1. 审计入口
- 审计函数：`api.commentReports.browse`
- 路由/URL：`GET /ghost/api/admin/comments/:id/reports`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js:49`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Path | `id` | `frame.options.id` | comment id | 是 | 目标评论 ID |
| Query | `page` / `limit` | `frame.options` | number | 是 | 分页控制 |
| Header | `Authorization` / Cookie | Header | token/session | 是 | 后台认证 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):49 注册为 `GET /ghost/api/admin/comments/:id/reports`。
2. endpoint 位于 [ghost/core/core/server/api/endpoints/comment-reports.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/comment-reports.js):6：
   - `permissions: {docName: 'comments'}`
   - 调用 `commentsService.controller.getCommentReporters(frame)`
3. controller 位于 [ghost/core/core/server/services/comments/comments-controller.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-controller.js):262：
   - 传入 `commentId/page/limit`
4. service 位于 [ghost/core/core/server/services/comments/comments-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-service.js):240：
   - 先 `models.Comment.findOne({id: commentId})` 确认评论存在
   - 再 `models.CommentReport.findPage({filter: "comment_id:'...'", withRelated:['member'], order:'created_at desc', page, limit})`
5. 返回数据包含举报记录以及举报者 `member` 关联对象。

## 4. 漏洞列表

### 漏洞 1: 举报者列表可能暴露举报成员身份，存在 moderation 隐私扩散面
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  该接口为管理员 moderation 场景返回举报者列表，并联带 `member` 对象。若后台角色范围较宽、或 integration token 也能访问该接口，则“谁举报了谁”会成为可查询数据，带来社区治理场景下的身份暴露与寒蝉效应风险。
- 漏洞触发数据流：
  `GET /ghost/api/admin/comments/:id/reports`
  -> `api.commentReports.browse`
  -> `commentsService.controller.getCommentReporters`
  -> `models.CommentReport.findPage(... withRelated:['member'])`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/comments/COMMENT_ID/reports?page=1&limit=50 HTTP/1.1
Host: target
Authorization: Ghost ADMIN_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/comments/COMMENT_ID/reports?page=1&limit=50' \
  -H 'Authorization: Ghost REDACTED'
```
- 影响：
  可揭示举报成员身份、时间和行为轨迹，属于后台高敏感 moderation 数据。
- 利用前提：
  需要后台权限。
- 现有防护：
  `mw.authAdminApi`、评论权限绑定。

## 5. 待验证点
- 举报记录 serializer 是否对举报者 member 字段做了最小化输出。
- 哪些后台角色或 integration token 可访问 `docName: comments` 的 browse 权限。
- 是否存在对已删除/隐藏成员的举报记录额外暴露。

## 6. 结论
该接口未见明确实现级高危漏洞，但它承载的是高敏感 moderation 元数据。应重点验证角色边界与序列化输出是否足够收敛。
