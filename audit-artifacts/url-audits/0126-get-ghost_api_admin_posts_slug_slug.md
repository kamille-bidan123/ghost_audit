# 接口审计报告

## 1. 审计入口
- 审计函数：`api.posts.read`
- 路由/URL：`GET /ghost/api/admin/posts/slug/:slug`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Path | `slug` | `frame.data.slug` | post slug | 是 | 目标文章 slug |
| Query | `include` / `fields` / `formats` | `frame.options` | string/list | 是 | 影响输出内容 |
| Header | `Authorization` / Cookie | Header | token/session | 是 | 后台认证 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):36 注册为 `GET /ghost/api/admin/posts/slug/:slug`。
2. 该路由与 `GET /posts/:id` 复用同一个 endpoint [ghost/core/core/server/api/endpoints/posts.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/posts.js):100 的 `read`。
3. `postsService.readPost(frame)` 会调用 `models.Post.findOne(frame.data, frame.options)`；这里 `frame.data` 中的关键标识是 `slug` 而不是 `id`。
4. 成功后返回 `model.toJSON(frame.options)`，因此其数据可见性与 `GET /posts/:id` 基本一致。

## 4. 漏洞列表

### 漏洞 1: 通过 slug 读取单篇文章同样可访问高敏感关联，形成第二条等价读取入口
- 结论：待验证
- 漏洞等级：中
- 漏洞原理：
  与 `GET /posts/:id` 相比，这个接口只是把定位键换成了 `slug`，但仍可配合 `include=email,post_revisions,authors.roles` 等高敏感关联。若 slug 更容易从前端、预览链接或站点结构中获取，那么它会成为更方便的后台定向读取入口。
- 漏洞触发数据流：
  `GET /ghost/api/admin/posts/slug/:slug?include=...`
  -> `api.posts.read`
  -> `postsService.readPost`
  -> `models.Post.findOne({slug}, frame.options)`
  -> `model.toJSON(frame.options)`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/posts/slug/welcome-post?include=email,post_revisions HTTP/1.1
Host: target
Authorization: Ghost ADMIN_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/admin/posts/slug/welcome-post?include=email,post_revisions' \
  -H 'Authorization: Ghost REDACTED'
```
- 影响：
  提供了另一条单对象高聚合读取入口。
- 利用前提：
  需要后台权限。
- 现有防护：
  `mw.authAdminApi`、`include` allowlist。

## 5. 待验证点
- slug 读取是否允许命中 draft/scheduled posts，或仅限公开 slug。
- slug 冲突、历史 slug、重定向 slug 的处理边界。
- integration token 的实际读取范围。

## 6. 结论
该接口风险画像与 `GET /posts/:id` 基本一致，只是定位方式更贴近外部可见信息。需要继续关注权限与 serializer 边界。
