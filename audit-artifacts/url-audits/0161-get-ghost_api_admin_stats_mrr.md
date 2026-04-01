# 接口审计报告

## 1. 审计入口
- 审计函数：`api.stats.mrr`
- 路由/URL：`GET /ghost/api/admin/stats/mrr`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L162)
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | integration token 会被拒绝 |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |
| 查询参数 | `date_from` | `req.query.date_from` | date/string | 是 | 历史起点 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L162) 注册为 `GET /ghost/api/admin/stats/mrr`。
2. endpoint 权限同样挂在 `members.browse`，见 [stats.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/stats.js#L30)。
3. `query(frame)` 调用 `statsService.api.getMRRHistory({dateFrom})`。
4. `MrrStatsService.fetchAllDeltas()` 会从 `members_paid_subscription_events` 按日期和 currency 聚合所有 `mrr_delta`，起点由 `date_from` 控制，见 [mrr-stats-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/stats/mrr-stats-service.js#L40)。
5. `getHistory()` 同时返回逐日逐币种 MRR 曲线和 `meta.totals` 当前 MRR 汇总，见 [mrr-stats-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/stats/mrr-stats-service.js#L63)。

## 4. 漏洞列表

### 漏洞 1: MRR 历史与当前总额绑定在 `members.browse` 权限下
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  MRR 是最高价值经营指标之一，但这个接口只要求 `members.browse`。这意味着任何拥有成员浏览权限的后台身份都可能读取收入曲线和当前 MRR 汇总，不符合最小权限原则。
- 漏洞触发数据流：
  `GET /ghost/api/admin/stats/mrr`
  -> `permissions {docName:'members', method:'browse'}`
  -> `statsService.getMRRHistory`
  -> `MrrStatsService.getHistory`
  -> 返回 `data + meta.totals`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/mrr HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=<valid-session>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Cookie: ghost-admin-api-session=<valid-session>' \
  'https://target/ghost/api/admin/stats/mrr'
```
- 影响：
  暴露站点收入走势和当前 MRR，总体商业敏感性很高。
- 利用前提：
  需要具备 `members.browse` 权限。
- 现有防护：
  integration token 拒绝；后台权限系统。
- 修复建议：
  将 MRR 拆分为独立经营指标权限，而不是复用成员浏览权限。

### 漏洞 2: 无界 `date_from` 会扩大历史聚合成本
- 结论：可能存在
- 漏洞等级：低
- 漏洞原理：
  `date_from` 没有最小时间窗口限制，攻击者可以强制系统扫描更长历史区间的 `members_paid_subscription_events` 并返回更大结果集。
- 漏洞触发数据流：
  `GET /ghost/api/admin/stats/mrr?date_from=2000-01-01`
  -> `api.stats.mrr`
  -> `MrrStatsService.fetchAllDeltas(dateFrom)`
  -> 历史聚合与结果构建
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/mrr?date_from=2000-01-01 HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=<valid-session>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Cookie: ghost-admin-api-session=<valid-session>' \
  'https://target/ghost/api/admin/stats/mrr?date_from=2000-01-01'
```
- 影响：
  会增加数据库扫描和响应体积。
- 利用前提：
  需要具备 `members.browse` 权限。
- 现有防护：
  接口缓存。
- 修复建议：
  增加允许查询的最大历史窗口。

## 5. 待验证点
- 需要确认哪些角色实际上持有 `members.browse`，以评估最小权限问题的真实暴露面。

## 6. 结论
该接口最大的风险不是代码注入，而是经营指标暴露和无界历史查询成本。
