# 接口审计报告

## 1. 审计入口
- 审计函数：`api.stats.topSourcesGrowth`
- 路由/URL：`GET /ghost/api/admin/stats/top-sources-growth`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js` -> `ghost/core/core/server/api/endpoints/stats.js` -> `ghost/core/core/server/services/stats/referrers-stats-service.js`
- 认证要求：`mw.authAdminApi`；需要后台 session 或 staff/admin token。integration token 被 `tokenPermissionCheck` 拒绝。

## 2. 外部输入列表
| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
| --- | --- | --- | --- | --- | --- |
| 查询参数 | `order` | Querystring | 字符串 | 是 | 默认 `signups desc` |
| 查询参数 | `limit` | Querystring | 数值/字符串 | 是 | 默认 50 |
| 查询参数 | `date_from` | Querystring | `YYYY-MM-DD` | 是 | 可选 |
| 查询参数 | `date_to` | Querystring | `YYYY-MM-DD` | 是 | 可选 |
| 查询参数 | `timezone` | Querystring | 时区字符串 | 是 | 可选 |
| 查询参数 | `member_status` | Querystring | 字符串 | 是 | endpoint 接受，但 service 未使用 |
| 认证凭据 | Session / Staff Token / Admin Token | Header/Cookie | Cookie / `Authorization` | 是 | integration token 被拒绝 |

## 3. 数据流分析
1. 路由定义位于 `ghost/core/core/server/web/api/endpoints/admin/routes.js`：
   `router.get('/stats/top-sources-growth', mw.authAdminApi, http(api.stats.topSourcesGrowth));`
2. `mw.authAdminApi` 完成后台认证；integration token 因 `stats` 不在 allowlist 中被拒绝。
3. endpoint 位于 `ghost/core/core/server/api/endpoints/stats.js` 的 `topSourcesGrowth`：
   - 接受 `order/limit/date_from/date_to/timezone/member_status`
   - 权限声明为 `permissions: {docName: 'posts', method: 'browse'}`
   - 使用 `statsService.cache`
   - `query(frame)` 调用 `statsService.api.getTopSourcesWithRange(frame.options)`
4. `ghost/core/core/server/services/stats/stats-service.js` 的 `getTopSourcesWithRange(options)` 直接委托 `referrers.getTopSourcesWithRange(options)`。
5. `ghost/core/core/server/services/stats/referrers-stats-service.js` 的 `getTopSourcesWithRange(options)`：
   - 默认 `order='signups desc'`、`limit=50`
   - 并行调用 `fetchMemberCountsBySource(options)` 与 `fetchMrrSourcesWithRange(options)`
6. `fetchMemberCountsBySource(options)`：
   - 通过 `getDateBoundaries(options)` 生成 UTC 时间边界
   - 查询 `members_created_events` 统计未在同窗内转为付费的免费注册
   - 查询 `members_subscription_created_events` 统计付费转化
   - 以 `source` 合并两组结果
7. `fetchMrrSourcesWithRange(options)`：
   - 联结 `members_subscription_created_events` 与 `members_paid_subscription_events`
   - 统计各来源的正向 `mrr_delta`
8. 结果在应用层：
   - 使用 `normalizeSource(...)` 把一批常见来源归并为标准展示名，如 `x.com -> Twitter`、空值 -> `Direct`
   - 按 `order` 的字段选择排序
   - 代码注释写“Always sort in descending order”，实际忽略 `asc/desc` 方向
   - 最后按 `limit` 截断
9. 输出敏感点：
   - 来源渠道 `source`
   - 各来源的 `signups / paid_conversions / mrr`

## 4. 漏洞列表

### 漏洞 1: 渠道增长与 MRR 归因数据对具备 `posts:browse` 权限的后台主体可见
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  接口返回的是来源渠道级别的增长、付费转化和营收归因，不属于普通文章数据；但权限仍挂在 `posts:browse`。因此拥有文章浏览权限的后台主体可查询完整渠道表现。
- 漏洞触发数据流：
  `GET /ghost/api/admin/stats/top-sources-growth` -> `api.stats.topSourcesGrowth` -> `statsService.getTopSourcesWithRange` -> `referrersStatsService.fetchMemberCountsBySource + fetchMrrSourcesWithRange` -> 归并与排序。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/top-sources-growth?order=mrr%20desc&limit=20&date_from=2026-01-01&date_to=2026-03-31 HTTP/1.1
Host: example.com
Cookie: ghost-admin-api-session=...
```
- 漏洞利用脚本或命令行：
```bash
curl -i \
  -H "Cookie: ghost-admin-api-session=$SESSION" \
  "https://example.com/ghost/api/admin/stats/top-sources-growth?order=mrr%20desc&limit=20&date_from=2026-01-01&date_to=2026-03-31"
```
- 影响：
  泄露渠道效果、转化效率和营收贡献，业务敏感度高。
- 利用前提：
  需要后台身份。
- 现有防护：
  integration token 无法访问；需要后台 session/staff/admin token。
- 绕过/失败原因分析：
  不是认证绕过，而是统计权限绑定过宽。

### 漏洞 2: 排序语义与输入不一致，`order` 方向被忽略
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  `getTopSourcesWithRange` 只取 `const [field] = order.split(' ')`，后续排序逻辑固定“最高到最低”，完全忽略 `asc/desc` 方向。调用方可传任意方向值，但服务不会按预期执行，且缓存键会因不同 `order` 字符串而分裂。
- 漏洞触发数据流：
  `order` -> endpoint cache key -> `referrersStatsService.getTopSourcesWithRange` -> 只解析字段、不解析方向 -> 固定降序排序。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/top-sources-growth?order=source%20asc&limit=10 HTTP/1.1
Host: example.com
Cookie: ghost-admin-api-session=...
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H "Cookie: ghost-admin-api-session=$SESSION" \
  "https://example.com/ghost/api/admin/stats/top-sources-growth?order=source%20asc&limit=10"
```
- 影响：
  会造成缓存碎片、接口行为与文档不一致，以及运维排障上的误判。
- 利用前提：
  需要后台身份。
- 现有防护：
  无显式防护。
- 绕过/失败原因分析：
  更偏语义和成本问题，但代码事实明确。

### 漏洞 3: `member_status` 参数被接受但未使用，易造成错误安全假设
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  endpoint 允许 `member_status` 并把它写进缓存键，但 `referrers-stats-service.js` 的 `getTopSourcesWithRange/fetchMemberCountsBySource/fetchMrrSourcesWithRange` 全程没有消费该参数。调用方可能误以为自己在查询特定 member status 的渠道增长，实际拿到的是全量结果。
- 漏洞触发数据流：
  `member_status` -> endpoint `generateCacheKeyData` -> service 忽略该参数 -> 返回未过滤结果。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/top-sources-growth?member_status=paid&order=signups%20desc HTTP/1.1
Host: example.com
Cookie: ghost-admin-api-session=...
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H "Cookie: ghost-admin-api-session=$SESSION" \
  "https://example.com/ghost/api/admin/stats/top-sources-growth?member_status=paid&order=signups%20desc"
```
- 影响：
  主要是错误的数据隔离预期与缓存碎片化，不是直接越权。
- 利用前提：
  需要后台身份。
- 现有防护：
  无。
- 绕过/失败原因分析：
  代码路径中没有任何对 `member_status` 的使用。

### 漏洞 4: 大时间窗下的多表聚合可能带来统计查询成本压力
- 结论：可能存在
- 漏洞等级：低
- 漏洞原理：
  接口会对 `members_created_events`、`members_subscription_created_events`、`members_paid_subscription_events` 做多次聚合和联结，并在应用层归并/归一化来源。若传入极长时间窗和大 `limit`，将增加数据库和应用层处理成本。
- 漏洞触发数据流：
  `date_from/date_to/limit` -> `fetchMemberCountsBySource` + `fetchMrrSourcesWithRange` -> 应用层 Map 聚合和 normalizeSource -> `slice(limit)`。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/top-sources-growth?limit=1000&date_from=2018-01-01&date_to=2026-04-01 HTTP/1.1
Host: example.com
Cookie: ghost-admin-api-session=...
```
- 漏洞利用脚本或命令行：
```bash
curl -i \
  -H "Cookie: ghost-admin-api-session=$SESSION" \
  "https://example.com/ghost/api/admin/stats/top-sources-growth?limit=1000&date_from=2018-01-01&date_to=2026-04-01"
```
- 影响：
  可能引起慢查询和 stats 响应退化。
- 利用前提：
  需要后台身份。
- 现有防护：
  `statsService.cache` 可缓解重复请求。
- 绕过/失败原因分析：
  当前缺少范围限制，但是否足以形成实质性拒绝服务仍需运行态验证。

## 5. 待验证点
- 建议继续确认相关 attribution 事件表是否有按 `created_at/referrer_source/member_id` 的复合索引。
- 需要运行态验证 `order=source asc` 和 `order=source desc` 是否确实返回同向结果。

## 6. 结论
该接口的主要问题是：高价值渠道增长和 MRR 归因数据对 `posts:browse` 权限开放，同时存在两个明显的实现偏差，`order` 方向被忽略、`member_status` 参数被接受但未生效。注入风险不明显，重点仍是数据暴露与统计成本。
