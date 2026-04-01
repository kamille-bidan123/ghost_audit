# 接口审计报告

## 1. 审计入口
- 审计函数：`api.posts.add`
- 路由/URL：`POST /ghost/api/admin/posts`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js` -> `ghost/core/core/server/api/endpoints/posts.js`
- 认证要求：`mw.authAdminApi`；权限声明为 `permissions: {unsafeAttrs: ['status','authors','visibility']}`。

## 2. 外部输入列表
| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
| --- | --- | --- | --- | --- | --- |
| 查询参数 | `include` | Querystring | 字符串 | 是 | 影响回包关系 |
| 查询参数 | `formats` | Querystring | 字符串 | 是 | 允许 `models.Post.allowedFormats` |
| 查询参数 | `source` | Querystring | 字符串 | 是 | 仅允许 `html` |
| Body | `posts[0].*` | JSON Body | 对象 | 是 | 可含 `title/html/lexical/mobiledoc/custom_excerpt/codeinjection_*/authors/tags/posts_meta/visibility` 等 |
| 认证凭据 | Session / Admin Token / Integration Token | Header/Cookie | Cookie / `Authorization` | 是 | integration token 允许 `posts -> POST` |

## 3. 数据流分析
1. 路由定义：`ghost/core/core/server/web/api/endpoints/admin/routes.js`
   `router.post('/posts', mw.authAdminApi, http(api.posts.add));`
2. `mw.authAdminApi` 执行后台认证与 token allowlist；integration token 对 `posts -> POST` 放行。
3. endpoint 位于 `ghost/core/core/server/api/endpoints/posts.js` 的 `add`：
   - `options: ['include','formats','source']`
   - `validation.options.source.values = ['html']`
   - `query(frame)` 直接执行 `models.Post.add(frame.data.posts[0], frame.options)`
   - 若新建内容状态为 `published`，设置 `X-Cache-Invalidate: /*`
4. 输入校验位于 `ghost/core/core/server/api/endpoints/utils/validators/input/posts.js`：
   - `jsonSchema.validate`
   - `validateVisibility(frame)`：对非常规可见性走一次 `models.Member.findPage({filter: visibility_filter})`
   - `validateSingleContentSource(frame)`：拒绝同时提交 `mobiledoc` 与 `lexical`
5. 输入序列化位于 `ghost/core/core/server/api/endpoints/utils/serializers/input/posts.js` 的 `add`：
   - `source=html` 时，读取 `posts[0].html`
   - 调用 `mobiledoc.htmlToMobiledocConverter(html)` 与 `lexical.htmlToLexicalConverter(html)`
   - `url.forPost(...)` 规范化 URL
   - 强制 `frame.data.posts[0].type = 'post'`
   - 规范化 `authors`、`tags`，把短格式转成长格式
   - 提取 `posts_meta`
   - `defaultFormat(frame)` 与 `defaultRelations(frame)` 影响回包
6. 持久化位于 `ghost/core/core/server/models/post.js` 的 `add`：
   - 在事务中调用 `ghostBookshelf.Model.add`
   - 完成后以 `findOne({status:'all', id})` 回读完整对象
7. 敏感操作点：
   - HTML 转编辑器数据
   - `posts/posts_meta/posts_tags/posts_authors/posts_products` 关系写入
   - `status` 为 `published` 时触发全站缓存失效

## 4. 漏洞列表

### 漏洞 1: HTML 源内容写入链可能形成存储型 XSS 或恶意内容注入
- 结论：待验证
- 漏洞等级：高
- 漏洞原理：
  `source=html` 时，接口会把用户提交的 `html` 直接转换为 `mobiledoc/lexical`，当前调用链未看到统一的 HTML 清洗逻辑。若后续 Admin UI、预览接口、邮件渲染器或主题层对这些内容存在不安全渲染，可能形成存储型 XSS。
- 漏洞触发数据流：
  `POST /ghost/api/admin/posts?source=html` -> `validators/input/posts.add` -> `serializers/input/posts.add(htmlToMobiledoc/htmlToLexical)` -> `models.Post.add` -> 数据库存储 -> 后续前台/后台渲染。
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/posts?source=html HTTP/1.1
Host: example.com
Authorization: Ghost <token>
Content-Type: application/json

{
  "posts": [
    {
      "title": "xss-probe",
      "status": "draft",
      "html": "<img src=x onerror=alert(1)>"
    }
  ]
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X POST \
  -H "Authorization: Ghost $TOKEN" \
  -H "Content-Type: application/json" \
  "https://example.com/ghost/api/admin/posts?source=html" \
  --data '{"posts":[{"title":"xss-probe","status":"draft","html":"<img src=x onerror=alert(1)>"}]}'
```
- 影响：
  一旦下游存在可执行渲染点，可导致后台 XSS、前台恶意内容注入、会话窃取或钓鱼。
- 利用前提：
  需要有效后台身份，且后续存在不安全渲染点。
- 现有防护：
  `source` 仅允许 `html`；拒绝同时提交 `mobiledoc` 和 `lexical`。
- 绕过/失败原因分析：
  仅凭新增接口不能证明终端执行，需配合预览/渲染链继续验证。

### 漏洞 2: Integration Token 泄露后可直接写入新文章并触发全站缓存失效
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  integration token 在 `tokenPermissionCheck` 中被允许执行 `posts -> POST`。如果请求中创建的是 `published` 文章，endpoint 还会设置 `X-Cache-Invalidate: /*`，使内容变更迅速影响全站访问路径。
- 漏洞触发数据流：
  `POST /ghost/api/admin/posts` -> `mw.authAdminApi` -> `tokenPermissionCheck(allowlisted posts POST)` -> `api.posts.add` -> `models.Post.add` -> 若 `status=published` 则 `frame.setHeader('X-Cache-Invalidate', '/*')`。
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/posts HTTP/1.1
Host: example.com
Authorization: Ghost <leaked-integration-token>
Content-Type: application/json

{
  "posts": [
    {
      "title": "malicious published post",
      "status": "published",
      "lexical": "{\"root\":{\"children\":[]}}"
    }
  ]
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X POST \
  -H "Authorization: Ghost $TOKEN" \
  -H "Content-Type: application/json" \
  "https://example.com/ghost/api/admin/posts" \
  --data '{"posts":[{"title":"malicious published post","status":"published","lexical":"{\"root\":{\"children\":[]}}"}]}'
```
- 影响：
  可快速发布恶意内容、污染首页与 feed，并通过缓存失效迅速生效。
- 利用前提：
  已获得有效 integration token。
- 现有防护：
  需要后台身份；模型权限层会继续审查危险属性。
- 绕过/失败原因分析：
  风险依赖 token 泄露，不是无认证漏洞。

## 5. 待验证点
- `models.Post.permissible` 对 `status/authors/visibility` 的角色限制需要继续跟踪，确认低权限后台用户是否能直接发布或代写作者。
- 需要继续审计邮件发送相关字段是否会在“新增 post”路径上引入额外业务逻辑风险。
- 应测试 `htmlToMobiledoc` / `htmlToLexical` 在极大 HTML 输入下的资源消耗表现。

## 6. 结论
该接口是典型高价值内容写入入口。当前最值得继续深挖的是 HTML 写入链的持久化渲染风险；从权限面看，integration token 一旦泄露即可新增并发布文章，影响面直接到站点内容层。
