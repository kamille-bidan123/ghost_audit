# 接口审计报告

## 1. 审计入口
- 审计函数：`api.searchIndexPublic.fetchAuthors`
- 路由/URL：`GET /ghost/api/content/search-index/authors`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):49
  - [search-index-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/search-index-public.js):24
- 认证要求：`mw.authenticatePublic`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 查询参数 | `key` | Query string | content api secret | 是 | URL 传参 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):49 注册：`router.get('/search-index/authors', mw.authenticatePublic, http(api.searchIndexPublic.fetchAuthors));`
2. endpoint 在 [search-index-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/search-index-public.js):24：
   - 固定 `limit: '10000'`
   - 固定 `order: 'updated_at DESC'`
   - 固定 `columns: ['id','slug','name','url','profile_image']`
   - 调用 `models.Author.findPage(options)`
3. 输出 serializer 在 [output/search-index.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/output/search-index.js):85 组装 `{authors:[...]}`。

## 4. 漏洞列表

### 漏洞 1: search-index authors 接口允许一次性导出最多 10000 个作者条目
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  该接口不是常规分页 browse，而是为搜索索引准备的大批量导出接口，固定 `limit=10000`。拿到 content key 后，攻击者可以一次性抓取大量作者索引数据。
- 漏洞触发数据流：
  `GET /ghost/api/content/search-index/authors?key=...`
  -> `api.searchIndexPublic.fetchAuthors`
  -> `models.Author.findPage({limit:'10000', columns:[...]})`
  -> serializer `{authors:[...]}`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/search-index/authors?key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/search-index/authors?key=CONTENT_KEY'
```
- 影响：
  可一次性导出作者搜索索引，显著降低枚举成本。
- 利用前提：
  需要有效 content key。
- 现有防护：
  返回字段已限制为索引需要的少量列。
- 绕过/失败原因分析：
  即便字段较少，批量导出能力本身就是核心风险。

### 漏洞 2: `?key=` 仍是主要凭据泄露面
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  大批量索引接口同样依赖 URL 里的 key，因此一旦 key 泄露，攻击者可立即进行高效率数据抓取。
- 漏洞触发数据流：
  URL `key`
  -> `authenticateContentApiKey`
  -> search-index fetch
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/search-index/authors?key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/search-index/authors?key=CONTENT_KEY'
```
- 影响：
  key 泄露后，search-index 成为高吞吐数据导出入口。
- 利用前提：
  key 泄露。
- 现有防护：
  brute-force limit。
- 绕过/失败原因分析：
  风险在于 key 传递介质与固定大 limit。

## 5. 待验证点
- 真实返回量是否受 `findPage` 默认分页上限影响，还是固定 10000 真可达。

## 6. 结论
该接口是高效率作者索引导出面，重点风险在固定大 limit 和 `?key=` 泄露。
