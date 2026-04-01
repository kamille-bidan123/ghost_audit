# 接口审计报告

## 1. 审计入口
- 审计函数：`api.posts.copy`
- 路由/URL：`POST /ghost/api/admin/posts/:id/copy`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js`
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Path | `id` | `frame.options.id` | post id | 是 | 被复制的文章 ID |
| Query | `formats` | `frame.options.formats` | 格式列表 | 是 | 影响读取/返回格式 |
| Header | `Authorization` / Cookie | Header | token/session | 是 | 后台认证 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/api/endpoints/admin/routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):39 注册为 `POST /ghost/api/admin/posts/:id/copy`。
2. endpoint 位于 [ghost/core/core/server/api/endpoints/posts.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/posts.js):310 的 `copy`：
   - `permissions: {method:'add'}`
   - 调用 `postsService.copyPost(frame)`
3. `copyPost()` 位于 [ghost/core/core/server/services/posts/posts-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/posts/posts-service.js):450：
   - 先 `findOne({id,status:'all'})`
   - 从旧 post 中 pick 大量内容字段：`title/mobiledoc/lexical/html/plaintext/feature_image/featured/type/locale/visibility/email_recipient_filter/custom_excerpt/codeinjection_* /custom_template`
   - 新标题加 ` (Copy)`，状态强制 `draft`
   - 复制作者、标签、posts_meta、tiers
   - 最终 `models.Post.add(newPostData, frame.options)`
4. 复制接口不会继承 `newsletter_id`，但会复制可见性、模板和代码注入字段。

## 4. 漏洞列表

### 漏洞 1: 复制接口会完整复制 `codeinjection_*`、`custom_template` 等高风险渲染字段，放大恶意内容持久化能力
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  `copyPost()` 不只是复制正文，还会复制 `codeinjection_head`、`codeinjection_foot`、`custom_template`、SEO 元数据和 tier 访问控制等高风险字段。对于已被植入恶意脚本或危险模板的文章，这个接口会把风险内容快速扩散成新的持久化草稿。
- 漏洞触发数据流：
  `POST /ghost/api/admin/posts/:id/copy`
  -> `api.posts.copy`
  -> `postsService.copyPost`
  -> `pick(existingPost.attributes, ['html','codeinjection_*','custom_template',...])`
  -> `models.Post.add(newPostData)`
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/posts/POST_ID/copy HTTP/1.1
Host: target
Authorization: Ghost ADMIN_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/ghost/api/admin/posts/POST_ID/copy' \
  -X POST \
  -H 'Authorization: Ghost REDACTED'
```
- 影响：
  可快速复制恶意内容、危险模板与前端注入代码，扩大持久化影响面。
- 利用前提：
  需要后台权限，且原始文章已含有恶意/危险字段。
- 现有防护：
  复制结果强制为 `draft`，不会直接发布。

## 5. 待验证点
- `findOne({id,status:'all'})` 对软删除或特殊状态文章的复制边界。
- integration token 是否具备 `posts.add` 权限从而能调用复制接口。
- 复制后的 post 是否会自动生成新的 preview URL、是否保留原有 internal metadata。

## 6. 结论
该接口本身不是独立高危入口，但它会放大已有恶意文章内容的持久化与扩散能力。对被攻陷后台而言，这是很实用的横向复制工具。
