# 接口审计报告

## 1. 审计入口
- 审计函数：`api.pages.bulkDestroy`
- 路由/URL：`DELETE /ghost/api/admin/pages`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):57
  - [pages.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/pages.js):192
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 查询参数 | `filter` | Query string | NQL string | 是 | 批量删除范围 |
| 请求头 | `Authorization` | Header | `Ghost <jwt>` | 是 | `pages DELETE` 对 integration token 放行 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):57 注册：`router.del('/pages', mw.authAdminApi, http(api.pages.bulkDestroy));`
2. `tokenPermissionCheck` 对 `pages DELETE` 放行 integration token。
3. input serializer 在 [input/pages.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/input/pages.js):267：
   - 强制在 filter 上追加 `type:page`
4. endpoint 在 [pages.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/pages.js):192：
   - 以 `permissions: {docName:'posts', method:'destroy'}` 进入 `postsService.bulkDestroy(frame.options)`
5. `postsService.bulkDestroy()` 在 [posts-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/posts/posts-service.js):324：
   - 事务内查询所有匹配 posts 及关联 emails
   - 批量删除 `posts_authors/posts_tags/posts_meta/mobiledoc_revisions/post_revisions/posts_products`
   - 删除邮件关联表 `email_recipient_failures/email_recipients/email_batches/email_spam_complaint_events`
   - 对 `suppressions` 的 `email_id` 置空
   - 最后删除 `emails` 与 `posts`

## 4. 漏洞列表

### 漏洞 1: integration token 可批量删除页面及其邮件/修订关联数据
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  `DELETE /pages` 并不是简单删除页面记录，而是会级联清理 revisions、邮件和内容关系表。当前该接口仍被 integration token allowlist 放行，因此泄露的集成 token 可造成大范围内容破坏。
- 漏洞触发数据流：
  `DELETE /ghost/api/admin/pages?filter=...`
  -> `tokenPermissionCheck` 放行 `pages DELETE`
  -> `api.pages.bulkDestroy`
  -> `input/pages.bulkDestroy` 强制 `type:page`
  -> `postsService.bulkDestroy`
  -> 级联删除 posts/emails/revisions/relations
- 漏洞触发 URL 参数构造：
```http
DELETE /ghost/api/admin/pages?filter=status:[draft,published,scheduled] HTTP/1.1
Host: target
Authorization: Ghost INTEGRATION_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X DELETE \
  -H 'Authorization: Ghost INTEGRATION_TOKEN' \
  "https://target/ghost/api/admin/pages?filter=status:[draft,published,scheduled]"
```
- 影响：
  可批量摧毁页面内容、历史修订和邮件关联数据，恢复成本高。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  serializer 会强制只删 `type:page`。
- 绕过/失败原因分析：
  类型限制不能缓解大规模页面删除的破坏性。

### 漏洞 2: 批量删除链路复杂，存在高成本 DoS 与业务一致性风险
- 结论：存在
- 漏洞等级：中高
- 漏洞原理：
  删除流程要处理多张内容和邮件表，对大站点是一条高成本事务链。恶意宽 filter 可触发长事务和较大数据库压力。
- 漏洞触发数据流：
  wide `filter`
  -> `getFilteredCollectionQuery(...).leftJoin('emails',...)`
  -> 多表 `bulkDestroy/bulkEdit`
  -> 最终删除 posts/emails
- 漏洞触发 URL 参数构造：
```http
DELETE /ghost/api/admin/pages?filter=updated_at:>='2000-01-01' HTTP/1.1
Host: target
Authorization: Ghost TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X DELETE \
  -H 'Authorization: Ghost TOKEN' \
  "https://target/ghost/api/admin/pages?filter=updated_at:>='2000-01-01'"
```
- 影响：
  可形成内容面 DoS 或长时间锁表压力。
- 利用前提：
  需要 token，且页面规模较大。
- 现有防护：
  事务包裹有助于一致性，但也会放大资源消耗。
- 绕过/失败原因分析：
  属于高成本批量操作的天然风险。

## 5. 待验证点
- integration token 调用该接口时，是否会被更深层 `posts destroy` 权限再收紧。

## 6. 结论
这是内容链路中非常高危的批量删除接口。核心问题是 integration token 可直达，并且删除副作用覆盖页面、修订和邮件关联。
