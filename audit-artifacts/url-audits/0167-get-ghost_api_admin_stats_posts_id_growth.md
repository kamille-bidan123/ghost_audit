# 接口审计报告

## 1. 审计入口
- 审计函数：`api.stats.postGrowthStats`
- 路由/URL：`GET /ghost/api/admin/stats/posts/:id/growth`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):174
  - [stats.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/stats.js):345
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | URL Path | post/page id | 是 | 必填字符串 |
| 请求头 | `Authorization` | Header | `Ghost <jwt>` | 是 | `stats` 不在 integration allowlist |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):174 注册：`router.get('/stats/posts/:id/growth', mw.authAdminApi, http(api.stats.postGrowthStats));`
2. integration token 因 `stats` 不在 allowlist 中被拒绝。
3. endpoint 在 [stats.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/stats.js):345：
   - 校验 `id` 为必填 string
   - 调用 `statsService.api.getGrowthStatsForPost(frame.data.id)`
4. `getGrowthStatsForPost()` 在 [posts-stats-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/stats/posts-stats-service.js):400：
   - 查询 `members_created_events` 统计 free members
   - 查询 `members_subscription_created_events` 统计 paid members
   - join `members_paid_subscription_events` 汇总 MRR
   - 返回 `{post_id, free_members, paid_members, mrr}`

## 4. 漏洞列表

### 漏洞 1: 单篇内容 growth 接口暴露精准转化和 MRR 归因数据
- 结论：存在
- 漏洞等级：中高
- 漏洞原理：
  该接口对单个 post/page 返回 free members、paid members 和 MRR，属于高敏感内容经营指标。后台会话一旦失陷，攻击者可逐篇测量内容的真实商业表现。
- 漏洞触发数据流：
  `GET /ghost/api/admin/stats/posts/:id/growth`
  -> `api.stats.postGrowthStats`
  -> `statsService.getGrowthStatsForPost(postId)`
  -> 3 路 SQL 聚合
  -> `{free_members, paid_members, mrr}`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/posts/64f0post0123456789abcde/growth HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=...
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Cookie: ghost-admin-api-session=SESSION' \
  'https://target/ghost/api/admin/stats/posts/64f0post0123456789abcde/growth'
```
- 影响：
  可暴露单篇高价值内容的真实转化和收入归因。
- 利用前提：
  需要后台会话或 staff token。
- 现有防护：
  integration token 被拦截。
- 绕过/失败原因分析：
  风险主要在后台数据敏感性。

### 漏洞 2: 该接口为单请求多聚合查询，易被批量枚举放大
- 结论：可能存在
- 漏洞等级：中
- 漏洞原理：
  每次请求至少触发三类聚合查询。若攻击者对大量 post ID 轮询，可对数据库施加稳定压力。
- 漏洞触发数据流：
  `id`
  -> `getGrowthStatsForPost(id)`
  -> free_members query
  -> paid_members query
  -> mrr join query
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/posts/64f0post0123456789abcde/growth HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=...
```
- 漏洞利用脚本或命令行：
```bash
for id in 64f0post1 64f0post2 64f0post3; do
  curl -s -H 'Cookie: ghost-admin-api-session=SESSION' \
    "https://target/ghost/api/admin/stats/posts/$id/growth" >/dev/null
done
```
- 影响：
  可形成查询型 DoS 或后台分析面压测。
- 利用前提：
  需要后台权限和大量可枚举 post IDs。
- 现有防护：
  仅有 `id` 类型校验。
- 绕过/失败原因分析：
  string 校验不等于访问频率或成本控制。

## 5. 待验证点
- post/page 不存在时的响应路径和缓存行为。

## 6. 结论
该接口暴露单篇内容的高价值增长指标，并存在被批量枚举放大的查询成本风险。
