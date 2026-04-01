# 接口审计报告

## 1. 审计入口
- 审计函数：`api.stats.postReferrers`
- 路由/URL：`GET /ghost/api/admin/stats/posts/:id/top-referrers`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):173
  - [stats.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/stats.js):309
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | URL Path | post id | 是 | 必填字符串 |
| 查询参数 | `order` | Query string | string | 是 | `free_members/paid_members/mrr` + asc/desc |
| 查询参数 | `limit` | Query string | integer | 是 | 默认 20 |
| 查询参数 | `date_from/date_to/timezone` | Query string | mixed | 是 | 时间范围过滤 |
| 请求头 | `Authorization` | Header | `Ghost <jwt>` | 是 | `stats` 不在 integration allowlist |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):173 注册：`router.get('/stats/posts/:id/top-referrers', mw.authAdminApi, http(api.stats.postReferrers));`
2. integration token 因 `stats` 不在 allowlist 中被拦截。
3. endpoint 在 [stats.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/stats.js):309：
   - 校验 `id` 为 string
   - 允许 `order/limit/date_from/date_to/timezone`
   - 调用 `statsService.api.getReferrersForPost(frame.data.id, frame.options)`
4. `getReferrersForPost()` 在 [posts-stats-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/stats/posts-stats-service.js):288：
   - 校验 `orderField` 仅允许 `free_members/paid_members/mrr`
   - 校验方向 `asc/desc`
   - 构建 free/paid/mrr 三个 referrer CTE
   - 合并 `members_created_events` 和 `members_subscription_created_events` 的 source/referrer_url
   - 按 source 聚合并排序
   - 经过 `normalizeSource()` 做来源归一化后再次排序
   - 返回 `{source, referrer_url, free_members, paid_members, mrr}`

## 4. 漏洞列表

### 漏洞 1: top-referrers 接口暴露单篇内容的来源渠道与转化价值
- 结论：存在
- 漏洞等级：中高
- 漏洞原理：
  该接口不只显示来源域名，还附带该来源带来的 free/paid members 和 MRR。后台会话失陷后，攻击者可以精准识别一篇内容最有效的外部传播渠道。
- 漏洞触发数据流：
  `GET /ghost/api/admin/stats/posts/:id/top-referrers`
  -> `api.stats.postReferrers`
  -> `getReferrersForPost(postId, options)`
  -> free/paid/mrr CTE 聚合
  -> `normalizeSource()`
  -> 返回 referrer 转化榜单
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/posts/64f0post0123456789abcde/top-referrers?order=mrr%20desc&limit=20 HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=...
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Cookie: ghost-admin-api-session=SESSION' \
  'https://target/ghost/api/admin/stats/posts/64f0post0123456789abcde/top-referrers?order=mrr%20desc&limit=20'
```
- 影响：
  可暴露高价值传播渠道、合作平台和外链转化价值。
- 利用前提：
  需要后台权限。
- 现有防护：
  order 字段和方向有白名单校验。
- 绕过/失败原因分析：
  输入校验不能降低数据暴露本身的价值。

### 漏洞 2: 可控 `limit/date range` 叠加多 CTE 聚合，存在明显查询成本面
- 结论：可能存在
- 漏洞等级：中
- 漏洞原理：
  `getReferrersForPost()` 会构建多个 CTE，并在查询后做 source 归一化与再次排序。大 `limit`、宽时间窗口和多次轮询会明显放大查询成本。
- 漏洞触发数据流：
  `limit/date_from/date_to`
  -> `getReferrersForPost(postId, options)`
  -> 3 个 referrer 子查询 + union/all_referrers CTE
  -> normalization + second sort
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/posts/64f0post0123456789abcde/top-referrers?limit=500&date_from=2000-01-01 HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=...
```
- 漏洞利用脚本或命令行：
```bash
curl -i \
  -H 'Cookie: ghost-admin-api-session=SESSION' \
  'https://target/ghost/api/admin/stats/posts/64f0post0123456789abcde/top-referrers?limit=500&date_from=2000-01-01'
```
- 影响：
  可对 analytics 查询面施加较高数据库与应用层处理压力。
- 利用前提：
  需要后台权限。
- 现有防护：
  `limit` 非法时会回退到默认 20，但未见显式最大值上限。
- 绕过/失败原因分析：
  默认值较小，不代表大 limit 被禁止。

## 5. 待验证点
- `limit` 的实际最大有效值。

## 6. 结论
该接口的主要风险是暴露单篇内容最有价值的来源渠道，并存在可被批量放大的复杂查询成本。
