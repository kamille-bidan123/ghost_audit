# 接口审计报告

## 1. 审计入口
- 审计函数：`api.posts.bulkDestroy`
- 路由/URL：`DELETE /ghost/api/admin/posts`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js` -> `ghost/core/core/server/api/endpoints/posts.js` -> `ghost/core/core/server/services/posts/posts-service.js`
- 认证要求：`mw.authAdminApi`；权限声明为 `permissions: {method: 'destroy'}`。

## 2. 外部输入列表
| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
| --- | --- | --- | --- | --- | --- |
| 查询参数 | `filter` | Querystring | NQL 表达式 | 是 | 可选；代码未要求必填 |
| 认证凭据 | Session / Admin Token / Integration Token | Header/Cookie | Cookie / `Authorization` | 是 | integration token 允许 `posts -> DELETE` |

## 3. 数据流分析
1. 路由定义：`ghost/core/core/server/web/api/endpoints/admin/routes.js`
   `router.del('/posts', mw.authAdminApi, http(api.posts.bulkDestroy));`
2. `mw.authAdminApi` 完成后台认证与 allowlist 校验；`tokenPermissionCheck` 对 integration token 放行 `posts -> DELETE`。
3. endpoint 位于 `ghost/core/core/server/api/endpoints/posts.js` 的 `bulkDestroy`：
   - `options: ['filter']`
   - 没有 `validation.options.filter.required`
   - `query(frame)` 直接调用 `postsService.bulkDestroy(frame.options)`
4. 与 `pages.bulkDestroy` 不同，`posts` 路径未看到额外输入序列化来强制 `type:post` 或要求 filter。
5. `postsService.bulkDestroy` 位于 `ghost/core/core/server/services/posts/posts-service.js`：
   - 转入私有 `#bulkDestroy(options)`
   - `models.Post.getFilteredCollectionQuery({filter: options.filter, status:'all'})` 选出命中的 `posts.id` 与关联 `emails.id`
   - 删除 `posts_authors/posts_tags/posts_meta/mobiledoc_revisions/post_revisions/posts_products`
   - 删除 `email_recipient_failures/email_recipients/email_batches/email_spam_complaint_events`
   - 把 `suppressions.email_id` 置空
   - 删除 `emails` 表中的关联记录
   - 最终删除 `posts` 表中的记录并返回 `deleteIds`
6. 关键敏感点：
   - 删除范围完全受 `filter` 控制
   - 如果 `filter` 为空，当前代码路径没有主动阻止
   - 该路径会级联清理多张关系表，属于高破坏性写操作

## 4. 漏洞列表

### 漏洞 1: 缺省 `filter` 时可能触发全量文章删除
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  `api.posts.bulkDestroy` 仅声明 `options: ['filter']`，但没有将 `filter` 设为必填；服务层 `postsService.#bulkDestroy` 直接把 `options.filter` 传入 `models.Post.getFilteredCollectionQuery({filter, status:'all'})`。当 `filter` 缺失时，当前代码没有看到任何阻断逻辑，意味着查询会落到“全量 post 集合”，随后执行级联删除。
- 漏洞触发数据流：
  `DELETE /ghost/api/admin/posts` -> `api.posts.bulkDestroy`（未要求 filter） -> `postsService.bulkDestroy` -> `#bulkDestroy` -> `models.Post.getFilteredCollectionQuery({filter: undefined, status:'all'})` -> 删除所有命中 posts 及关联 email/relations。
- 漏洞触发 URL 参数构造：
```http
DELETE /ghost/api/admin/posts HTTP/1.1
Host: example.com
Authorization: Ghost <token>
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X DELETE \
  -H "Authorization: Ghost $TOKEN" \
  "https://example.com/ghost/api/admin/posts"
```
- 影响：
  所有文章及其邮件关联、修订记录、标签关系、作者关系可能被一次性删除，属于站点级破坏。
- 利用前提：
  需要后台权限或泄露的 integration token。
- 现有防护：
  需要通过 Admin API 认证与 destroy 权限检查。
- 绕过/失败原因分析：
  无需绕过；这是接口当前输入约束缺失导致的直接危险行为。

### 漏洞 2: Integration Token 可直接执行批量删除
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  `tokenPermissionCheck` 对 integration token allowlist 明确包含 `posts: ['GET','PUT','DELETE','POST']`。因此泄露的 integration token 不仅能读取和写入文章，还能调用高破坏性的批量删除接口。
- 漏洞触发数据流：
  `DELETE /ghost/api/admin/posts` -> `mw.authAdminApi` -> `tokenPermissionCheck(allowlisted posts DELETE)` -> `api.posts.bulkDestroy` -> `postsService.bulkDestroy`.
- 漏洞触发 URL 参数构造：
```http
DELETE /ghost/api/admin/posts?filter=status:[draft,published,scheduled,sent] HTTP/1.1
Host: example.com
Authorization: Ghost <leaked-integration-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X DELETE \
  -H "Authorization: Ghost $TOKEN" \
  "https://example.com/ghost/api/admin/posts?filter=status:[draft,published,scheduled,sent]"
```
- 影响：
  泄露的 integration token 可被直接用于清空内容库。
- 利用前提：
  已获得有效 integration token。
- 现有防护：
  需要 token 本身有效；依赖上层凭据管理。
- 绕过/失败原因分析：
  不是传统越权，而是高风险管理动作被暴露给广权限 token。

## 5. 待验证点
- 应在运行环境中确认 `filter` 缺失时 `getFilteredCollectionQuery` 是否确实返回全量文章；从当前代码看结论高度可信。
- 需要继续审计前端管理端是否默认总是携带过滤器，或是否存在二次确认，作为误操作缓解措施。

## 6. 结论
这是本批接口中另一个高风险点。最核心的问题是 `filter` 未被设为必填，而删除逻辑会对命中对象做深度级联清理；若缺省过滤真的命中全量集合，则该接口具备“一请求清库”的破坏能力。
