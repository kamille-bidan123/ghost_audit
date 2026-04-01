# 接口审计报告

## 1. 审计入口
- 审计函数：`api.posts.browse`
- 路由/URL：`GET /ghost/api/admin/posts`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js` -> `ghost/core/core/server/api/endpoints/posts.js`
- 认证要求：`mw.authAdminApi`；权限声明为 `permissions: {unsafeAttrs: ['status','authors','visibility']}`。

## 2. 外部输入列表
| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
| --- | --- | --- | --- | --- | --- |
| 查询参数 | `include` | Querystring | 逗号分隔字符串 | 是 | 允许 `tags,authors,authors.roles,email,tiers,newsletter,count.*,sentiment,post_revisions...` |
| 查询参数 | `filter` | Querystring | NQL 表达式 | 是 | 可筛选内容范围 |
| 查询参数 | `fields` | Querystring | 逗号分隔字符串 | 是 | 影响返回字段 |
| 查询参数 | `collection` | Querystring | 字符串 | 是 | 列表语义参数 |
| 查询参数 | `formats` | Querystring | 逗号分隔字符串 | 是 | 默认 `mobiledoc,lexical` |
| 查询参数 | `limit` | Querystring | 数值字符串 | 是 | 分页大小 |
| 查询参数 | `order` | Querystring | 排序表达式 | 是 | 排序字段 |
| 查询参数 | `page` | Querystring | 数值字符串 | 是 | 分页页码 |
| 查询参数 | `debug` | Querystring | 布尔/字符串 | 是 | 调试辅助 |
| 查询参数 | `absolute_urls` | Querystring | 布尔/字符串 | 是 | URL 输出控制 |
| 认证凭据 | Session / Admin Token / Integration Token | Header/Cookie | Cookie / `Authorization` | 是 | integration token 允许 `posts -> GET` |

## 3. 数据流分析
1. 路由定义：`ghost/core/core/server/web/api/endpoints/admin/routes.js`
   `router.get('/posts', mw.authAdminApi, http(api.posts.browse));`
2. `mw.authAdminApi` 完成后台认证；`tokenPermissionCheck` 对 integration token 放行 `posts -> GET`。
3. endpoint 位于 `ghost/core/core/server/api/endpoints/posts.js` 的 `browse`：
   - 接受 `include/filter/fields/collection/formats/limit/order/page/debug/absolute_urls`
   - 校验 `include` 与 `formats` allowlist
   - `query(frame)` 调用 `postsService.browsePosts(frame.options)`
4. 输入序列化位于 `ghost/core/core/server/api/endpoints/utils/serializers/input/posts.js` 的 `browse`：
   - `forcePageFilter(frame)` 实际强制 `type:post`
   - 对 Admin API 强制附加 `status:[draft,published,scheduled,sent]`
   - `defaultFormat(frame)` 默认返回 `mobiledoc,lexical`
   - `defaultRelations(frame)` 默认附加 `tags, authors, authors.roles, email, tiers, newsletter, count.clicks`
5. 服务层位于 `ghost/core/core/server/services/posts/posts-service.js`：
   - `browsePosts(options)` 直接执行 `models.Post.findPage(options)`
6. 底层分页位于 `ghost/core/core/server/models/base/plugins/crud.js` 的 `findPage`：
   - `getFilteredCollection(options)` 应用过滤条件与搜索条件
   - 允许 `options.columns/order/selectRaw/whereRaw/cte/from`
   - 返回分页数据与 pagination 元信息
7. 补充关联风险：
   - `ghost/core/core/server/api/endpoints/search-index.js` 的 `fetchPosts` 使用相同权限 `docName:'posts', method:'browse'`
   - 它会固定读取 `type:post+status:[draft,published,scheduled,sent]`，`limit:'10000'`，输出 `id,uuid,url,title,slug,status,published_at,visibility`
   - 说明“管理端搜索索引暴露面”与本接口共享同一权限域

## 4. 漏洞列表

### 漏洞 1: Integration Token 可枚举草稿、定时和已发送文章，并默认拿到编辑源数据
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  `posts.browse` 在 Admin API 下会自动扩大到 `status:[draft,published,scheduled,sent]`，并默认返回 `mobiledoc,lexical`。因此泄露的 integration token 可以批量枚举所有文章及其完整编辑源、作者关系、email/newsletter 关系和点击统计。
- 漏洞触发数据流：
  `GET /ghost/api/admin/posts` -> `tokenPermissionCheck(allowlisted posts GET)` -> `api.posts.browse` -> `serializers/input/posts.browse(type:post + full admin statuses + default formats/relations)` -> `postsService.browsePosts` -> `models.Post.findPage`.
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/posts?limit=100&include=email,newsletter,authors&formats=mobiledoc,lexical HTTP/1.1
Host: example.com
Authorization: Ghost <token>
Accept: application/json
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H "Authorization: Ghost $TOKEN" \
  "https://example.com/ghost/api/admin/posts?limit=100&include=email,newsletter,authors&formats=mobiledoc,lexical"
```
- 影响：
  可批量导出未发布内容、邮件发送关系、作者结构和编辑源，用于内容窃取或情报收集。
- 利用前提：
  已获得有效后台 token。
- 现有防护：
  需通过 Admin API 认证；`include/formats` 有 allowlist。
- 绕过/失败原因分析：
  无需绕过，问题在于高价值浏览能力直接开放给 integration token。

### 漏洞 2: 与搜索索引接口共享浏览权限，扩大标题/slug/可见性枚举面
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  管理端搜索索引接口 `ghost/core/core/server/api/endpoints/search-index.js` 的 `fetchPosts` 依赖与本接口相同的 `posts browse` 权限，但会以 `limit:10000` 拉取文章标题、slug、visibility 和 status。说明一旦能调用本接口，同一类凭据通常也能调用搜索索引接口做大规模枚举。
- 漏洞触发数据流：
  `posts browse permission` -> 可调用 `/ghost/api/admin/search-index` 的 `fetchPosts` -> 直接获取 1 万条内的 post 索引数据。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/posts?fields=id,title,slug,status,visibility HTTP/1.1
Host: example.com
Authorization: Ghost <token>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H "Authorization: Ghost $TOKEN" \
  "https://example.com/ghost/api/admin/posts?fields=id,title,slug,status,visibility&limit=500"
```
- 影响：
  攻击者可先用索引信息定位高价值草稿，再回到单条读取接口提取完整内容。
- 利用前提：
  已获得后台 token。
- 现有防护：
  仅凭据控制。
- 绕过/失败原因分析：
  这是权限面暴露，不是无认证漏洞。

### 漏洞 3: 复杂 NQL + 大分页存在资源消耗风险
- 结论：可能存在
- 漏洞等级：低
- 漏洞原理：
  `filter/order/limit/page/include` 全部可控，且默认关系中包含 `email/newsletter/count.clicks/authors`。当前调用链未显示统一限流或分页上限，复杂过滤和大分页可能带来数据库与序列化压力。
- 漏洞触发数据流：
  `GET /posts?filter=...&limit=...&include=...` -> `postsService.browsePosts` -> `models.Post.findPage`.
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/posts?limit=1000&include=email,newsletter,authors,tags&order=updated_at%20desc HTTP/1.1
Host: example.com
Authorization: Ghost <token>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H "Authorization: Ghost $TOKEN" \
  "https://example.com/ghost/api/admin/posts?limit=1000&include=email,newsletter,authors,tags&order=updated_at%20desc"
```
- 影响：
  可能造成后台接口响应变慢或被用于批量抓取。
- 利用前提：
  需要有效后台身份。
- 现有防护：
  `include/formats` 白名单；ORM 会限制 columns 到 permitted attributes。
- 绕过/失败原因分析：
  目前无法确认是否存在统一 `limit` 上限，需运行态验证。

## 5. 待验证点
- 需要确认 API framework 是否对 `limit` 设有全局上限。
- `fields` 是否可与 `defaultFormat/defaultRelations` 组合出比预期更宽的敏感数据面，需要继续跟踪输出序列化。
- 应联动验证 `GET /ghost/api/admin/search-index` 的访问控制和缓存策略，确认搜索索引是否被额外缓存或前端预取。

## 6. 结论
`GET /ghost/api/admin/posts` 没有看到直接注入漏洞，但它是非常高价值的后台枚举接口。最大风险是 token 泄露后可批量读取草稿、邮件关联和编辑源；同时它与管理端搜索索引接口共享同一浏览权限域，扩大了标题、slug 与可见性元数据的暴露面。
