# 接口审计报告

## 1. 审计入口
- 审计函数：`api.tags.browse`
- 路由/URL：`GET /ghost/api/admin/tags`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Query | `include` | `frame.options.include` | `count.posts` | 是 | 可请求文章计数 |
| Query | `filter` / `fields` / `limit` / `order` / `page` | `frame.options` | string/number | 是 | 标签枚举控制 |
| Header | `Authorization` / Cookie | Header | token/session | 是 | 后台认证 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):106 注册为 `GET /ghost/api/admin/tags`。
2. endpoint 位于 [ghost/core/core/server/api/endpoints/tags.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/tags.js):11 的 `browse`：
   - 允许 `include=count.posts`
   - `permissions: true`
   - 直接调用 `models.Tag.findPage(frame.options)`
3. `Tag.countRelations().posts()` 位于 [ghost/core/core/server/models/tag.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/tag.js):169：
   - 通过 `posts_tags` 关联统计 `count__posts`
   - 仅在 public context 才会过滤为 `posts.type='post'` 且 `status='published'`
4. 本接口属于 admin context，因此 `count.posts` 统计不会自动收缩到公开文章。

## 4. 漏洞列表

### 漏洞 1: `count.posts` 在后台上下文会统计全部关联文章，可能暴露草稿/内部内容规模
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  `count.posts` 只有在 `options.context.public` 下才限制为公开已发布文章；admin 路径不会启用该限制。因此后台调用方可以通过标签列表直接看到某个标签关联的全部文章数量，包括草稿、定时或内部内容。
- 漏洞触发数据流：
  `GET /ghost/api/admin/tags?include=count.posts`
  -> `api.tags.browse`
  -> `models.Tag.findPage(frame.options)`
  -> `Tag.countRelations().posts()`
  -> 返回所有关联 post 数量
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/tags?include=count.posts&limit=100 HTTP/1.1
Host: target
Authorization: Ghost ADMIN_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/admin/tags?include=count.posts&limit=100' \
  -H 'Authorization: Ghost REDACTED'
```
- 影响：
  可泄露后台内容组织规模与内部编辑状态。
- 利用前提：
  需要后台权限。
- 现有防护：
  仅后台鉴权。

## 5. 待验证点
- integration token 是否可 browse tags 并看到 `count.posts`。
- `filter` 可用字段范围及复杂查询性能边界。
- 输出层是否暴露 internal tag 的全部元数据。

## 6. 结论
该接口主要是后台标签枚举面，风险集中在 `count.posts` 对内部文章规模的可见性，而不是直接越权。
