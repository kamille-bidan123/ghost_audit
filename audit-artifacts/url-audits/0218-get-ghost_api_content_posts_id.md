# 接口审计报告

## 1. 审计入口
- 审计函数：`api.postsPublic.read`
- 路由/URL：`GET /ghost/api/content/posts/:id`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):15
  - [posts-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/posts-public.js):108
- 认证要求：`mw.authenticatePublic`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | URL Path | post id | 是 | 目标 post |
| 查询参数 | `key` | Query string | content api secret | 是 | URL 传参 |
| 查询参数 | `include/fields/formats/absolute_urls` | Query string | mixed | 是 | 单 post 读取 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):15 注册：`router.get('/posts/:id', mw.authenticatePublic, http(api.postsPublic.read));`
2. key 仍通过 `req.query.key` 认证。
3. endpoint 在 [posts-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/posts-public.js):108：
   - 支持按 `id/slug/uuid` 读取
   - 允许 `include` 和 `formats`
   - 调用 `models.Post.findOne(frame.data, options)`
4. 单 post 读取可精确获取目标文章内容和关联对象。

## 4. 漏洞列表

### 漏洞 1: `?key=` 泄露后可精确读取任意公开文章详情
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  单文章详情接口是公开前端常用数据源。content key 出现在 URL 中时，极易被动泄露并被复用。
- 漏洞触发数据流：
  `GET /ghost/api/content/posts/:id?key=...`
  -> `authenticateContentApiKey`
  -> `api.postsPublic.read`
  -> `models.Post.findOne`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/posts/64f0post?key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/posts/64f0post?key=CONTENT_KEY'
```
- 影响：
  泄露的 key 可导致全站 content API 面被读取。
- 利用前提：
  key 被 URL 生态泄露。
- 现有防护：
  brute-force limit。
- 绕过/失败原因分析：
  主要是被动泄露风险。

### 漏洞 2: 单 post 详情便于精确内容和元数据提取
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  攻击者可对特定高价值文章逐篇拉取详情，包括 author/tag/tier 关系和富文本格式。
- 漏洞触发数据流：
  `GET /ghost/api/content/posts/:id?include=...&formats=...`
  -> `api.postsPublic.read`
  -> `models.Post.findOne`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/posts/64f0post?include=tags,authors,tiers&formats=html,plaintext&key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/posts/64f0post?include=tags,authors,tiers&formats=html,plaintext&key=CONTENT_KEY'
```
- 影响：
  有助于对高价值内容做精准镜像或分析。
- 利用前提：
  需要有效 content key。
- 现有防护：
  include/formats 白名单。
- 绕过/失败原因分析：
  白名单不降低公开对象的被读取价值。

## 5. 待验证点
- 是否默认返回 member-specific visibility 结果，取决于 content context。

## 6. 结论
该接口风险集中在 URL 型 key 泄露和对高价值文章的精确内容提取。
