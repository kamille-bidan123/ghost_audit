# 接口审计报告

## 1. 审计入口
- 审计函数：`api.posts.read`
- 路由/URL：`GET /ghost/api/admin/posts/:id`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Path | `id` | `frame.data.id` | post id | 是 | 目标文章 ID |
| Query | `include` | `frame.options.include` | 关联列表 | 是 | 可含 `email`、`post_revisions`、`authors.roles` 等 |
| Query | `fields` / `formats` / `absolute_urls` / `debug` | `frame.options` | string/list | 是 | 控制输出字段与格式 |
| Header | `Authorization` / Cookie | Header | token/session | 是 | 后台认证 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):35 注册为 `GET /ghost/api/admin/posts/:id`。
2. endpoint 位于 [ghost/core/core/server/api/endpoints/posts.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/posts.js):100 的 `read`：
   - 允许 `include` 取值：`tags/authors/authors.roles/email/tiers/newsletter/count.* /post_revisions/...`
   - 调用 `postsService.readPost(frame)`
3. `readPost()` 位于 [ghost/core/core/server/services/posts/posts-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/posts/posts-service.js):34：
   - `models.Post.findOne(frame.data, frame.options)`
   - 若不存在抛 `NotFoundError`
   - 返回 `model.toJSON(frame.options)`
4. 该接口是后台单对象读取入口，返回内容完全取决于 `include/fields/formats` 及 Post serializer。

## 4. 漏洞列表

### 漏洞 1: 单篇文章读取支持 `email`、`post_revisions` 等高敏感关联，存在后台数据扩散面
- 结论：待验证
- 漏洞等级：中
- 漏洞原理：
  该接口允许请求方主动拉取 `email`、`post_revisions`、`authors.roles`、`count.clicks` 等高敏感关联与统计。若后台角色或 integration token 权限边界过宽，单篇文章读取就可能变成一个“文章内容 + 邮件发送状态 + 修订历史 + 角色信息”的聚合泄露面。
- 漏洞触发数据流：
  `GET /ghost/api/admin/posts/:id?include=email,post_revisions,authors.roles`
  -> `api.posts.read`
  -> `postsService.readPost`
  -> `models.Post.findOne(..., frame.options)`
  -> `model.toJSON(frame.options)`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/posts/POST_ID?include=email,post_revisions,authors.roles HTTP/1.1
Host: target
Authorization: Ghost ADMIN_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/admin/posts/POST_ID?include=email,post_revisions,authors.roles' \
  -H 'Authorization: Ghost REDACTED'
```
- 影响：
  可能扩大后台调用方可见的数据范围，尤其是邮件与修订历史。
- 利用前提：
  需要后台权限。
- 现有防护：
  `include` 有 allowlist，且需后台鉴权。

## 5. 待验证点
- Post serializer 对 `email`、`post_revisions`、`authors.roles` 的字段裁剪程度。
- integration token 是否可调用 `posts.read` 并读取这些高敏感关联。
- 后台是否允许读取草稿/定时/已发送文章的全部版本数据。

## 6. 结论
该接口未见直接实现缺陷，主要风险在于它是高聚合度的后台单对象读取面。应继续验证权限边界与 serializer 是否符合最小化原则。
