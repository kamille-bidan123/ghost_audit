# 接口审计报告

## 1. 审计入口
- 审计函数：`api.comments.browse`
- 路由/URL：`GET /ghost/api/admin/comments/post/:post_id`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js:51`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Path | `post_id` | `frame.options.post_id` | post id | 是 | 目标文章 ID |
| Query | `include` / `page` / `limit` / `fields` / `filter` / `order` | `frame.options` | string/number | 是 | 评论查询控制 |
| Query | `impersonate_member_uuid` | `frame.options` | uuid | 是 | 管理员模拟成员视角 |
| Header | `Authorization` / Cookie | Header | token/session | 是 | 后台认证 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):51 注册为 `GET /ghost/api/admin/comments/post/:post_id`。
2. endpoint 位于 [ghost/core/core/server/api/endpoints/comments.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/comments.js):66 的 `browse`：
   - 要求 `post_id`
   - `permissions: true`
   - 调用 `commentsService.controller.adminBrowse(frame)`
3. `adminBrowse` 位于 [ghost/core/core/server/services/comments/comments-controller.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-controller.js):115：
   - 若同时传入 `filter`，则创建 `mongoTransformer`，把 `post_id` 与自定义 filter 组合成 `$and`
   - 否则直接设置 `frame.options.filter = "post_id:..."`
   - 设置 `frame.options.isAdmin = true`
   - 执行 `#setImpersonationContext(frame.options)`
   - 调用 `service.getAdminComments(frame.options)`
4. `getAdminComments` 位于 [ghost/core/core/server/services/comments/comments-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-service.js):217：
   - `checkEnabled()`
   - `models.Comment.findPage({...options, parentId: null, isAdmin: true})`
5. 这意味着该接口能在单篇文章范围内枚举所有顶层评论，并可叠加成员视角、关联对象和自定义 filter。

## 4. 漏洞列表

### 漏洞 1: 后台评论浏览支持成员伪装上下文，可能用于枚举任意成员的互动状态
- 结论：待验证
- 漏洞等级：中
- 漏洞原理：
  与 replies 路径类似，`adminBrowse` 会接收并消费 `impersonate_member_uuid`。这会影响评论列表中的 `liked` 等成员相关派生字段。若调用方可自由指定任意 member uuid，就能把后台评论浏览接口当作“成员互动探针”，查询指定成员在某篇文章评论区的点赞/交互状态。
- 漏洞触发数据流：
  `GET /ghost/api/admin/comments/post/:post_id?impersonate_member_uuid=...`
  -> `api.comments.browse`
  -> `commentsService.controller.adminBrowse`
  -> `#setImpersonationContext`
  -> `models.Comment.findPage({... isAdmin:true, parentId:null})`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/comments/post/POST_ID?include=member,liked&impersonate_member_uuid=MEMBER_UUID HTTP/1.1
Host: target
Authorization: Ghost ADMIN_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/comments/post/POST_ID?include=member,liked&impersonate_member_uuid=MEMBER_UUID' \
  -H 'Authorization: Ghost REDACTED'
```
- 影响：
  可能额外暴露指定成员在评论区的参与与偏好信息。
- 利用前提：
  需要后台权限。
- 现有防护：
  `mw.authAdminApi`。

### 漏洞 2: `filter + mongoTransformer` 组合带来待验证的复杂查询与枚举面
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  controller 会把外部 `filter` 与强制 `post_id` 条件拼接成复合查询。虽然这是预期功能，但复杂 filter 在后台 moderation 列表中往往带来高成本查询、边界字段探测或额外关联暴露问题，需要结合 NQL 解析和 Comment 模型的可过滤字段继续确认。
- 漏洞触发数据流：
  外部 `filter`
  -> `adminBrowse` 构造 `mongoTransformer`
  -> `models.Comment.findPage`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/comments/post/POST_ID?filter=status:published+created_at:>'2025-01-01'&limit=100 HTTP/1.1
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/comments/post/POST_ID?filter=status:published%2Bcreated_at:%3E%272025-01-01%27&limit=100' \
  -H 'Authorization: Ghost REDACTED'
```
- 影响：
  更偏查询面放大和潜在性能问题，而非直接越权。
- 利用前提：
  需要后台权限。
- 现有防护：
  强制附加 `post_id` 条件。

## 5. 待验证点
- `Comment` 模型允许的 filter 字段范围。
- `impersonate_member_uuid` 到 member id 的映射逻辑与失败行为。
- serializer 对 `member/post/in_reply_to` 关联的字段收敛程度。

## 6. 结论
该接口是评论 moderation 的主查询面。当前主要风险是成员伪装上下文和复杂过滤器共同扩大了“谁能看见什么”的边界，而不是明显的匿名越权漏洞。
