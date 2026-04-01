# 接口审计报告

## 1. 审计入口
- 审计函数：`api.postsPublic.read`
- 路由/URL：`GET /ghost/api/content/posts/slug/:slug`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):16
  - [posts-public.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/posts-public.js):108
- 认证要求：`mw.authenticatePublic`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `slug` | URL Path | string | 是 | 文章 slug |
| 查询参数 | `key` | Query string | content api secret | 是 | URL 传参 |
| 查询参数 | `include/fields/formats` | Query string | mixed | 是 | 单 post 读取 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/content/routes.js):16 注册：`router.get('/posts/slug/:slug', mw.authenticatePublic, http(api.postsPublic.read));`
2. 与 `posts/:id` 共用同一 read handler。
3. slug 往往直接来自公开文章 URL，因此枚举门槛比内部 ID 更低。

## 4. 漏洞列表

### 漏洞 1: slug 路由显著降低文章详情枚举门槛
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  公开文章 URL 通常直接暴露 slug。攻击者拿到 content key 后，无需先收集内部 ID，就能按 slug 批量抓取文章详情。
- 漏洞触发数据流：
  `GET /ghost/api/content/posts/slug/:slug?key=...`
  -> `api.postsPublic.read`
  -> `models.Post.findOne({slug}, options)`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/posts/slug/my-post?key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/posts/slug/my-post?key=CONTENT_KEY'
```
- 影响：
  让文章详情枚举更易实现。
- 利用前提：
  需要有效 content key。
- 现有防护：
  仍需 content key。
- 绕过/失败原因分析：
  公开 slug 天然降低识别成本。

### 漏洞 2: `?key=` 仍是主要凭据泄露面
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  URL 中的 key 依旧会暴露给日志、历史和监控系统。
- 漏洞触发数据流：
  request URL with `key`
  -> `authenticateContentApiKey`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/content/posts/slug/my-post?key=CONTENT_KEY HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl -s 'https://target/ghost/api/content/posts/slug/my-post?key=CONTENT_KEY'
```
- 影响：
  泄露的 key 可被横向复用到所有 content endpoints。
- 利用前提：
  key 出现在 URL 生态。
- 现有防护：
  brute-force limit。
- 绕过/失败原因分析：
  不是猜解问题。

## 5. 待验证点
- slug read 返回字段是否与 ID read 完全一致。

## 6. 结论
该接口主要问题是 slug 降低文章枚举门槛，并叠加 `?key=` 凭据泄露面。
