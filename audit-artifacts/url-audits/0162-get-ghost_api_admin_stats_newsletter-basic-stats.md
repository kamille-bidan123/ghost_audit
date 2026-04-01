# 接口审计报告

## 1. 审计入口
- 审计函数：`api.stats.newsletterBasicStats`
- 路由/URL：`GET /ghost/api/admin/stats/newsletter-basic-stats`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L170)
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | integration token 会被拒绝 |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |
| 查询参数 | `order` | `req.query.order` | string | 是 | `date/open_rate/sent_to/click_rate` |
| 查询参数 | `limit` | `req.query.limit` | number/string | 是 | 未见上限 |
| 查询参数 | `date_from` | `req.query.date_from` | date/string | 是 | 日期范围 |
| 查询参数 | `date_to` | `req.query.date_to` | date/string | 是 | 日期范围 |
| 查询参数 | `timezone` | `req.query.timezone` | string | 是 | 时区 |
| 查询参数 | `newsletter_id` | `req.query.newsletter_id` | string | 是 | 目标 newsletter |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L170) 注册为 `GET /ghost/api/admin/stats/newsletter-basic-stats`。
2. endpoint 权限要求是 `posts.browse`，见 [stats.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/stats.js#L230)。
3. `query(frame)` 调用 `statsService.api.getNewsletterBasicStats(frame.options)`。
4. `StatsService.getNewsletterBasicStats()` 若无 `newsletter_id` 直接返回空数组；有值则委托 `PostsStatsService.getNewsletterBasicStats(newsletterId, otherOptions)`，见 [stats-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/stats/stats-service.js#L190)。
5. `PostsStatsService.getNewsletterBasicStats()` 会：
   - 解析 `limit`
   - 验证 `order`
   - 当 `order=click_rate` 时引入 clicks 子查询
   - 否则走较轻量的 `posts + emails` 查询
   - 返回 `post_title/send_date/sent_to/total_opens/open_rate`，某些排序下还会返回点击数据，见 [posts-stats-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/stats/posts-stats-service.js#L779)。

## 4. 漏洞列表

### 漏洞 1: newsletter 基础统计挂在 `posts.browse` 权限下，最小权限边界偏宽
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  该接口返回邮件投递数、打开数、打开率等运营指标，但权限只要求 `posts.browse`。如果某些 staff 仅应浏览文章而不应接触邮件运营数据，这就是明显的最小权限过宽。
- 漏洞触发数据流：
  `GET /ghost/api/admin/stats/newsletter-basic-stats`
  -> `permissions {docName:'posts', method:'browse'}`
  -> `statsService.getNewsletterBasicStats`
  -> `PostsStatsService.getNewsletterBasicStats`
  -> 返回邮件运营指标
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/newsletter-basic-stats?newsletter_id=<id> HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=<valid-session>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Cookie: ghost-admin-api-session=<valid-session>' \
  'https://target/ghost/api/admin/stats/newsletter-basic-stats?newsletter_id=<id>'
```
- 影响：
  可读取 newsletter 发送与打开效果，泄露运营表现。
- 利用前提：
  需要具备 `posts.browse` 权限。
- 现有防护：
  integration token 拒绝；后台权限系统。
- 修复建议：
  为 newsletter analytics 拆分独立权限，不要直接继承文章浏览权限。

### 漏洞 2: `limit` 无上限，允许放大查询成本和响应体积
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  `limit` 仅校验为正整数，没有上限。调用者可以请求极大 `limit`，迫使服务端返回大量 newsletter post 统计，并在 `order=click_rate` 时附带更重的 clicks 子查询。
- 漏洞触发数据流：
  `GET /ghost/api/admin/stats/newsletter-basic-stats?newsletter_id=<id>&limit=100000&order=click_rate desc`
  -> `api.stats.newsletterBasicStats`
  -> `PostsStatsService.getNewsletterBasicStats`
  -> 构造带 clicks 子查询的聚合查询
  -> 大结果集返回
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/newsletter-basic-stats?newsletter_id=<id>&limit=100000&order=click_rate%20desc HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=<valid-session>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Cookie: ghost-admin-api-session=<valid-session>' \
  'https://target/ghost/api/admin/stats/newsletter-basic-stats?newsletter_id=<id>&limit=100000&order=click_rate%20desc'
```
- 影响：
  可放大数据库负载和响应体积，影响后台可用性。
- 利用前提：
  需要具备 `posts.browse` 权限。
- 现有防护：
  订单字段白名单；接口缓存。
- 修复建议：
  对 `limit` 设置明确上限，如 100 或 500。

## 5. 待验证点
- 需要确认拥有 `posts.browse` 的角色是否包含 Editor/Author 等非运营角色。

## 6. 结论
这个接口的核心问题是权限过宽和 `limit` 无上限，不是传统注入漏洞。
