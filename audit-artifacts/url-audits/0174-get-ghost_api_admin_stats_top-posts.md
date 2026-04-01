# 接口审计报告

## 1. 审计入口
- 审计函数：`api.stats.topPosts`
- 路由/URL：`GET /ghost/api/admin/stats/top-posts`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js` -> `ghost/core/core/server/api/endpoints/stats.js` -> `ghost/core/core/server/services/stats/posts-stats-service.js`
- 认证要求：`mw.authAdminApi`；需要后台 session 或 staff/admin token。integration token 被 `tokenPermissionCheck` 阻止。

## 2. 外部输入列表
| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
| --- | --- | --- | --- | --- | --- |
| 查询参数 | `order` | Querystring | `"<field> <dir>"` | 是 | 默认 `free_members desc` |
| 查询参数 | `limit` | Querystring | 正整数 | 是 | 默认 20 |
| 查询参数 | `date_from` | Querystring | `YYYY-MM-DD` | 是 | 可选 |
| 查询参数 | `date_to` | Querystring | `YYYY-MM-DD` | 是 | 可选 |
| 查询参数 | `timezone` | Querystring | 时区字符串 | 是 | 可选 |
| 查询参数 | `post_type` | Querystring | `post/page` | 是 | 可选 |
| 认证凭据 | Session / Staff Token / Admin Token | Header/Cookie | Cookie / `Authorization` | 是 | integration token 被拒绝 |

## 3. 数据流分析
1. 路由定义位于 `ghost/core/core/server/web/api/endpoints/admin/routes.js`：
   `router.get('/stats/top-posts', mw.authAdminApi, http(api.stats.topPosts));`
2. `mw.authAdminApi` 执行后台认证；由于 `stats` 不在 integration allowlist 中，integration token 无法访问。
3. endpoint 位于 `ghost/core/core/server/api/endpoints/stats.js` 的 `topPosts`：
   - 接受 `order/limit/date_from/date_to/timezone/post_type`
   - 权限声明为 `permissions: {docName: 'posts', method: 'browse'}`
   - 使用 `statsService.cache`
   - `query(frame)` 调用 `statsService.api.getTopPosts(frame.options)`
4. `ghost/core/core/server/services/stats/stats-service.js` 的 `getTopPosts(options)` 直接委托给 `posts.getTopPosts(options)`。
5. `ghost/core/core/server/services/stats/posts-stats-service.js` 的 `getTopPosts(options)`：
   - 解析 `order`，只允许 `free_members / paid_members / mrr`
   - 校验方向只允许 `asc / desc`
   - `limit` 解析为正整数，默认 20
   - `getDateBoundaries(options)` 生成 UTC 时间窗
6. 查询阶段：
   - 构造 `free_attr / paid_attr / mrr_attr` 三个 CTE
   - 聚合 `members_created_events`、`members_subscription_created_events`、`members_paid_subscription_events`
   - 再拼一个 `url_metadata` CTE，从 attribution 事件中提取 `attribution_url / attribution_type / attribution_id`
   - 左联 `posts as p` 获取 `post_id/title/published_at`
7. 结果处理：
   - 若设置 `post_type`，在应用层对结果再次过滤
   - `_enrichWithTitles(results)` 会在缺 title 时生成路径标题，并使用 `urlService.getResource(attribution_url)` 生成 `url_exists`
8. 输出敏感点：
   - 驱动注册/付费转换的 `attribution_url`
   - 转化归因数量 `free_members/paid_members/mrr`
   - 对应文章 ID、标题、发布时间与归因类型

## 4. 漏洞列表

### 漏洞 1: 转化归因 URL 与营收归因数据对具备 `posts:browse` 权限的后台主体可见
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  本接口不只是“热门文章列表”，而是聚合了注册与付费归因事件，并返回 `attribution_url`、`paid_members` 和 `mrr`。由于权限只要求 `posts:browse`，具备文章浏览权限的后台主体可直接查看转化来源和营收表现。
- 漏洞触发数据流：
  `GET /ghost/api/admin/stats/top-posts` -> `api.stats.topPosts` -> `statsService.getTopPosts` -> `postsStatsService.getTopPosts` -> 聚合 `members_created_events / members_subscription_created_events / members_paid_subscription_events`。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/top-posts?order=mrr%20desc&limit=20&date_from=2026-01-01&date_to=2026-03-31 HTTP/1.1
Host: example.com
Cookie: ghost-admin-api-session=...
```
- 漏洞利用脚本或命令行：
```bash
curl -i \
  -H "Cookie: ghost-admin-api-session=$SESSION" \
  "https://example.com/ghost/api/admin/stats/top-posts?order=mrr%20desc&limit=20&date_from=2026-01-01&date_to=2026-03-31"
```
- 影响：
  泄露文章和非文章路径的转化价值、营收贡献和活动效果，属于高价值运营情报。
- 利用前提：
  需要后台 session、staff token 或 admin token。
- 现有防护：
  integration token 被拒绝；`order` 字段与方向做了显式白名单校验。
- 绕过/失败原因分析：
  不是权限绕过，而是统计数据权限挂载过宽。

### 漏洞 2: 多 CTE 归因聚合在大时间窗下存在较高查询成本
- 结论：可能存在
- 漏洞等级：中
- 漏洞原理：
  `getTopPosts` 会对多个 members 事件表构建 4 个 CTE，并按 URL 聚合、联结 metadata 和 posts 表。代码没有限制 `date_from/date_to` 最大跨度，也没有限制 `limit` 上界。对于大体量站点，长时间窗和高 `limit` 会放大数据库压力。
- 漏洞触发数据流：
  `order/limit/date_from/date_to/post_type` -> `postsStatsService.getTopPosts` -> `free_attr/paid_attr/mrr_attr/url_metadata/all_urls` 多 CTE 查询 -> `orderBy + limit`。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/top-posts?order=free_members%20desc&limit=1000&date_from=2018-01-01&date_to=2026-04-01 HTTP/1.1
Host: example.com
Cookie: ghost-admin-api-session=...
```
- 漏洞利用脚本或命令行：
```bash
curl -i \
  -H "Cookie: ghost-admin-api-session=$SESSION" \
  "https://example.com/ghost/api/admin/stats/top-posts?order=free_members%20desc&limit=1000&date_from=2018-01-01&date_to=2026-04-01"
```
- 影响：
  可能引发慢查询和后台 stats 响应抖动。
- 利用前提：
  需要后台身份。
- 现有防护：
  `order` 校验较严格；结果会经过 `statsService.cache`。
- 绕过/失败原因分析：
  当前不能直接证明 DoS，但查询结构本身复杂，且缺少时间窗/limit 上限。

## 5. 待验证点
- 需要继续确认数据库上是否对相关事件表建立了适配这些 CTE 的索引。
- `limit` 没有在 service 内硬上限，建议运行态测试极大值对执行计划和内存的影响。

## 6. 结论
`top-posts` 是高价值 analytics 接口，主要风险在于转化和营收归因数据暴露给具备 `posts:browse` 的后台主体，以及多 CTE 聚合在大时间窗下的成本放大。传统注入面较弱，因为 `order` 已做显式白名单校验。
