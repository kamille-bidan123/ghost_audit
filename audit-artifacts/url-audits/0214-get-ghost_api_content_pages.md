# 接口审计报告

## 1. 审计入口
- 审计函数：`api.pagesPublic.browse`
- 路由/URL：`GET /ghost/api/content/pages`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):19
  - [pages-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/pages-public.js):15
- 认证要求：`mw.authenticatePublic`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 查询参数 | `key` | Query string | content api secret | 是 | URL 传参 |
| 查询参数 | `include/filter/fields/formats/absolute_urls/page/limit/order` | Query string | mixed | 是 | 页面浏览参数 |
| 请求头 | `Origin` | Header | URL | 是 | CORS 允许 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):19 注册：`router.get('/pages', mw.authenticatePublic, http(api.pagesPublic.browse));`
2. 认证通过 `req.query.key`，并在 middleware 中启用 `cors()`。
3. endpoint 在 [pages-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/pages-public.js):15：
   - 允许 `include=tags,authors,tiers`
   - 允许 `formats` 为 Post allowedFormats
   - 使用 `rejectPrivateFieldsTransformer`
   - 调用 `models.Post.findPage(options)`
4. 拿到 content key 的调用方可批量读取页面内容、格式和关联数据。

## 4. 漏洞列表

### 漏洞 1: content key 泄露后可批量导出页面内容
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  `GET /content/pages` 支持内容格式、关联关系和分页浏览。由于 key 通过 URL 传递，一旦被泄露，攻击者即可批量导出公开页面内容。
- 漏洞触发数据流：
  `GET /ghost/api/content/pages?key=...`
  -> `authenticateContentApiKey`
  -> `api.pagesPublic.browse`
  -> `models.Post.findPage(options)`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/pages?limit=all&key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/pages?limit=all&key=CONTENT_KEY'
```
- 影响：
  可批量镜像页面内容及其元数据。
- 利用前提：
  需要有效 content key。
- 现有防护：
  `authors.password/email` 相关 filter 被过滤。
- 绕过/失败原因分析：
  过滤私有查询条件不影响公开内容导出。

### 漏洞 2: `formats` 与 `include` 允许扩大响应体，提升数据外泄效率
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  调用方可通过 `formats` 和 `include` 同时获取富文本内容与关联对象，提升单请求数据密度，也放大序列化和带宽成本。
- 漏洞触发数据流：
  `formats/include`
  -> `api.pagesPublic.browse`
  -> `models.Post.findPage(options)`
  -> large response
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/pages?include=tags,authors,tiers&formats=html,plaintext&key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/pages?include=tags,authors,tiers&formats=html,plaintext&key=CONTENT_KEY'
```
- 影响：
  提高批量内容导出的效率，并增加接口响应成本。
- 利用前提：
  需要有效 content key。
- 现有防护：
  include/formats 有白名单。
- 绕过/失败原因分析：
  白名单只限定种类，不限制组合规模。

## 5. 待验证点
- browse 是否默认只返回公开可见页面，及其 limit 的真实上限。

## 6. 结论
该接口的主要风险是 key 泄露后可高效批量导出页面内容和关联元数据。
