# 接口审计报告

## 1. 审计入口
- 审计函数：`api.stats.subscriptions`
- 路由/URL：`GET /ghost/api/admin/stats/subscriptions`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):163
  - [stats.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/stats.js):54
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | Header | `Ghost <jwt>` | 是 | integration token 不在 stats allowlist |
| Cookie | `ghost-admin-api-session` | Header | session cookie | 是 | 后台会话模式 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):163 注册：`router.get('/stats/subscriptions', mw.authAdminApi, http(api.stats.subscriptions));`
2. `tokenPermissionCheck` 在 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js):41 仅 allowlist 特定资源名。`stats` 不在 allowlist 中，因此 integration token 在路由层会被拒绝。
3. endpoint 在 [stats.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/stats.js):54：
   - 使用 `permissions: {docName:'members', method:'browse'}`
   - 调用 `statsService.api.getSubscriptionCountHistory()`
4. `StatsService.getSubscriptionCountHistory()` 在 [stats-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/stats/stats-service.js):46：
   - 代理到 `SubscriptionStatsService.getSubscriptionHistory()`
5. `SubscriptionStatsService.getSubscriptionHistory()` 在 [subscription-stats-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/stats/subscription-stats-service.js):14：
   - 聚合 `members_paid_subscription_events`
   - 计算按 `tier` 和 `cadence` 维度的 `positive_delta`、`negative_delta`、`signups`、`cancellations`、`count`
   - 返回 `meta.cadences`、`meta.tiers`、`meta.totals`

## 4. 漏洞列表

### 漏洞 1: 订阅统计接口暴露高敏感经营指标
- 结论：存在
- 漏洞等级：中高
- 漏洞原理：
  即使 integration token 默认不可达，该接口仍向拥有后台会话或 staff token 的调用方暴露按 tier/cadence 细分的订阅增长、取消和当前总量。这些数据对营收和产品策略都高度敏感。
- 漏洞触发数据流：
  `GET /ghost/api/admin/stats/subscriptions`
  -> `mw.authAdminApi`
  -> `api.stats.subscriptions`
  -> `statsService.getSubscriptionCountHistory()`
  -> `SubscriptionStatsService.getSubscriptionHistory()`
  -> response 包含 `signups/cancellations/count/meta.totals`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/subscriptions HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=...
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Cookie: ghost-admin-api-session=SESSION' \
  'https://target/ghost/api/admin/stats/subscriptions'
```
- 影响：
  可泄露按 tier 和周期拆分的订阅经营面，帮助攻击者选择更高价值的 tiers 或营销面进行攻击。
- 利用前提：
  需要 staff token 或后台会话。
- 现有防护：
  integration token 被 `tokenPermissionCheck` 拦截。
- 绕过/失败原因分析：
  这不是匿名暴露问题，而是后台最小权限不足时的数据过度可见。

### 漏洞 2: 聚合查询复杂，存在查询型 DoS 面
- 结论：可能存在
- 漏洞等级：中
- 漏洞原理：
  该接口会 join 多张 Stripe 和 products 表，并按日期、tier、cadence 聚合，随后在应用层重建历史序列。对订阅事件量大的站点，这类请求有明显查询成本。
- 漏洞触发数据流：
  request
  -> `getSubscriptionHistory()`
  -> `fetchAllSubscriptionDeltas()` 多表 join/group by
  -> `fetchSubscriptionCounts()`
  -> in-memory 历史序列重建
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/subscriptions HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=...
```
- 漏洞利用脚本或命令行：
```bash
seq 1 20 | xargs -I{} -n1 -P10 curl -s \
  -H 'Cookie: ghost-admin-api-session=SESSION' \
  'https://target/ghost/api/admin/stats/subscriptions' >/dev/null
```
- 影响：
  可增加数据库与应用层 CPU 压力，形成后台查询型 DoS。
- 利用前提：
  需要具备后台访问权限，且站点订阅数据较大。
- 现有防护：
  stats 层有缓存接口封装，但是否实际开启依赖 `hostSettings:statsCache:enabled`。
- 绕过/失败原因分析：
  若缓存未启用或命中率低，聚合查询成本仍在。

## 5. 待验证点
- staff token 是否默认可以访问该接口。
- stats cache 在当前部署中是否默认启用。

## 6. 结论
该接口的主要风险是高敏感订阅经营指标暴露和聚合查询成本。相比前几组接口，它的授权边界更合理，但数据价值依然很高。
