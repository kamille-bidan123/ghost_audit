# 接口审计报告

## 1. 审计入口
- 审计函数：`api.postsPublic.browse`
- 路由/URL：`GET /ghost/api/content/posts`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):14
  - [posts-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/posts-public.js):58
- 认证要求：`mw.authenticatePublic`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 查询参数 | `key` | Query string | content api secret | 是 | URL 传参 |
| 查询参数 | `include/filter/fields/formats/limit/order/page/absolute_urls/collection` | Query string | mixed | 是 | 帖子浏览参数 |
| 请求头 | `Origin` | Header | URL | 是 | CORS 允许浏览器访问 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):14 注册：`router.get('/posts', mw.authenticatePublic, http(api.postsPublic.browse));`
2. content middleware：
   - 对 key 做暴力破解限制
   - 从 `req.query.key` 认证 content key
   - 启用 `cors()`
3. endpoint 在 [posts-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/posts-public.js):58：
   - 允许 `include=tags,authors,tiers,sentiment`
   - 允许 `formats`
   - 允许 `filter/order/page/limit/collection`
   - 使用 `rejectPrivateFieldsTransformer` 屏蔽 `authors.password/email` 相关查询条件
   - 调用 `postsService.browsePosts(options)`
4. 该接口是 content API 中最重要的公开内容枚举面之一。

## 4. 漏洞列表

### 漏洞 1: `?key=` 泄露后可批量镜像全部公开文章内容
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  帖子列表接口支持分页、过滤、格式和关联对象读取。只要 content key 泄露，攻击者即可高效批量导出全部公开文章。
- 漏洞触发数据流：
  `GET /ghost/api/content/posts?key=...`
  -> `authenticateContentApiKey`
  -> `api.postsPublic.browse`
  -> `postsService.browsePosts(options)`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/posts?limit=all&key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/posts?limit=all&key=CONTENT_KEY'
```
- 影响：
  可批量导出公开文章及其元数据。
- 利用前提：
  需要有效 content key。
- 现有防护：
  暴力破解限制；私有 author 查询条件会被过滤。
- 绕过/失败原因分析：
  一旦 key 合法，公开内容可被完整枚举。

### 漏洞 2: `filter/formats/include` 组合提升内容枚举和响应成本
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  调用方可组合 `filter`、`formats`、`include` 获取高密度响应，同时增加内容服务的序列化成本和带宽消耗。
- 漏洞触发数据流：
  `filter/formats/include`
  -> `api.postsPublic.browse`
  -> `postsService.browsePosts(options)`
  -> large response
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/posts?include=tags,authors,tiers&formats=html,plaintext&limit=100&key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/posts?include=tags,authors,tiers&formats=html,plaintext&limit=100&key=CONTENT_KEY'
```
- 影响：
  提高批量镜像效率，也增加查询与响应成本。
- 利用前提：
  需要有效 content key。
- 现有防护：
  include/formats 有白名单。
- 绕过/失败原因分析：
  白名单不控制组合规模。

## 5. 待验证点
- `limit=all` 与 `collection` 在当前版本的真实行为和上限。

## 6. 结论
这是 content API 中最核心的公开枚举接口。主要风险是 key 泄露后可批量导出文章，以及多参数组合放大响应成本。
