# 接口审计报告

## 1. 审计入口
- 审计函数：`api.searchIndexPublic.fetchTags`
- 路由/URL：`GET /ghost/api/content/search-index/tags`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):50
  - [search-index-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/search-index-public.js):39
- 认证要求：`mw.authenticatePublic`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 查询参数 | `key` | Query string | content api secret | 是 | URL 传参 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):50 注册：`router.get('/search-index/tags', mw.authenticatePublic, http(api.searchIndexPublic.fetchTags));`
2. endpoint 在 [search-index-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/search-index-public.js):39：
   - 固定 `limit:'10000'`
   - 固定 `order:'updated_at DESC'`
   - 固定 `columns:['id','slug','name','url']`
   - 固定 `filter:'visibility:public'`
   - 调用 `models.Tag.findPage(options)`
3. 输出 serializer 在 [output/search-index.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/output/search-index.js):60 返回 `{tags:[...]}`。

## 4. 漏洞列表

### 漏洞 1: search-index tags 接口支持大规模公开标签索引枚举
- 结论：存在
- 漏洞等级：中高
- 漏洞原理：
  固定 `limit=10000` 的标签索引接口让攻击者可以一次性导出站点全部公开标签，对内容分类和主题结构做快速枚举。
- 漏洞触发数据流：
  `GET /ghost/api/content/search-index/tags?key=...`
  -> `api.searchIndexPublic.fetchTags`
  -> `models.Tag.findPage({limit:'10000', filter:'visibility:public'})`
  -> serializer `{tags:[...]}`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/search-index/tags?key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/search-index/tags?key=CONTENT_KEY'
```
- 影响：
  可快速导出标签索引，帮助绘制站点主题结构。
- 利用前提：
  需要有效 content key。
- 现有防护：
  仅返回公开可见标签。
- 绕过/失败原因分析：
  公开标签本身就是高价值内容结构情报。

### 漏洞 2: `?key=` 仍使 search-index 成为高效的泄露 key 后利用入口
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  URL 型 key 一旦泄露，search-index 类接口因固定大 limit 而更适合立刻被滥用。
- 漏洞触发数据流：
  leaked key
  -> `authenticateContentApiKey`
  -> `fetchTags`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/search-index/tags?key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/search-index/tags?key=CONTENT_KEY'
```
- 影响：
  放大 content key 泄露后的情报收集效率。
- 利用前提：
  key 泄露。
- 现有防护：
  brute-force limit。
- 绕过/失败原因分析：
  非猜解场景下作用有限。

## 5. 待验证点
- `findPage` 对 `limit=10000` 的内部裁剪行为。

## 6. 结论
该接口的主要风险是标签索引的大规模枚举，以及 URL 型 key 泄露后的高效利用。
