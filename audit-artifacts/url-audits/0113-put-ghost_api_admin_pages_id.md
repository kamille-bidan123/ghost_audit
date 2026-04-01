# 接口审计报告

## 1. 审计入口
- 审计函数：`api.pages.edit`
- 路由/URL：`PUT /ghost/api/admin/pages/:id`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js` -> `ghost/core/core/server/api/endpoints/pages.js`
- 认证要求：`mw.authAdminApi`；权限声明为 `permissions: {docName: 'posts', unsafeAttrs: ['status','authors','visibility']}`。

## 2. 外部输入列表
| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
| --- | --- | --- | --- | --- | --- |
| 路径参数 | `id` | URL `/pages/:id` | 字符串 | 是 | 写入目标对象 |
| 查询参数 | `include` | Querystring | 字符串 | 是 | 影响回包关联 |
| 查询参数 | `formats` | Querystring | 字符串 | 是 | 允许 `models.Post.allowedFormats` |
| 查询参数 | `source` | Querystring | 字符串 | 是 | 仅允许 `html` |
| 查询参数 | `force_rerender` | Querystring | 布尔/字符串 | 是 | 影响后续渲染 |
| 查询参数 | `save_revision` | Querystring | 布尔/字符串 | 是 | 影响版本保存 |
| 查询参数 | `convert_to_lexical` | Querystring | 布尔/字符串 | 是 | 影响正文转换 |
| Body | `pages[0].*` | JSON Body | 对象 | 是 | 可包含 `title/html/lexical/mobiledoc/custom_excerpt/codeinjection_* /tags/authors/posts_meta` 等 |
| 认证凭据 | Session / Admin Token / Integration Token | Header/Cookie | Cookie / `Authorization` | 是 | integration token 允许 `pages -> PUT` |

## 3. 数据流分析
1. 路由定义：`ghost/core/core/server/web/api/endpoints/admin/routes.js`
   `router.put('/pages/:id', mw.authAdminApi, http(api.pages.edit));`
2. 鉴权链与读取接口相同：`authenticateAdminApi` -> `authorizeAdminApi` -> `tokenPermissionCheck`。`tokenPermissionCheck` 对 integration token 放行 `pages -> PUT`。
3. endpoint 位于 `ghost/core/core/server/api/endpoints/pages.js` 的 `edit`：
   - `options` 允许 `include,id,formats,source,force_rerender,save_revision,convert_to_lexical`
   - `validation` 要求 `id` 必填，`source` 只能为 `html`
   - `query(frame)` 直接调用 `models.Post.edit(frame.data.pages[0], frame.options)`，之后根据 `postsService.handleCacheInvalidation(model)` 设置 `X-Cache-Invalidate`
4. 输入校验位于 `ghost/core/core/server/api/endpoints/utils/validators/input/pages.js`：
   - `jsonSchema.validate`
   - `validateVisibility(frame)`：若 `visibility` 不是固定枚举，则尝试以 `visibility_filter` 运行一次 `models.Member.findPage({filter, limit:1})` 验证
   - `validateSingleContentSource(frame)`：拒绝同时提供 `mobiledoc` 与 `lexical`
5. 输入序列化位于 `ghost/core/core/server/api/endpoints/utils/serializers/input/pages.js` 的 `edit`：
   - 复用 `add(...)`
   - 当 `source=html` 且存在 `pages[0].html` 时，调用 `mobiledoc.htmlToMobiledocConverter(html)` 与 `lexical.htmlToLexicalConverter(html)` 把 HTML 转为编辑器格式
   - `url.forPost(...)` 规范化 URL 相关属性
   - 规范化 `authors`、`tags`、`posts_meta`
   - 强制附加 `status:[draft,published,scheduled]` 与 `type:page` 过滤，防止把普通 post 当 page 更新
6. 数据落库位于 `ghost/core/core/server/models/post.js` 的 `Post.edit`：
   - 用 `id` + `options.filter(type:page/status...)` 获取目标模型
   - 在事务中执行 `ghostBookshelf.Model.edit`
   - 完成后再次 `findOne({status:'all', id})` 回读对象
7. `Post.parse` 会把多种富文本/URL 字段转为绝对 URL，回包给调用方。
8. 敏感操作点：
   - HTML 到 `mobiledoc/lexical` 的转换
   - `posts/posts_meta/posts_tags/posts_authors` 相关关系写入
   - 页面发布状态变化时触发缓存失效头

## 4. 漏洞列表

### 漏洞 1: HTML 源写入链可能形成持久化内容注入，进而触发后台或前台 XSS
- 结论：待验证
- 漏洞等级：高
- 漏洞原理：
  当请求携带 `?source=html` 时，接口会把 `pages[0].html` 直接送入 `htmlToMobiledocConverter` 和 `htmlToLexicalConverter`。当前调用链中未见对 `html`、`custom_excerpt`、`codeinjection_head`、`codeinjection_foot` 等字段做统一 HTML 清洗。若后续 Admin UI、预览接口或主题层存在不安全渲染，即可形成存储型 XSS。
- 漏洞触发数据流：
  `PUT /ghost/api/admin/pages/:id?source=html` -> `validators/input/pages.edit` -> `serializers/input/pages.edit(add)` -> `htmlToMobiledocConverter/htmlToLexicalConverter` -> `models.Post.edit` -> 数据持久化 -> 后续页面预览/Admin UI 渲染。
- 漏洞触发 URL 参数构造：
```http
PUT /ghost/api/admin/pages/662f0e0d4b0f4e0012ab3456?source=html HTTP/1.1
Host: example.com
Authorization: Ghost <token>
Content-Type: application/json

{
  "pages": [
    {
      "title": "audit-test",
      "html": "<img src=x onerror=alert(1)>"
    }
  ]
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X PUT \
  -H "Authorization: Ghost $TOKEN" \
  -H "Content-Type: application/json" \
  "https://example.com/ghost/api/admin/pages/$PAGE_ID?source=html" \
  --data '{"pages":[{"title":"audit-test","html":"<img src=x onerror=alert(1)>"}]}'
```
- 影响：
  一旦下游存在不安全渲染点，可导致后台 XSS、前台模板污染、管理员会话窃取。
- 利用前提：
  需要有效后台身份；还需要后续存在可执行渲染点。
- 现有防护：
  限制 `source` 只能为 `html`；拒绝同时提交 `mobiledoc` 和 `lexical`。
- 绕过/失败原因分析：
  仅凭该写入链不能证明最终可执行，必须结合预览页、Admin React/Ember 组件或主题输出点继续验证。

### 漏洞 2: Integration Token 泄露后可直接篡改页面内容
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  `tokenPermissionCheck` 明确允许 integration token 执行 `pages -> PUT`。该接口允许修改正文、作者、标签、可见性、元信息等高价值内容，一旦 token 泄露，攻击者可以静默篡改页面。
- 漏洞触发数据流：
  `PUT /ghost/api/admin/pages/:id` -> `mw.authAdminApi` -> `tokenPermissionCheck(allowlisted pages PUT)` -> `api.pages.edit` -> `models.Post.edit`.
- 漏洞触发 URL 参数构造：
```http
PUT /ghost/api/admin/pages/662f0e0d4b0f4e0012ab3456 HTTP/1.1
Host: example.com
Authorization: Ghost <leaked-integration-token>
Content-Type: application/json

{"pages":[{"title":"replaced title","custom_excerpt":"changed by token"}]}
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X PUT \
  -H "Authorization: Ghost $TOKEN" \
  -H "Content-Type: application/json" \
  "https://example.com/ghost/api/admin/pages/$PAGE_ID" \
  --data '{"pages":[{"title":"replaced title","custom_excerpt":"changed by token"}]}'
```
- 影响：
  页面内容被篡改，可能被用于投毒 SEO、挂载恶意跳转、插入钓鱼文案。
- 利用前提：
  已获得有效 integration token 或其他 Admin 凭据。
- 现有防护：
  有认证和对象权限；更新目标仍受 `type:page` 过滤约束。
- 绕过/失败原因分析：
  该风险依赖 token 泄露，不是未授权写入。

## 5. 待验证点
- `codeinjection_head/codeinjection_foot/custom_template` 在后续主题渲染链中的实际执行方式需要继续跟踪。
- 应继续审计 `models.Post.permissible` 对 `authors/status/visibility` 的细粒度角色限制，确认 Contributor/Author 是否会被正确阻止。
- `force_rerender`、`save_revision`、`convert_to_lexical` 的副作用尚未继续下钻，需结合模型 hooks 和 revision 逻辑确认是否能被滥用做资源消耗攻击。

## 6. 结论
该接口在“只更新 page，不更新 post”这一点上有明确过滤，但它是高价值写入面。最重要的安全关注点是 HTML 源内容进入数据库后的持久化渲染风险，以及 integration token 泄露后可直接篡改页面内容。
