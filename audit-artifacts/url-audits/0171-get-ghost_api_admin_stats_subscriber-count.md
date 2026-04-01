# 接口审计报告

## 1. 审计入口
- 审计函数：`api.stats.subscriberCount`
- 路由/URL：`GET /ghost/api/admin/stats/subscriber-count`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js` -> `ghost/core/core/server/api/endpoints/stats.js` -> `ghost/core/core/server/services/stats/stats-service.js`
- 认证要求：`mw.authAdminApi`。需要后台 session 或 staff/admin token；integration token 会被 `ghost/core/core/server/web/api/endpoints/admin/middleware.js` 的 `tokenPermissionCheck` 拒绝，因为 allowlist 中没有 `stats`。

## 2. 外部输入列表
| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
| --- | --- | --- | --- | --- | --- |
| 查询参数 | `date_from` | Querystring | `YYYY-MM-DD` | 是 | 可选 |
| 查询参数 | `date_to` | Querystring | `YYYY-MM-DD` | 是 | 可选 |
| 查询参数 | `newsletter_id` | Querystring | 字符串 | 是 | 可选；未提供时服务层返回零值 |
| 认证凭据 | Session / Staff Token / Admin Token | Header/Cookie | Cookie / `Authorization` | 是 | `stats` 不对 integration token 开放 |

## 3. 数据流分析
1. 路由定义位于 `ghost/core/core/server/web/api/endpoints/admin/routes.js`：
   `router.get('/stats/subscriber-count', mw.authAdminApi, http(api.stats.subscriberCount));`
2. `mw.authAdminApi` 位于 `ghost/core/core/server/web/api/endpoints/admin/middleware.js`：
   `authenticateAdminApi` -> `authorizeAdminApi` -> `updateUserLastSeen` -> `cors` -> `adminSSLAndHostRedirect` -> `prettyUrls` -> `tokenPermissionCheck`。
3. `tokenPermissionCheck` 对 integration token 使用 entity allowlist；因为不存在 `stats`，所以 integration token 无法访问本接口。staff token 仅禁止 `DELETE /db` 与 `PUT /users/owner`，因此可访问。
4. endpoint 位于 `ghost/core/core/server/api/endpoints/stats.js` 的 `subscriberCount`：
   - 允许 `options: ['date_from','date_to','newsletter_id']`
   - 权限声明为 `permissions: {docName: 'posts', method: 'browse'}`
   - 结果可命中 `statsService.cache`
   - `query(frame)` 调用 `statsService.api.getNewsletterSubscriberStats(frame.options)`
5. `ghost/core/core/server/services/stats/stats-service.js` 中 `getNewsletterSubscriberStats(options)`：
   - 取出 `options.newsletter_id`
   - 若未提供 `newsletter_id`，直接返回 `{data:[{total:0, values:[]}]}`
   - 否则调用 `posts.getNewsletterSubscriberStats(newsletterId, otherOptions)`
6. 核心实现位于 `ghost/core/core/server/services/stats/posts-stats-service.js` 的 `getNewsletterSubscriberStats(newsletterId, options)`：
   - 通过 `getDateBoundaries(options)` 将 `date_from/date_to/timezone` 转为 UTC ISO 时间
   - 并行执行两条查询
   - 查询 1：`members_newsletters` 上 `countDistinct(member_id)`，并通过 `whereNotExists` 排除 `members.email_disabled = 1`
   - 查询 2：`_getNewsletterSubscriberDeltas(newsletterId, options)` 统计 `members_subscribe_events` 每日订阅/退订净变化
7. `_getNewsletterSubscriberDeltas`：
   - 以 `newsletter_id` 过滤 `members_subscribe_events`
   - 通过 `SUM(CASE WHEN subscribed = 1 THEN 1 ELSE -1 END)` 聚合日净变化
   - 同样排除 `email_disabled = 1`
   - `applyDateFilter` 直接把 `dateFrom/dateTo` 应用到 `mse.created_at`
8. 服务层随后把“当前总数”与“每日净变化”转换为累计时间序列，并用 `_fillMissingDates(...)` 补齐缺失日期。
9. 输出敏感点：
   - newsletter 维度的当前有效订阅人数
   - newsletter 维度的日级订阅增减趋势

## 4. 漏洞列表

### 漏洞 1: newsletter 订阅规模与增长曲线对所有具备 `posts:browse` 权限的后台主体可见
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  本接口的访问控制挂在 `permissions: {docName: 'posts', method: 'browse'}`，而返回的是 newsletter 订阅人数与增长轨迹，不是文章数据。结果是：任何拥有文章浏览权限的后台主体，都可以查询 newsletter 级别的订阅规模数据。
- 漏洞触发数据流：
  `GET /ghost/api/admin/stats/subscriber-count` -> `mw.authAdminApi` -> `api.stats.subscriberCount` -> `statsService.getNewsletterSubscriberStats` -> `postsStatsService.getNewsletterSubscriberStats` -> 查询 `members_newsletters` 和 `members_subscribe_events`。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/subscriber-count?newsletter_id=662fabc34b0f4e0012ab0001&date_from=2026-01-01&date_to=2026-03-31 HTTP/1.1
Host: example.com
Cookie: ghost-admin-api-session=...
Accept: application/json
```
- 漏洞利用脚本或命令行：
```bash
curl -i \
  -H "Cookie: ghost-admin-api-session=$SESSION" \
  "https://example.com/ghost/api/admin/stats/subscriber-count?newsletter_id=$NEWSLETTER_ID&date_from=2026-01-01&date_to=2026-03-31"
```
- 影响：
  暴露 newsletter 运营规模、增长节奏和近期波动，可被内部低权限账号用于业务情报收集。
- 利用前提：
  需要后台 session、staff token 或 admin token。
- 现有防护：
  integration token 被 `tokenPermissionCheck` 拒绝；需要后台身份。
- 绕过/失败原因分析：
  不是未授权访问，而是权限模型偏宽，把运营统计挂到了 `posts:browse`。

### 漏洞 2: 时间范围未设上限，长时间窗请求会放大聚合和补日期成本
- 结论：可能存在
- 漏洞等级：低
- 漏洞原理：
  本接口允许任意 `date_from/date_to`，当前代码未见最大时间窗限制。服务层会先跑历史订阅事件聚合，再在应用层做累计计算和缺失日期填充；若传入极长范围，数据库和 Node.js 层的处理成本都会上升。
- 漏洞触发数据流：
  `date_from/date_to` -> `getDateBoundaries` -> `_getNewsletterSubscriberDeltas` 聚合全时窗事件 -> `_fillMissingDates` 逐日补齐。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/subscriber-count?newsletter_id=662fabc34b0f4e0012ab0001&date_from=2015-01-01&date_to=2026-12-31 HTTP/1.1
Host: example.com
Cookie: ghost-admin-api-session=...
```
- 漏洞利用脚本或命令行：
```bash
curl -i \
  -H "Cookie: ghost-admin-api-session=$SESSION" \
  "https://example.com/ghost/api/admin/stats/subscriber-count?newsletter_id=$NEWSLETTER_ID&date_from=2015-01-01&date_to=2026-12-31"
```
- 影响：
  可能造成慢查询、较大的内存分配和后台统计接口抖动。
- 利用前提：
  需要后台身份。
- 现有防护：
  命中 `statsService.cache` 时可复用缓存；数据库查询本身是按 newsletter_id 聚合，不是全表扫描所有 newsletter。
- 绕过/失败原因分析：
  当前证据不足以证明 DoS，但缺少范围限制确实会放大处理成本。

## 5. 待验证点
- `newsletter_id` 不存在时是返回空结果还是零结果，建议运行态确认是否可被用于 newsletter ID 枚举。
- 需要继续确认 `statsService.cache` 的 TTL 与键空间，评估不同用户之间是否会共享相同统计缓存视图。

## 6. 结论
该接口没有看到直接注入问题，且 integration token 默认无法访问。主要风险是权限挂载过宽，导致具备 `posts:browse` 的后台主体可读取 newsletter 订阅规模与趋势；其次是时间范围缺少上限，存在统计查询成本放大风险。
