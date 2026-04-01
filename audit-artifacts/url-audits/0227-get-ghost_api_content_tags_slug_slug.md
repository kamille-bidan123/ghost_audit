# 接口审计报告

## 1. 审计入口
- 审计函数：`api.tagsPublic.read`
- 路由/URL：`GET /ghost/api/content/tags/slug/:slug`
- 文件位置：`ghost/core/core/server/web/api/endpoints/content/routes.js` -> `ghost/core/core/server/api/endpoints/tags-public.js`
- 认证要求：`mw.authenticatePublic`。需要 `?key=<content_api_key>` 或 `Authorization: GhostMembers <jwt>` 成员令牌；若两者都没有，`authorizeContentApi` 会拒绝请求。

## 2. 外部输入列表
| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
| --- | --- | --- | --- | --- | --- |
| 路径参数 | `slug` | URL `/tags/slug/:slug` | 字符串 | 是 | 进入 `frame.data.slug` |
| 查询参数 | `key` | Querystring | Content API secret | 是 | `authenticateContentApiKey` 直接从 query 读取 |
| 查询参数 | `include` | Querystring | 字符串 | 是 | 仅允许 `count.posts` |
| 查询参数 | `filter` | Querystring | NQL 字符串 | 是 | 允许附加过滤 |
| 查询参数 | `fields` | Querystring | 字符串 | 是 | 影响输出列 |
| 查询参数 | `debug` | Querystring | 布尔/字符串 | 是 | 调试参数 |
| Header | `Authorization` | Header | `GhostMembers <jwt>` | 是 | 可用成员 JWT 替代 content key |

## 3. 数据流分析
1. 父 API 应用位于 `ghost/core/core/server/web/api/app.js`：
   - `APIVersionCompatibilityService.contentVersion`
   - `middleware.maxLimitCap`
   - `apiApp.lazyUse('/content/', require('./endpoints/content/app'))`
2. Content API 应用位于 `ghost/core/core/server/web/api/endpoints/content/app.js`：
   - `bodyParser.json`
   - `express-query-boolean`
   - `cacheControl('public', {maxAge: config.get('caching:contentAPI:maxAge')})`
   - 然后挂载 `routes()`
3. 路由定义位于 `ghost/core/core/server/web/api/endpoints/content/routes.js`：
   `router.get('/tags/slug/:slug', mw.authenticatePublic, http(api.tagsPublic.read));`
4. `mw.authenticatePublic` 位于 `ghost/core/core/server/web/api/endpoints/content/middleware.js`：
   `shared.middleware.brute.contentApiKey` -> `auth.authenticate.authenticateContentApi` -> `auth.authorize.authorizeContentApi` -> `cors()` -> `adminSSLAndHostRedirect` -> `prettyUrls`
5. `authenticateContentApi` 位于 `ghost/core/core/server/services/auth/authenticate.js`：
   - `apiKeyAuth.content.authenticateContentApiKey`
   - `members.authenticateMembersToken`
6. `authenticateContentApiKey` 位于 `ghost/core/core/server/services/auth/api-key/content.js`：
   - 直接从 `req.query.key` 读取 key
   - 查 `models.ApiKey.findOne({secret: key}, {withRelated:['integration']})`
   - 限制 `apiKey.type === 'content'`
   - 验证成功后写入 `req.api_key`
7. endpoint 位于 `ghost/core/core/server/api/endpoints/tags-public.js` 的 `read`：
   - `options: ['include','filter','fields','debug']`
   - `data: ['id','slug','visibility']`
   - `permissions: true`
   - `query(frame)` 调用 `models.TagPublic.findOne(frame.data, frame.options)`
8. `TagPublic` 模型位于 `ghost/core/core/server/models/tag-public.js`：
   - 继承 `Tag`
   - 附加 `shouldHavePosts` 条件，要求 tag 与 `posts_tags` 有关联
9. `Tag` 模型位于 `ghost/core/core/server/models/tag.js`：
   - `parse()` 会把 `feature_image/og_image/twitter_image/codeinjection_* /canonical_url` 转为绝对 URL
   - `countRelations().posts` 在 `context.public` 下只统计 `type='post' and status='published'`
10. 输出敏感点：
   - Tag 基本信息和 SEO/codeinjection 相关字段
   - 若 `include=count.posts`，返回公开已发布 post 计数
   - Content API 响应允许公共缓存

## 4. 漏洞列表

### 漏洞 1: Content API key 放在 URL 查询参数中，存在日志/Referrer/缓存泄露风险
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  Content API 认证逻辑 `authenticateContentApiKey` 只从 `req.query.key` 读取密钥。把长期凭据放在 URL 中，天然更容易泄露到访问日志、浏览器历史、代理层监控和外部 Referrer 生态。
- 漏洞触发数据流：
  `GET /ghost/api/content/tags/slug/:slug?key=...` -> `authenticateContentApiKey(req.query.key)` -> `req.api_key` -> `api.tagsPublic.read`。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/tags/slug/security?key=0123456789abcdef HTTP/1.1
Host: example.com
Accept: application/json
```
- 漏洞利用脚本或命令行：
```bash
curl -i \
  "https://example.com/ghost/api/content/tags/slug/security?key=$CONTENT_KEY"
```
- 影响：
  泄露 content API key 后，攻击者可持续访问公开内容接口并批量抓取站点内容元数据。
- 利用前提：
  需要 key 泄露到日志、历史记录或第三方系统。
- 现有防护：
  `shared.middleware.brute.contentApiKey` 做密钥爆破节流；`apiKey.type` 会校验为 `content`。
- 绕过/失败原因分析：
  不是服务端认证绕过，而是认证载体本身的泄露面偏大。

### 漏洞 2: 公开内容接口会返回 tag 级 SEO 与代码注入字段，扩大主题层内容暴露面
- 结论：可能存在
- 漏洞等级：低
- 漏洞原理：
  `Tag.parse()` 会把 `codeinjection_head`、`codeinjection_foot`、SEO 图片和 canonical URL 等字段转为可直接消费的绝对 URL/HTML 字段。若 `fields` 未显式收缩，这些内容可能通过 Content API 暴露给使用 content key 的第三方前端。
- 漏洞触发数据流：
  `GET /ghost/api/content/tags/slug/:slug` -> `api.tagsPublic.read` -> `models.TagPublic.findOne` -> `Tag.parse()` -> 回包。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/tags/slug/security?key=0123456789abcdef&fields=name,slug,codeinjection_head,codeinjection_foot HTTP/1.1
Host: example.com
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  "https://example.com/ghost/api/content/tags/slug/security?key=$CONTENT_KEY&fields=name,slug,codeinjection_head,codeinjection_foot"
```
- 影响：
  扩大主题/前端集成可见的 tag 配置面，利于内容镜像与前端攻击面情报收集。
- 利用前提：
  需要有效 content key 或成员令牌。
- 现有防护：
  `include` 只 allowlist `count.posts`；`TagPublic` 需要关联到至少一篇文章。
- 绕过/失败原因分析：
  当前证据不足以证明字段一定默认暴露，需结合输出序列化进一步验证。

## 5. 待验证点
- 建议继续验证 `fields` 对 tag 输出字段的精确限制，确认 codeinjection 字段是否可显式请求。
- 需要运行态确认成员 JWT 是否可访问与 content key 相同的数据面。

## 6. 结论
该接口的主要风险不在注入，而在 Content API 凭据通过 `?key=` 传输，以及公开内容接口可能暴露较宽的 tag 元数据。服务端已有一定节流，但公开缓存和 query-param key 使泄露后果更显著。
