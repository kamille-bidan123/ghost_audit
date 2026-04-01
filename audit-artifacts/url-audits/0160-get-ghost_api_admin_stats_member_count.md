# 接口审计报告

## 1. 审计入口
- 审计函数：`api.stats.memberCountHistory`
- 路由/URL：`GET /ghost/api/admin/stats/member_count`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L161)
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | integration token 会被拒绝 |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |
| 查询参数 | `date_from` | `req.query.date_from` | date/string | 是 | 历史起点 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js#L161) 注册为 `GET /ghost/api/admin/stats/member_count`。
2. 该 endpoint 的权限不是 `stats.browse`，而是显式绑定到 `members.browse`，见 [stats.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/stats.js#L6)。
3. `query(frame)` 将 `date_from` 映射为 `statsService.api.getMemberCountHistory({dateFrom})`。
4. `MembersStatsService.fetchAllStatusDeltas()` 会从 `members_status_events` 按天聚合所有状态变更，起点由 `date_from` 决定，见 [members-stats-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/stats/members-stats-service.js#L39)。
5. 如果传入 `date_from`，`getCountHistory()` 会进入 `_generateCompleteRange(...)`，从 `startDate` 一直循环到今天并逐日填充结果，见 [members-stats-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/stats/members-stats-service.js#L77) 与 [members-stats-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/stats/members-stats-service.js#L103)。
6. 返回数据不仅包含每日曲线，还在 `meta.totals` 中给出当前 `paid/free/comped` 总量。

## 4. 漏洞列表

### 漏洞 1: `date_from` 可触发超长时间序列填充，形成应用层放大 DoS
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  只要调用者提供 `date_from`，服务端就会走 `_generateCompleteRange()`，从起始日期循环到今天，哪怕中间没有任何事件也会逐日推入结果数组。极早的 `date_from` 会直接扩大 CPU、内存和响应体积。
- 漏洞触发数据流：
  `GET /ghost/api/admin/stats/member_count?date_from=1900-01-01`
  -> `api.stats.memberCountHistory`
  -> `statsService.getMemberCountHistory`
  -> `MembersStatsService.getCountHistory`
  -> `_generateCompleteRange(rows, totals, startDate, today)`
  -> 按天循环填充到今天
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/member_count?date_from=1900-01-01 HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=<valid-session>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Cookie: ghost-admin-api-session=<valid-session>' \
  'https://target/ghost/api/admin/stats/member_count?date_from=1900-01-01'
```
- 影响：
  可显著放大 CPU、内存和响应体积，影响后台 API 可用性。
- 利用前提：
  需要具备 `members.browse` 的后台身份。
- 现有防护：
  仅后台鉴权；接口缓存。
- 修复建议：
  对 `date_from` 做最早时间窗口限制，例如最多允许近 365 或 730 天。

### 漏洞 2: 会员规模与状态分布挂在 `members.browse` 权限下，最小权限边界偏宽
- 结论：可能存在
- 漏洞等级：低
- 漏洞原理：
  该接口返回 paid/free/comped 历史和当前 totals，属于较高价值运营指标，但权限只要求 `members.browse`。如果某些 staff/token 拥有成员浏览权但不应接触整体经营统计，则这会造成最小权限偏宽。
- 漏洞触发数据流：
  `GET /ghost/api/admin/stats/member_count`
  -> `permissions {docName:'members', method:'browse'}`
  -> 返回 `data + meta.totals`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/member_count HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=<valid-session>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Cookie: ghost-admin-api-session=<valid-session>' \
  'https://target/ghost/api/admin/stats/member_count'
```
- 影响：
  泄露站点会员规模与状态结构。
- 利用前提：
  需要具备 `members.browse` 权限。
- 现有防护：
  integration token 拒绝；后台权限系统。
- 修复建议：
  将经营统计从一般成员浏览权限中拆分为更细粒度 capability。

## 5. 待验证点
- 需要运行态确认缓存命中策略能否缓解超长时间窗口请求。

## 6. 结论
该接口的核心问题是无界 `date_from` 带来的时间序列放大，以及经营统计与成员浏览权限的耦合过宽。
