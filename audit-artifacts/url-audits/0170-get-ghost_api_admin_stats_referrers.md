# 接口审计报告

## 1. 审计入口
- 审计函数：`api.stats.referrersHistory`
- 路由/URL：`GET /ghost/api/admin/stats/referrers`
- 文件位置：`ghost/core/core/server/web/api/endpoints/admin/routes.js` -> `ghost/core/core/server/api/endpoints/stats.js` -> `ghost/core/core/server/services/stats/referrers-stats-service.js`
- 认证要求：`mw.authAdminApi`；需要后台 session 或 staff/admin token。integration token 被 `ghost/core/core/server/web/api/endpoints/admin/middleware.js` 的 `tokenPermissionCheck` 拒绝，因为 `stats` 不在 allowlist 中。

## 2. 外部输入列表
| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
| --- | --- | --- | --- | --- | --- |
| 认证凭据 | Session / Staff Token / Admin Token | Header/Cookie | Cookie / `Authorization` | 是 | 无额外 query/body 输入 |

## 3. 数据流分析
1. 路由定义位于 `ghost/core/core/server/web/api/endpoints/admin/routes.js`：
   `router.get('/stats/referrers', mw.authAdminApi, http(api.stats.referrersHistory));`
2. `mw.authAdminApi` 中间件链位于 `ghost/core/core/server/web/api/endpoints/admin/middleware.js`：
   `authenticateAdminApi` -> `authorizeAdminApi` -> `updateUserLastSeen` -> `cors` -> `adminSSLAndHostRedirect` -> `prettyUrls` -> `tokenPermissionCheck`。
3. `tokenPermissionCheck` 仅 allowlist `site/posts/pages/.../search-index` 等 entity，不包括 `stats`，所以 integration token 无法访问本接口。
4. endpoint 位于 `ghost/core/core/server/api/endpoints/stats.js` 的 `referrersHistory`：
   - `permissions: {docName: 'posts', method: 'browse'}`
   - 使用 `statsService.cache`
   - `query()` 直接调用 `statsService.api.getReferrersHistory()`
5. `ghost/core/core/server/services/stats/stats-service.js` 的 `getReferrersHistory()` 直接委托给 `referrers.getReferrersHistory()`。
6. `ghost/core/core/server/services/stats/referrers-stats-service.js` 的 `getReferrersHistory()`：
   - 查询 `fetchAllPaidConversionSources()`：从 `members_subscription_created_events` 聚合近 90 天 `referrer_source` 和 `paid_conversions`
   - 查询 `fetchAllSignupSources()`：从 `members_created_events` 聚合近 90 天 `referrer_source` 和 `signups`
   - 在应用层以 `source + date` 合并两组结果
   - 返回 `data: [{date, source, signups, paid_conversions}]`
7. 查询成本特征：
   - 两条历史聚合查询都固定只看最近 90 天
   - `DATE(created_at)` 聚合并按 `date, referrer_source` 分组
8. 输出敏感点：
   - 近 90 天来源渠道级别的日注册数和日付费转化数

## 4. 漏洞列表

### 漏洞 1: 来源渠道注册/付费转化趋势对具备 `posts:browse` 权限的后台主体可见
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  本接口的访问控制挂在 `posts:browse`，但实际返回的是 members attribution 事件的来源趋势。任何拥有文章浏览权限的后台主体，都可以按天查看渠道层面的注册与付费转化走势。
- 漏洞触发数据流：
  `GET /ghost/api/admin/stats/referrers` -> `mw.authAdminApi` -> `api.stats.referrersHistory` -> `statsService.getReferrersHistory` -> `referrersStatsService.fetchAllSignupSources + fetchAllPaidConversionSources`。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/referrers HTTP/1.1
Host: example.com
Cookie: ghost-admin-api-session=...
Accept: application/json
```
- 漏洞利用脚本或命令行：
```bash
curl -i \
  -H "Cookie: ghost-admin-api-session=$SESSION" \
  "https://example.com/ghost/api/admin/stats/referrers"
```
- 影响：
  暴露近 90 天渠道增长和付费转化节奏，属于运营情报泄露。
- 利用前提：
  需要后台身份。
- 现有防护：
  integration token 默认不可访问；需要后台 session/staff/admin token。
- 绕过/失败原因分析：
  不是未授权访问，而是权限面覆盖了运营统计。

### 漏洞 2: 大量来源维度会放大分组结果集，但时间窗被固定在 90 天内
- 结论：可能存在
- 漏洞等级：低
- 漏洞原理：
  虽然接口没有用户可控参数，但它会按 `date + referrer_source` 返回全部组合结果。如果来源维度极多，近 90 天的数据集可能仍然较大。不过查询窗已被硬编码限制为近 90 天，成本风险相对受控。
- 漏洞触发数据流：
  `GET /stats/referrers` -> 两条 90 天聚合查询 -> 应用层合并为完整时间线。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/referrers HTTP/1.1
Host: example.com
Cookie: ghost-admin-api-session=...
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H "Cookie: ghost-admin-api-session=$SESSION" \
  "https://example.com/ghost/api/admin/stats/referrers"
```
- 影响：
  在高来源基数站点上可能增加响应体大小与前端处理成本。
- 利用前提：
  需要后台身份。
- 现有防护：
  时间窗固定 90 天；可命中 `statsService.cache`。
- 绕过/失败原因分析：
  由于没有用户可控时间范围，这个接口的成本风险低于其他 stats 接口。

## 5. 待验证点
- 建议运行态确认 `statsService.cache` 的 TTL，判断趋势数据是否会长期缓存。
- 应进一步核实这些 attribution 事件表的索引覆盖情况，评估在大站点上的稳定性。

## 6. 结论
该接口没有明显注入面，且 integration token 默认无法访问。主要风险是把高价值来源趋势数据暴露给具备 `posts:browse` 的后台主体；查询成本相对可控，因为时间窗被硬编码为近 90 天。
