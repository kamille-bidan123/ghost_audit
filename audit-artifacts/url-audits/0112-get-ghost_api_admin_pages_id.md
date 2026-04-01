# 接口审计报告

## 1. 审计入口
- 审计函数：`api.pages.read`
- 路由/URL：`GET /ghost/api/admin/pages/:id`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js` -> `ghost/core/core/server/api/endpoints/pages.js`
- 认证要求：`mw.authAdminApi`，允许已登录后台用户或 Admin/Integration API Key 进入；随后按 `permissions: {docName: 'posts', unsafeAttrs: ['status','authors','visibility']}` 进入对象权限判断。

## 2. 外部输入列表
| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
| --- | --- | --- | --- | --- | --- |
| 路径参数 | `id` | URL `/pages/:id` | 字符串，Ghost ObjectId | 是 | 进入 `frame.data.id` |
| 查询参数 | `include` | Querystring | 逗号分隔字符串 | 是 | 仅允许 `tags, authors, authors.roles, tiers, count.signups, count.paid_conversions, post_revisions, post_revisions.author` |
| 查询参数 | `fields` | Querystring | 逗号分隔字符串 | 是 | 影响返回字段 |
| 查询参数 | `formats` | Querystring | 逗号分隔字符串 | 是 | 允许 `models.Post.allowedFormats` |
| 查询参数 | `debug` | Querystring | 布尔/字符串 | 是 | 仅开发调试用途 |
| 查询参数 | `absolute_urls` | Querystring | 布尔/字符串 | 是 | 影响 URL 序列化 |
| 认证凭据 | Session / Admin Token / Integration Token | Header/Cookie | Cookie / `Authorization` | 是 | `tokenPermissionCheck` 允许 `pages -> GET` |

## 3. 数据流分析
1. 路由定义位于 `ghost/core/core/server/web/api/endpoints/admin/routes.js`：
   `router.get('/pages/:id', mw.authAdminApi, http(api.pages.read));`
2. `mw.authAdminApi` 位于 `ghost/core/core/server/web/api/endpoints/admin/middleware.js`，中间件链为：
   `authenticateAdminApi` -> `authorizeAdminApi` -> `updateUserLastSeen` -> `cors` -> `adminSSLAndHostRedirect` -> `prettyUrls` -> `tokenPermissionCheck`。
3. `authenticateAdminApi` 位于 `ghost/core/core/server/services/auth/authenticate.js`，会并行尝试：
   `apiKeyAuth.admin.authenticate` 与 `session.authenticate`。
4. `authorizeAdminApi` 位于 `ghost/core/core/server/services/auth/authorize.js`，仅要求请求中存在 `req.user` 或 `req.api_key`。
5. `tokenPermissionCheck` 位于 `ghost/core/core/server/web/api/endpoints/admin/middleware.js`。对 integration token 采用 allowlist；`pages` 允许 `GET`，因此泄露的 integration token 可访问该接口。
6. endpoint 位于 `ghost/core/core/server/api/endpoints/pages.js` 的 `read` 控制器：
   - 允许 `data: ['id', 'slug', 'uuid']`
   - 允许 `options: ['include','fields','formats','debug','absolute_urls','forUpdate','transacting']`
   - `query(frame)` 执行 `models.Post.findOne(frame.data, frame.options)`。
7. 输入序列化位于 `ghost/core/core/server/api/endpoints/utils/serializers/input/pages.js` 的 `read`：
   - `forcePageFilter(frame)` 强制在 `frame.options.filter` 中附加 `type:page`
   - `forceStatusFilter(frame)` 对 Admin API 强制附加 `status:[draft,published,scheduled]`
   - `defaultFormat(frame)` 默认返回 `mobiledoc,lexical`
   - `defaultRelations(frame)` 默认附加 `tags, authors, authors.roles, tiers, count.signups, count.paid_conversions`
8. 数据读取位于 `ghost/core/core/server/models/post.js` 的 `Post.findOne`，其下层调用 `ghost/core/core/server/models/base/plugins/crud.js` 的 `findOne`：
   - `applyDefaultAndCustomFilters(options)` 将 `type:page + status:[draft,published,scheduled]` 作为查询过滤条件应用到 ORM 查询
   - `options.columns` 会被限制为 `permittedAttributes()`
9. `Post.parse` 位于 `ghost/core/core/server/models/post.js`，会把 `mobiledoc/lexical/html/plaintext/custom_excerpt/codeinjection_*` 等字段中的 transform-ready URL 转为绝对 URL 后再返回。
10. 最终敏感输出点是 Admin API 响应体。若未显式收缩 `fields/formats`，默认会返回页面正文编辑源（`mobiledoc`、`lexical`）以及作者、层级和部分统计关系。

## 4. 漏洞列表

### 漏洞 1: Integration Token 可读取草稿页面与编辑源内容
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  该接口属于 Admin API，但 `tokenPermissionCheck` 明确允许 integration token 访问 `pages -> GET`。同时 `pages.read` 的输入序列化会在 Admin API 下默认附加 `formats=mobiledoc,lexical` 和多组关联关系，因此一旦 token 泄露，攻击者不仅能读取已发布页面，还能读取草稿/定时页面以及完整编辑器源数据。
- 漏洞触发数据流：
  `GET /ghost/api/admin/pages/:id` -> `mw.authAdminApi` -> `tokenPermissionCheck(allowlisted pages GET)` -> `api.pages.read` -> `serializers/input/pages.read(forcePageFilter + forceStatusFilter + defaultFormat)` -> `models.Post.findOne(...)` -> 返回页面完整内容。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/pages/662f0e0d4b0f4e0012ab3456?include=authors,tags&formats=mobiledoc,lexical HTTP/1.1
Host: example.com
Authorization: Ghost <leaked-admin-or-integration-token>
Accept: application/json
```
- 漏洞利用脚本或命令行：
```bash
curl -i \
  -H "Authorization: Ghost $TOKEN" \
  "https://example.com/ghost/api/admin/pages/662f0e0d4b0f4e0012ab3456?include=authors,tags&formats=mobiledoc,lexical"
```
- 影响：
  草稿页面、定时页面、编辑器原始内容、作者关系和部分统计元数据可被离线导出，利于内容窃取、钓鱼预热和后台情报收集。
- 利用前提：
  已获得有效 Admin Session、Admin API Token 或 Integration Token。
- 现有防护：
  需要通过 `mw.authAdminApi`；`include` 与 `formats` 有 allowlist；`type:page` 与状态过滤被强制附加。
- 绕过/失败原因分析：
  这不是未授权读取，而是高价值读取面本身暴露给 integration token。若 token 未泄露，则无法触发。

### 漏洞 2: 富文本正文与代码注入字段的下游渲染风险
- 结论：待验证
- 漏洞等级：中
- 漏洞原理：
  该读取接口会直接返回页面的 `mobiledoc/lexical` 编辑源；`Post.parse` 还会把 `codeinjection_head`、`codeinjection_foot`、`html` 等字段中的 URL 还原。当前调用链中未看到针对输出内容的额外 HTML 清洗。若下游管理端或主题预览将这些字段以不安全方式渲染，可能形成存储型 XSS 或模板注入链。
- 漏洞触发数据流：
  写入型接口把恶意 `html/codeinjection_*` 持久化到 `posts/posts_meta` -> 本接口通过 `models.Post.findOne` 读取 -> Admin UI 或主题预览消费这些字段。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/pages/662f0e0d4b0f4e0012ab3456?formats=mobiledoc,lexical HTTP/1.1
Host: example.com
Authorization: Ghost <token>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H "Authorization: Ghost $TOKEN" \
  "https://example.com/ghost/api/admin/pages/$PAGE_ID?formats=mobiledoc,lexical" | jq .
```
- 影响：
  若下游存在不安全渲染点，可将持久化恶意内容转化为后台 XSS 或前台模板污染。
- 利用前提：
  需要先有写入能力，且后续存在不安全渲染点。
- 现有防护：
  本接口只负责读取；`include/formats` 有 allowlist。
- 绕过/失败原因分析：
  仅凭当前读取链无法证明 XSS 成立，需结合 Admin 前端、主题渲染或预览链继续验证。

## 5. 待验证点
- `fields` 是否允许攻击者显式请求更多敏感列，需要结合 API framework 的字段映射继续确认。
- `limit/page` 不在该接口出现，但返回体默认包含编辑源；应继续确认管理端是否在浏览器中直接把 `mobiledoc/lexical/html` 以 `innerHTML` 方式渲染。
- 应继续审计 `GET /ghost/api/admin/search-index` 与本接口的 token 暴露面是否被同一类 integration token 共享使用。

## 6. 结论
该接口本身通过 `type:page` 与状态过滤避免了把 `post` 当成 `page` 读取，也未看到直接的 SQL 注入或 IDOR 证据。主要风险在于：Admin/integration token 一旦泄露，可直接读取草稿页面与完整编辑源；此外，返回的富文本与代码注入字段会放大下游渲染面的安全风险。
