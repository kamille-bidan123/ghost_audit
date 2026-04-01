# 接口审计报告

## 1. 审计入口
- 审计函数：`api.stats.referrersHistory`
- 路由/URL：`GET /ghost/api/admin/stats/referrers`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):164
  - [stats.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/stats.js):64
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | Header | `Ghost <jwt>` | 是 | `stats` 不在 integration allowlist |
| Cookie | `ghost-admin-api-session` | Header | session cookie | 是 | 后台会话模式 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):164 注册：`router.get('/stats/referrers', mw.authAdminApi, http(api.stats.referrersHistory));`
2. integration token 因 `stats` 不在 allowlist 中被拦截。
3. endpoint 在 [stats.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/stats.js):64：
   - 使用 `permissions: {docName:'posts', method:'browse'}`
   - 调用 `statsService.api.getReferrersHistory()`
4. `StatsService.getReferrersHistory()` 代理到 [referrers-stats-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/stats/referrers-stats-service.js):119 的 `getReferrersHistory()`。
5. `getReferrersHistory()`：
   - 从 `members_subscription_created_events` 聚合近 90 天 paid conversions
   - 从 `members_created_events` 聚合近 90 天 signups
   - 以 source + date 合并结果
   - 返回 `{source, signups, paid_conversions, date}`

## 4. 漏洞列表

### 漏洞 1: referrers 历史接口暴露站点近 90 天来源渠道和转化趋势
- 结论：存在
- 漏洞等级：中高
- 漏洞原理：
  该接口返回按来源渠道拆分的近 90 天注册与付费转化历史，是典型增长分析数据。后台会话失陷后，攻击者可借此识别最有效的获客渠道。
- 漏洞触发数据流：
  `GET /ghost/api/admin/stats/referrers`
  -> `api.stats.referrersHistory`
  -> `statsService.getReferrersHistory()`
  -> `ReferrersStatsService.fetchAllSignupSources() + fetchAllPaidConversionSources()`
  -> 合并并返回历史数据
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/referrers HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=...
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Cookie: ghost-admin-api-session=SESSION' \
  'https://target/ghost/api/admin/stats/referrers'
```
- 影响：
  可暴露增长来源、渠道效果和近期获客变化趋势。
- 利用前提：
  需要后台权限。
- 现有防护：
  integration token 被拒绝。
- 绕过/失败原因分析：
  风险主要来自运营情报价值。

### 漏洞 2: 近 90 天全量聚合查询存在固定成本，适合被重复调用放大
- 结论：可能存在
- 漏洞等级：中
- 漏洞原理：
  `fetchAllSignupSources()` 与 `fetchAllPaidConversionSources()` 都会对近 90 天事件做 group by 聚合。虽然无可控时间窗口，但固定的较大扫描范围让该接口具备稳定查询成本，可被频繁调用放大。
- 漏洞触发数据流：
  request
  -> `getReferrersHistory()`
  -> `fetchAllPaidConversionSources()` group by 90-day window
  -> `fetchAllSignupSources()` group by 90-day window
  -> in-memory merge + sort
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/referrers HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=...
```
- 漏洞利用脚本或命令行：
```bash
seq 1 20 | xargs -I{} -n1 -P10 curl -s \
  -H 'Cookie: ghost-admin-api-session=SESSION' \
  'https://target/ghost/api/admin/stats/referrers' >/dev/null
```
- 影响：
  可形成 analytics 查询型 DoS，尤其在事件量大的站点上。
- 利用前提：
  需要后台权限。
- 现有防护：
  stats endpoint 有缓存封装，但是否实际启用依赖部署配置。
- 绕过/失败原因分析：
  若缓存未启用或频繁失效，固定窗口聚合成本仍在。

## 5. 待验证点
- 当前部署是否默认启用 stats cache。

## 6. 结论
该接口的主要风险是近 90 天 referrer 渠道与转化历史暴露，以及固定窗口聚合带来的可重复查询成本。
