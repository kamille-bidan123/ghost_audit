# 接口审计报告

## 1. 审计入口
- 审计函数：`api.stats.newsletterStats`
- 路由/URL：`GET /ghost/api/admin/stats/newsletter-stats`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L169)
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | integration token 会被拒绝 |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |
| 查询参数 | `order` | `req.query.order` | string | 是 | `date/open_rate/click_rate/sent_to` |
| 查询参数 | `limit` | `req.query.limit` | number/string | 是 | 未见上限 |
| 查询参数 | `date_from` | `req.query.date_from` | date/string | 是 | 日期范围 |
| 查询参数 | `date_to` | `req.query.date_to` | date/string | 是 | 日期范围 |
| 查询参数 | `timezone` | `req.query.timezone` | string | 是 | 时区 |
| 查询参数 | `newsletter_id` | `req.query.newsletter_id` | string | 是 | 目标 newsletter |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L169) 注册为 `GET /ghost/api/admin/stats/newsletter-stats`。
2. endpoint 权限只要求 `posts.browse`，见 [stats.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/stats.js#L196)。
3. `query(frame)` 调用 `statsService.api.getNewsletterStats(frame.options)`。
4. `StatsService.getNewsletterStats()` 先检查 `newsletter_id` 是否存在，再委托 `PostsStatsService.getNewsletterStats(newsletterId, otherOptions)`，见 [stats-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/stats/stats-service.js#L119)。
5. `PostsStatsService.getNewsletterStats()` 总是构造带 clicks 子查询的统计查询，并允许调用者控制 `order`、`limit`、`date_from`、`date_to`，见 [posts-stats-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/stats/posts-stats-service.js#L693)。
6. 返回结果包含 `post_title/send_date/sent_to/total_opens/open_rate/total_clicks/click_rate`。

## 4. 漏洞列表

### 漏洞 1: newsletter 完整统计挂在 `posts.browse` 权限下，最小权限边界偏宽
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  这个接口比 basic stats 暴露更多运营指标，包含点击数和点击率，但权限仍然只是 `posts.browse`。这意味着只要具备文章浏览能力，就可能读取完整 newsletter 效果数据。
- 漏洞触发数据流：
  `GET /ghost/api/admin/stats/newsletter-stats`
  -> `permissions {docName:'posts', method:'browse'}`
  -> `statsService.getNewsletterStats`
  -> `PostsStatsService.getNewsletterStats`
  -> 返回完整邮件统计
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/newsletter-stats?newsletter_id=<id> HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=<valid-session>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Cookie: ghost-admin-api-session=<valid-session>' \
  'https://target/ghost/api/admin/stats/newsletter-stats?newsletter_id=<id>'
```
- 影响：
  泄露完整 newsletter 运营表现。
- 利用前提：
  需要具备 `posts.browse` 权限。
- 现有防护：
  integration token 拒绝；后台权限系统。
- 修复建议：
  为 newsletter analytics 拆分更细的权限能力。

### 漏洞 2: `limit` 无上限且默认带 clicks 聚合，查询放大成本更高
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  与 basic stats 不同，这个接口总是带上 clicks 子查询。`limit` 仅校验为正整数，没有上限，因此可以通过超大 `limit` 强制系统返回大量统计行并执行更重的聚合。
- 漏洞触发数据流：
  `GET /ghost/api/admin/stats/newsletter-stats?newsletter_id=<id>&limit=100000`
  -> `api.stats.newsletterStats`
  -> `PostsStatsService.getNewsletterStats`
  -> 构造 `posts + emails + clicksSubquery` 聚合查询
  -> 大结果集返回
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/newsletter-stats?newsletter_id=<id>&limit=100000 HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=<valid-session>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Cookie: ghost-admin-api-session=<valid-session>' \
  'https://target/ghost/api/admin/stats/newsletter-stats?newsletter_id=<id>&limit=100000'
```
- 影响：
  增加数据库与应用层负载，影响后台可用性。
- 利用前提：
  需要具备 `posts.browse` 权限。
- 现有防护：
  `order` 字段白名单；接口缓存。
- 修复建议：
  对 `limit` 设置上限，并考虑把 clicks 统计改成分页/异步获取。

## 5. 待验证点
- 需要确认缓存命中率是否足以缓解高频大 `limit` 请求。

## 6. 结论
这个接口同时存在权限过宽和查询放大问题，是这批 stats 接口里风险更高的一个。
