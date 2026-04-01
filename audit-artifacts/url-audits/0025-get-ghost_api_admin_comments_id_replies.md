# 接口审计报告

## 1. 审计入口
- 审计函数：`api.commentReplies.browse`
- 路由/URL：`GET /ghost/api/admin/comments/:id/replies`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js:48`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Path | `id` | `frame.options.id` | comment id | 是 | 父评论 ID |
| Query | `include` | `frame.options.include` | 关系名列表 | 是 | 可带 `member`、`liked`、`replies.member` 等 |
| Query | `page` / `limit` / `filter` / `order` | `frame.options` | string/number | 是 | 分页与排序 |
| Query | `impersonate_member_uuid` | `frame.options` | uuid | 是 | 用于管理员模拟成员上下文 |
| Header | `Authorization` / Cookie | Header | token/session | 是 | 后台认证 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):48 注册为 `GET /ghost/api/admin/comments/:id/replies`。
2. endpoint 位于 [ghost/core/core/server/api/endpoints/comment-replies.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/comment-replies.js):7：
   - 接受 `include/page/limit/filter/order/debug/id/impersonate_member_uuid`
   - `permissions: true`
   - 调用 `commentsService.controller.adminReplies(frame)`
3. `adminReplies` 位于 [ghost/core/core/server/services/comments/comments-controller.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-controller.js):182：
   - 强制 `frame.options.isAdmin = true`
   - 强制 `frame.options.order = 'created_at asc'`
   - 调用 `#setImpersonationContext(frame.options)` 将 `impersonate_member_uuid` 映射为 acting member
   - 调用 `service.getReplies(frame.options.id, _.omit(frame.options, 'id'))`
4. `getReplies` 位于 [ghost/core/core/server/services/comments/comments-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-service.js):228：
   - `checkEnabled()`
   - `models.Comment.findPage({...options, parentId: id})`
5. 这里的数据流关键点有两个：
   - 可通过 `include` 拉取 reply 的 `member`、`liked`、`count.likes`、`in_reply_to`
   - 可通过 `impersonate_member_uuid` 改变“当前成员是否点赞”等上下文字段

## 4. 漏洞列表

### 漏洞 1: 管理端 replies 查询允许注入 `impersonate_member_uuid`，需确认是否存在成员上下文越界
- 结论：待验证
- 漏洞等级：中
- 漏洞原理：
  admin replies 路由显式接受 `impersonate_member_uuid`，并在 controller 中调用 `#setImpersonationContext`。这会影响 `liked` 等与“当前成员视角”相关的字段。若该映射逻辑未严格限制为纯展示目的，可能被用来探测任意成员与评论之间的交互关系，甚至影响后续授权判断。
- 漏洞触发数据流：
  `GET /ghost/api/admin/comments/:id/replies?impersonate_member_uuid=...`
  -> `api.commentReplies.browse`
  -> `commentsService.controller.adminReplies`
  -> `#setImpersonationContext(frame.options)`
  -> `models.Comment.findPage({... parentId:id})`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/comments/COMMENT_ID/replies?include=member,liked&impersonate_member_uuid=MEMBER_UUID HTTP/1.1
Host: target
Authorization: Ghost ADMIN_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/comments/COMMENT_ID/replies?include=member,liked&impersonate_member_uuid=MEMBER_UUID' \
  -H 'Authorization: Ghost REDACTED'
```
- 影响：
  可能被用于后台枚举“某个成员是否点赞/参与了某评论线程”等交互关系，构成额外隐私暴露面。
- 利用前提：
  需要后台权限。
- 现有防护：
  `mw.authAdminApi`、评论权限检查。

### 漏洞 2: `include` 可扩展多层关联，存在待验证的过度数据返回面
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  endpoint allowlist 包含 `member`、`replies.member`、`in_reply_to`、`liked` 等多个关联。当前静态路径未显示对这些关联对象做字段最小化控制，后台或集成调用可能得到超出 UI 所需的评论参与者数据。
- 漏洞触发数据流：
  `include=member,replies.member,in_reply_to`
  -> `models.Comment.findPage`
  -> 关联对象一并进入响应
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/comments/COMMENT_ID/replies?include=member,replies.member,in_reply_to&page=1&limit=100 HTTP/1.1
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/comments/COMMENT_ID/replies?include=member,replies.member,in_reply_to&page=1&limit=100' \
  -H 'Authorization: Ghost REDACTED'
```
- 影响：
  更偏后台隐私扩散与数据最小化问题。
- 利用前提：
  需要后台权限。
- 现有防护：
  `include` 有 allowlist。

## 5. 待验证点
- `#setImpersonationContext` 对任意 `member_uuid` 的处理与权限边界。
- `Comment` serializer 对 `member`/`in_reply_to` 等关联字段的实际输出内容。
- 大量 replies 的分页查询是否容易形成高成本 moderation 枚举。

## 6. 结论
该接口的主要关注点不是直接越权，而是“管理员成员伪装上下文”与“多层 include”共同形成的数据可见性边界。需要结合 serializer 与角色权限继续确认。
