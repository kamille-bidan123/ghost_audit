# 接口审计报告

## 1. 审计入口
- 审计函数：`api.authorsPublic.browse`
- 路由/URL：`GET /ghost/api/content/authors`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):24
  - [authors-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/authors-public.js):20
- 认证要求：`mw.authenticatePublic`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 查询参数 | `key` | Query string | content api secret | 是 | Content API key |
| 查询参数 | `include/filter/fields/limit/order/page` | Query string | mixed | 是 | 浏览与筛选参数 |
| 请求头 | `Origin` | Header | URL | 是 | content API 允许 CORS |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):24 注册：`router.get('/authors', mw.authenticatePublic, http(api.authorsPublic.browse));`
2. `mw.authenticatePublic` 在 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/middleware.js):15：
   - `shared.middleware.brute.contentApiKey`
   - `auth.authenticate.authenticateContentApi`
   - `auth.authorize.authorizeContentApi`
   - `cors()`
3. `authenticateContentApiKey()` 在 [content.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/auth/api-key/content.js):11：
   - 从 `req.query.key` 读取 key
   - 查 `ApiKey(secret=key)`
   - 校验类型必须为 `content`
   - 把 key 挂到 `req.api_key`
4. endpoint 在 [authors-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/authors-public.js):20：
   - 允许 `include=count.posts`
   - 使用 `rejectPrivateFieldsTransformer` 过滤 password/email 查询条件
   - 调用 `models.Author.findPage(options)`
5. 因为 key 通过 query string 传递，浏览器历史、日志、Referrer 和监控系统都可能记录该凭据。

## 4. 漏洞列表

### 漏洞 1: Content API key 通过 `?key=` 传递，存在明显泄露面
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  Content API 使用 URL 查询参数传递 key，而不是 Header。该设计会把 key 暴露给访问日志、浏览器历史、代理、监控和潜在 Referrer 泄露链路。
- 漏洞触发数据流：
  `GET /ghost/api/content/authors?key=...`
  -> `authenticateContentApiKey(req.query.key)`
  -> `models.ApiKey.findOne({secret:key})`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/authors?key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/authors?key=CONTENT_KEY'
```
- 影响：
  一旦日志或 URL 被泄露，攻击者即可复用 content key 拉取全部公开内容数据。
- 利用前提：
  key 已被发放或可从前端源码、日志等处获得。
- 现有防护：
  有 contentApiKey brute-force 中间件。
- 绕过/失败原因分析：
  暴力破解防护不能缓解合法 key 的被动泄露。

### 漏洞 2: authors 列表接口可公开枚举作者资产与文章数量
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  拿到 content key 后，调用方可枚举作者列表，并通过 `include=count.posts` 获取每位作者的内容规模。这对站点人员画像和内容结构侦察有价值。
- 漏洞触发数据流：
  `GET /ghost/api/content/authors?include=count.posts&key=...`
  -> `api.authorsPublic.browse`
  -> `models.Author.findPage(options)`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/authors?include=count.posts&key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/authors?include=count.posts&key=CONTENT_KEY'
```
- 影响：
  可枚举站点作者及其内容活跃度。
- 利用前提：
  需要有效 content key。
- 现有防护：
  查询 transformer 会阻断 password/email 相关 filter。
- 绕过/失败原因分析：
  即便屏蔽了部分私有字段，公开作者资产本身仍可被枚举。

## 5. 待验证点
- 公开 Author DTO 是否仍含其它敏感简介/社媒字段。

## 6. 结论
该接口的核心风险是 `?key=` 凭据泄露面，以及作者列表与文章规模的公开枚举能力。
