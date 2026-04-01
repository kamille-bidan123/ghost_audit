# 接口审计报告

## 1. 审计入口
- 审计函数：`api.stats.newsletterClickStats`
- 路由/URL：`GET /ghost/api/admin/stats/newsletter-click-stats`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L171)
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | integration token 会被拒绝 |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |
| 查询参数 | `newsletter_id` | `req.query.newsletter_id` | string | 是 | 目标 newsletter |
| 查询参数 | `post_ids` | `req.query.post_ids` | CSV/string/array | 是 | 目标 post 集合 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L171) 注册为 `GET /ghost/api/admin/stats/newsletter-click-stats`。
2. endpoint 权限要求是 `posts.browse`，见 [stats.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/stats.js#L264)。
3. `query(frame)` 调用 `statsService.api.getNewsletterClickStats(frame.options)`。
4. `StatsService.getNewsletterClickStats()` 若没有 `newsletter_id` 返回空；否则把 `post_ids` 透传给 `PostsStatsService.getNewsletterClickStats(newsletterId, postIds)`，见 [stats-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/stats/stats-service.js#L211)。
5. `PostsStatsService.getNewsletterClickStats()` 会把 `post_ids` 字符串拆成数组，然后在 `redirects/members_click_events/posts/emails` 上执行 `whereIn(r.post_id, postIdsArray)` 聚合查询，见 [posts-stats-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/stats/posts-stats-service.js#L885)。
6. 返回结果包含每个 post 的 `total_clicks`、`email_count` 和 `click_rate`。

## 4. 漏洞列表

### 漏洞 1: `post_ids` 无上限，允许构造高成本批量点击统计查询
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  `post_ids` 允许传入任意长的逗号分隔列表，服务端会完整拆分并放入 `whereIn`，再联表聚合点击统计。调用者可以借此构造很大的 `IN (...)` 集合，放大 SQL 编译、执行和聚合成本。
- 漏洞触发数据流：
  `GET /ghost/api/admin/stats/newsletter-click-stats?newsletter_id=<id>&post_ids=a,b,c,...`
  -> `api.stats.newsletterClickStats`
  -> `StatsService.getNewsletterClickStats`
  -> `PostsStatsService.getNewsletterClickStats`
  -> `postIds.split(',')`
  -> `whereIn('r.post_id', postIdsArray)` + 聚合查询
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/newsletter-click-stats?newsletter_id=<id>&post_ids=1,2,3,4,5,... HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=<valid-session>
```
- 漏洞利用脚本或命令行：
```bash
python3 - <<'PY'
ids = ",".join(str(i) for i in range(1, 50000))
print(f"https://target/ghost/api/admin/stats/newsletter-click-stats?newsletter_id=<id>&post_ids={ids}")
PY
```
- 影响：
  可显著放大数据库查询成本，影响后台可用性。
- 利用前提：
  需要具备 `posts.browse` 权限。
- 现有防护：
  integration token 拒绝；无 `post_ids` 时返回空数组。
- 修复建议：
  限制 `post_ids` 数量和整体参数长度，例如最多 100 或 500 个。

### 漏洞 2: 点击统计挂在 `posts.browse` 权限下，最小权限边界偏宽
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  点击率和点击人数属于邮件运营分析数据，但权限只要求 `posts.browse`。这会把更高价值的邮件效果数据暴露给比“运营分析角色”更广的主体。
- 漏洞触发数据流：
  `GET /ghost/api/admin/stats/newsletter-click-stats`
  -> `permissions {docName:'posts', method:'browse'}`
  -> 返回 click analytics
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/newsletter-click-stats?newsletter_id=<id>&post_ids=<csv> HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=<valid-session>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Cookie: ghost-admin-api-session=<valid-session>' \
  'https://target/ghost/api/admin/stats/newsletter-click-stats?newsletter_id=<id>&post_ids=<csv>'
```
- 影响：
  泄露邮件点击效果。
- 利用前提：
  需要具备 `posts.browse` 权限。
- 现有防护：
  后台权限系统。
- 修复建议：
  把邮件点击统计拆分为独立 analytics 权限。

## 5. 待验证点
- 需要运行态确认超长 `post_ids` 在代理层、Express 和数据库层的实际容忍度。

## 6. 结论
这个接口的主要风险是批量参数无上限导致的查询放大，以及分析数据权限过宽。
