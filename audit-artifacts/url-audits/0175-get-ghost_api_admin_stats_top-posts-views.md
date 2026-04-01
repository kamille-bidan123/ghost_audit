# 接口审计报告

## 1. 审计入口
- 审计函数：`api.stats.topPostsViews`
- 路由/URL：`GET /ghost/api/admin/stats/top-posts-views`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js` -> `ghost/core/core/server/api/endpoints/stats.js` -> `ghost/core/core/server/services/stats/posts-stats-service.js`
- 认证要求：`mw.authAdminApi`；需要后台 session 或 staff/admin token。integration token 被 `tokenPermissionCheck` 拒绝。

## 2. 外部输入列表
| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
| --- | --- | --- | --- | --- | --- |
| 查询参数 | `order` | Querystring | 字符串 | 是 | endpoint 接受，但 service 实际未使用 |
| 查询参数 | `limit` | Querystring | 数值/字符串 | 是 | 默认 5 |
| 查询参数 | `date_from` | Querystring | `YYYY-MM-DD` | 是 | 可选 |
| 查询参数 | `date_to` | Querystring | `YYYY-MM-DD` | 是 | 可选 |
| 查询参数 | `timezone` | Querystring | 时区字符串 | 是 | 可选，默认 `UTC` |
| 认证凭据 | Session / Staff Token / Admin Token | Header/Cookie | Cookie / `Authorization` | 是 | integration token 被拒绝 |

## 3. 数据流分析
1. 路由定义位于 `ghost/core/core/server/web/api/endpoints/admin/routes.js`：
   `router.get('/stats/top-posts-views', mw.authAdminApi, http(api.stats.topPostsViews));`
2. `mw.authAdminApi` 完成后台认证；integration token 无法访问 `/stats/*`。
3. endpoint 位于 `ghost/core/core/server/api/endpoints/stats.js` 的 `topPostsViews`：
   - 接受 `order/limit/date_from/date_to/timezone`
   - 权限声明为 `permissions: {docName: 'posts', method: 'browse'}`
   - 使用 `statsService.cache`
   - `query(frame)` 调用 `statsService.api.getTopPostsViews(frame.options)`
4. `ghost/core/core/server/services/stats/stats-service.js` 将调用转发到 `posts.getTopPostsViews(options)`。
5. 核心逻辑位于 `ghost/core/core/server/services/stats/posts-stats-service.js` 的 `getTopPostsViews(options)`：
   - `limit = options.limit || 5`
   - `timezone = options.timezone || 'UTC'`
   - 若存在 `tinybirdClient`，调用 `tinybirdClient.fetch('api_top_pages', {dateFrom,dateTo,timezone,post_type:'post',limit})`
   - 从 Tinybird 返回结果中提取 `post_uuid`
6. 本地数据库补充阶段：
   - 查询 `posts` 与 `emails`，优先取命中 Tinybird UUID 的已发布文章
   - 单独查 `posts_authors + users` 获取作者列表
   - 调用 `_getMemberAttributionCounts(postIds, options)` 和 `getPostsClickCounts(postIds)` 获取成员归因与点击数
7. 回退逻辑：
   - 若 Tinybird 返回的热门文章不足 `limit` 条，继续从最近发布文章中补齐到 `limit`
   - 这些补齐文章的 `views` 会是 `0`
8. 输出敏感点：
   - 文章标题、作者、发布时间、feature_image
   - views、sent_count、opened_count、clicked_count、free_members、paid_members

## 4. 漏洞列表

### 漏洞 1: 热门文章视图接口同时暴露邮件表现与成员归因数据
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  该接口名义上是“top posts views”，但返回体除了 `views`，还包含 `sent_count/opened_count/open_rate/clicked_count/free_members/paid_members` 等邮件和归因指标。权限仍然只要求 `posts:browse`，导致具备文章浏览权限的后台主体能读取更广泛的内容运营数据。
- 漏洞触发数据流：
  `GET /ghost/api/admin/stats/top-posts-views` -> `api.stats.topPostsViews` -> `postsStatsService.getTopPostsViews` -> Tinybird `api_top_pages` -> 本地 `posts/emails/posts_authors` 查询 -> `_getMemberAttributionCounts` + `getPostsClickCounts`。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/top-posts-views?date_from=2026-03-01&date_to=2026-03-31&limit=5 HTTP/1.1
Host: example.com
Cookie: ghost-admin-api-session=...
```
- 漏洞利用脚本或命令行：
```bash
curl -i \
  -H "Cookie: ghost-admin-api-session=$SESSION" \
  "https://example.com/ghost/api/admin/stats/top-posts-views?date_from=2026-03-01&date_to=2026-03-31&limit=5"
```
- 影响：
  可读取文章热度、邮件发送效果和成员转化效果的组合画像，运营情报价值较高。
- 利用前提：
  需要后台身份。
- 现有防护：
  integration token 不可访问；需要后台 session/staff/admin token。
- 绕过/失败原因分析：
  这是权限覆盖面过大的问题，不是未授权读取。

### 漏洞 2: 组合查询链较重，且 `limit` 未做硬上限
- 结论：可能存在
- 漏洞等级：中
- 漏洞原理：
  本接口先请求 Tinybird，再回查本地 `posts/emails/posts_authors`，随后还会做成员归因统计和点击数统计；当热门文章不足时，还会额外补查最近发布文章。`limit` 直接来自用户输入，代码未见硬上限，可能放大查询数量与拼装成本。
- 漏洞触发数据流：
  `limit/date_from/date_to/timezone` -> Tinybird `api_top_pages` -> 本地 posts 查询 -> authors 查询 -> attribution/click counts 查询 -> fallback 查询补齐。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/top-posts-views?limit=500&date_from=2024-01-01&date_to=2026-04-01 HTTP/1.1
Host: example.com
Cookie: ghost-admin-api-session=...
```
- 漏洞利用脚本或命令行：
```bash
curl -i \
  -H "Cookie: ghost-admin-api-session=$SESSION" \
  "https://example.com/ghost/api/admin/stats/top-posts-views?limit=500&date_from=2024-01-01&date_to=2026-04-01"
```
- 影响：
  可能带来 Tinybird 费用/延迟和数据库额外压力。
- 利用前提：
  需要后台身份且启用 web analytics。
- 现有防护：
  Tinybird 请求超时 10 秒；若 analytics 未启用，views 数据为空，逻辑会回退到本地最近文章列表。
- 绕过/失败原因分析：
  目前缺少运行态证据确认上限和成本，但链路复杂度较高是明确的。

### 漏洞 3: `order` 参数被 endpoint 接收但 service 未实际生效
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  `api.stats.topPostsViews` 接受并缓存 `order` 参数，但 `postsStatsService.getTopPostsViews(options)` 实际没有使用 `order` 排序结果。结果是同一类请求会因为不同 `order` 值产生不同缓存键，却返回相同语义结果，带来缓存碎片化和调用方误判。
- 漏洞触发数据流：
  `order` -> endpoint `generateCacheKeyData` -> cache key 变化 -> service 忽略 `order`。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/top-posts-views?order=views%20desc&limit=5 HTTP/1.1
Host: example.com
Cookie: ghost-admin-api-session=...
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H "Cookie: ghost-admin-api-session=$SESSION" \
  "https://example.com/ghost/api/admin/stats/top-posts-views?order=views%20desc&limit=5"
```
- 影响：
  主要是缓存效率下降与接口语义不一致，可能诱发重复统计请求。
- 利用前提：
  需要后台身份。
- 现有防护：
  无显式防护；问题偏功能与成本。
- 绕过/失败原因分析：
  非传统安全漏洞，但对 stats 面成本与行为一致性有实际影响。

## 5. 待验证点
- 需要进一步确认 `_getMemberAttributionCounts` 与 `getPostsClickCounts` 在大 `limit` 下的实际查询复杂度。
- 应运行态确认当 Tinybird 不可用时，接口是否会稳定退化为“最近文章 + 0 views”，以及这是否会误导后台运营决策。

## 6. 结论
该接口是一个“复合型 analytics 输出面”，不仅暴露浏览量，还附带邮件与转化数据。主要风险在于数据暴露范围大、查询链路重，以及 `order` 参数被接受但未实际生效，造成缓存与调用成本上的额外问题。
