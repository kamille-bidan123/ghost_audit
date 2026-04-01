# 接口审计报告

## 1. 审计入口
- 审计函数：`api.newslettersPublic.browse`
- 路由/URL：`GET /ghost/api/content/newsletters`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):37
  - [newsletters-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/newsletters-public.js):4
- 认证要求：`mw.authenticatePublic`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 查询参数 | `key` | Query string | content api secret | 是 | URL 中传递 |
| 查询参数 | `filter/fields/limit/order/page` | Query string | mixed | 是 | browse 参数 |
| 请求头 | `Origin` | Header | URL | 是 | CORS 允许浏览器读取 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):37 注册：`router.get('/newsletters', mw.authenticatePublic, http(api.newslettersPublic.browse));`
2. 认证依赖 `req.query.key`，且 content middleware 会启用 `cors()`。
3. endpoint 在 [newsletters-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/newsletters-public.js):4：
   - 直接调用 `models.Newsletter.findPage(frame.options)`
4. 该接口公开 newsletter 列表给持有 content key 的调用方。

## 4. 漏洞列表

### 漏洞 1: `?key=` 认证导致 newsletter 公开接口存在 key 泄露面
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  Content key 通过 URL 传递，newsletter 列表接口常被前端直接访问，导致 key 容易进入浏览器地址、日志和监控系统。
- 漏洞触发数据流：
  `GET /ghost/api/content/newsletters?key=...`
  -> `authenticateContentApiKey`
  -> `models.ApiKey.findOne({secret:key})`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/newsletters?key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/newsletters?key=CONTENT_KEY'
```
- 影响：
  泄露的 key 可用于读取全部 content API 公开对象。
- 利用前提：
  key 被暴露或前端内嵌。
- 现有防护：
  brute-force limit。
- 绕过/失败原因分析：
  URL 传参本身是主要风险。

### 漏洞 2: newsletter 列表可公开枚举站点邮件资产
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  拿到 content key 后，调用方可以直接遍历 newsletters，了解站点的邮件资产和潜在分发结构。
- 漏洞触发数据流：
  `GET /ghost/api/content/newsletters?key=...`
  -> `api.newslettersPublic.browse`
  -> `models.Newsletter.findPage(options)`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/newsletters?limit=all&key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/newsletters?limit=all&key=CONTENT_KEY'
```
- 影响：
  暴露站点邮件列表资产，辅助后续内容和邮件攻击。
- 利用前提：
  需要有效 content key。
- 现有防护：
  无额外最小化返回策略信息。
- 绕过/失败原因分析：
  content key 一旦泄露，枚举成本很低。

## 5. 待验证点
- public newsletter DTO 返回的字段集合。

## 6. 结论
该接口的主要风险是 key 泄露面和 newsletter 资产枚举。
