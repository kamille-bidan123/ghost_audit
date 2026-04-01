# 接口审计报告

## 1. 审计入口
- 审计函数：`api.commentLikes.browse`
- 路由/URL：`GET /ghost/api/admin/comments/:id/likes`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js:50`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Path | `id` | `frame.options.id` | comment id | 是 | 目标评论 ID |
| Query | `page` / `limit` | `frame.options` | number | 是 | 分页控制 |
| Header | `Authorization` | Header | `Ghost <jwt>` | 是 | Admin API token |
| Cookie | `ghost-admin-api-session` | Header | Session Cookie | 是 | 后台 session |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):50 注册为 `GET /ghost/api/admin/comments/:id/likes`，中间件为 `mw.authAdminApi`。
2. endpoint 位于 [ghost/core/core/server/api/endpoints/comment-likes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/comment-likes.js):6：
   - 读取 `id/page/limit`
   - `permissions: {docName: 'comments'}`
   - 调用 `commentsService.controller.getCommentLikes(frame)`
3. controller 位于 [ghost/core/core/server/services/comments/comments-controller.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-controller.js):274：
   - 取出 `frame.options.id`
   - 调用 `service.getCommentLikes(commentId, {page, limit})`
4. service 位于 [ghost/core/core/server/services/comments/comments-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-service.js):265：
   - 先 `models.Comment.findOne({id: commentId})` 确认评论存在
   - 然后 `models.CommentLike.findPage({filter: "comment_id:'...'", withRelated: ['member'], order: 'created_at desc', page, limit})`
5. 返回数据包含点赞记录及关联 `member` 信息。当前代码未见在该接口层面对 member 输出字段做二次收缩。

## 4. 漏洞列表

### 漏洞 1: 评论点赞列表返回完整 member 关联对象，存在待验证的后台隐私扩散面
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  `CommentLike.findPage(..., withRelated: ['member'])` 会把点赞者 member 模型联表取回。该接口用于后台 moderation 是合理的，但当前静态路径未显示对返回字段做最小化约束。若 member serializer 未统一裁剪，后台低权限使用者或集成 token 可能获取超出“点赞者身份”所需的成员资料。
- 漏洞触发数据流：
  `GET /ghost/api/admin/comments/:id/likes`
  -> `api.commentLikes.browse`
  -> `commentsService.controller.getCommentLikes`
  -> `models.CommentLike.findPage(... withRelated:['member'])`
  -> 响应返回点赞者 member 数据
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/comments/COMMENT_ID/likes?page=1&limit=50 HTTP/1.1
Host: target
Authorization: Ghost ADMIN_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/comments/COMMENT_ID/likes?page=1&limit=50' \
  -H 'Authorization: Ghost REDACTED'
```
- 影响：
  若 serializer 未裁剪，可能把 member email、labels、订阅态等后台敏感字段暴露到评论 moderation 查询。
- 利用前提：
  需要有效后台权限。
- 现有防护：
  `mw.authAdminApi`、`permissions.docName='comments'`。

## 5. 待验证点
- `CommentLike` 输出 serializer 对 `member` 关联字段的实际裁剪范围。
- integration token 是否具备 `comments` browse 权限，从而可批量拉取点赞者信息。
- 大 `limit` 下是否存在高成本查询或 moderation 页面枚举风险。

## 6. 结论
该接口未见直接高危漏洞，风险集中在“后台评论审计接口是否返回了超出必要范围的成员数据”。应优先验证 serializer 输出面与角色权限边界。
