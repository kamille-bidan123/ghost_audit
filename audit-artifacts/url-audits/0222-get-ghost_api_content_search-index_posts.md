# 接口审计报告

## 1. 审计入口
- 审计函数：`api.searchIndexPublic.fetchPosts`
- 路由/URL：`GET /ghost/api/content/search-index/posts`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):48
  - [search-index-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/search-index-public.js):8
- 认证要求：`mw.authenticatePublic`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 查询参数 | `key` | Query string | content api secret | 是 | URL 传参 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):48 注册：`router.get('/search-index/posts', mw.authenticatePublic, http(api.searchIndexPublic.fetchPosts));`
2. endpoint 在 [search-index-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/search-index-public.js):8：
   - 固定 `filter: 'type:post'`
   - 固定 `limit: '10000'`
   - 固定 `order: 'updated_at DESC'`
   - 固定 `columns: ['id','slug','title','excerpt','url','updated_at','visibility']`
   - 调用 `postsService.browsePosts(options)`
3. 输出 serializer 在 [output/search-index.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/output/search-index.js):8 返回 `{posts:[...]}`。

## 4. 漏洞列表

### 漏洞 1: search-index posts 接口是高吞吐公开内容索引导出面
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  相比普通 `/posts` browse，这个接口固定高上限、固定轻量字段，更适合被自动化批量抓取和镜像。拿到 content key 后，攻击者可快速导出大量文章索引。
- 漏洞触发数据流：
  `GET /ghost/api/content/search-index/posts?key=...`
  -> `api.searchIndexPublic.fetchPosts`
  -> `postsService.browsePosts({limit:'10000', columns:[...]})`
  -> serializer `{posts:[...]}`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/search-index/posts?key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/search-index/posts?key=CONTENT_KEY'
```
- 影响：
  可快速抓取大规模文章索引，适合搜索镜像、情报收集和进一步定向读取。
- 利用前提：
  需要有效 content key。
- 现有防护：
  字段已收缩为索引列。
- 绕过/失败原因分析：
  字段收缩不降低批量导出的价值。

### 漏洞 2: `?key=` 叠加固定大 limit，放大泄露 key 的利用价值
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  一旦 content key 因 URL 传递而泄露，攻击者最先可利用的就是这种 10000 条级别的索引导出接口，单位请求收益极高。
- 漏洞触发数据流：
  leaked key
  -> `authenticateContentApiKey`
  -> search-index `fetchPosts`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/search-index/posts?key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/search-index/posts?key=CONTENT_KEY'
```
- 影响：
  让单个泄露 key 的危害显著放大。
- 利用前提：
  key 泄露。
- 现有防护：
  brute-force limit。
- 绕过/失败原因分析：
  非猜解场景下几乎没有缓解效果。

## 5. 待验证点
- `postsService.browsePosts` 是否会对 `limit=10000` 再做内部裁剪。

## 6. 结论
这是 content API 中最明显的文章索引枚举接口之一，核心风险在固定大 limit 与 URL 型 key 泄露的组合。
