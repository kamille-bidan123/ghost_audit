# 接口审计报告

## 1. 审计入口
- 审计函数：`api.authorsPublic.read`
- 路由/URL：`GET /ghost/api/content/authors/:id`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):25
  - [authors-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/authors-public.js):48
- 认证要求：`mw.authenticatePublic`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | URL Path | author id | 是 | 目标作者 |
| 查询参数 | `key` | Query string | content api secret | 是 | 通过 URL 传递 |
| 查询参数 | `include/filter/fields` | Query string | mixed | 是 | 扩展读取 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):25 注册：`router.get('/authors/:id', mw.authenticatePublic, http(api.authorsPublic.read));`
2. content key 认证逻辑与 `authors browse` 相同，依赖 `req.query.key`。
3. endpoint 在 [authors-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/authors-public.js):48：
   - 支持按 `id/slug/email/role` 读取
   - 用 `rejectPrivateFieldsTransformer` 过滤 password/email 相关查询条件
   - 调用 `models.Author.findOne(frame.data, options)`
4. 该接口支持针对单个作者的精细化读取与字段过滤。

## 4. 漏洞列表

### 漏洞 1: `?key=` 认证方式带来 content key 被动泄露风险
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  与其他 content API 一样，该接口通过查询参数接收 key。对单作者详情这种常被前端调用的接口，URL 中携带的 key 尤其容易进入浏览器、日志和第三方监控。
- 漏洞触发数据流：
  `GET /ghost/api/content/authors/:id?key=...`
  -> `authenticateContentApiKey(req.query.key)`
  -> `req.api_key = apiKey`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/authors/64f0author?key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/authors/64f0author?key=CONTENT_KEY'
```
- 影响：
  泄露的 content key 可被复用于所有 content API 读取操作。
- 利用前提：
  key 可从日志、前端源码或历史 URL 中获得。
- 现有防护：
  brute-force limit。
- 绕过/失败原因分析：
  不是猜解问题，而是传递介质问题。

### 漏洞 2: 单作者详情接口有助于人员画像与内容资产关联
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  拿到 key 后，攻击者可逐个拉取作者详情，结合公开 profile 信息和 `include=count.posts` 形成站点人员画像。
- 漏洞触发数据流：
  `GET /ghost/api/content/authors/:id?include=count.posts&key=...`
  -> `api.authorsPublic.read`
  -> `models.Author.findOne`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/authors/64f0author?include=count.posts&key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/authors/64f0author?include=count.posts&key=CONTENT_KEY'
```
- 影响：
  可强化对作者身份和内容活跃度的侦察。
- 利用前提：
  需要有效 content key。
- 现有防护：
  私有 password/email 查询条件被过滤。
- 绕过/失败原因分析：
  公开资料仍然足以完成外部画像。

## 5. 待验证点
- `email/role` 是否真能作为 public read 的可用 selector，还是会被模型层再限制。

## 6. 结论
该接口风险仍集中在 `?key=` 泄露与单作者画像枚举。
