# 接口审计报告

## 1. 审计入口
- 审计函数：`api.stats.postStats`
- 路由/URL：`GET /ghost/api/admin/stats/posts/:id/stats`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):165
  - [stats.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/stats.js):373
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | URL Path | post/page id | 是 | 必填字符串 |
| 请求头 | `Authorization` | Header | `Ghost <jwt>` | 是 | `stats` 不在 integration allowlist |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):165 注册：`router.get('/stats/posts/:id/stats', mw.authAdminApi, http(api.stats.postStats));`
2. integration token 因 `stats` 不在 allowlist 中被拦截。
3. endpoint 在 [stats.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/stats.js):373：
   - 校验 `id` 为必填 string
   - 调用 `statsService.api.getPostStats(frame.data.id)`
4. `getPostStats()` 在 [posts-stats-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/stats/posts-stats-service.js):1116：
   - 查询 `posts` + `emails` 获取 `uuid/published_at/email_count/opened_count`
   - 调用 `_getMemberAttributionCounts([postId])`
   - 计算 `member_delta/free_members/paid_members/open_rate`
   - 若 Tinybird 可用，调用 `tinybirdClient.fetch('api_top_pages', {post_uuid, dateFrom})` 获取 visitors
   - 返回单条综合统计对象

## 4. 漏洞列表

### 漏洞 1: 综合 post analytics 接口暴露邮件、转化和访问量全量指标
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  该接口把邮件投递指标、成员归因和访问量汇总到一个响应中，是单篇内容最完整的 analytics 视图之一。后台会话失陷后，攻击者可直接读取高价值内容的全链路表现。
- 漏洞触发数据流：
  `GET /ghost/api/admin/stats/posts/:id/stats`
  -> `api.stats.postStats`
  -> `getPostStats(postId)`
  -> posts/emails query + attribution query + Tinybird query
  -> response `{recipient_count, opened_count, open_rate, member_delta, visitors, ...}`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/posts/64f0post0123456789abcde/stats HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=...
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Cookie: ghost-admin-api-session=SESSION' \
  'https://target/ghost/api/admin/stats/posts/64f0post0123456789abcde/stats'
```
- 影响：
  可暴露单篇内容从邮件到访问再到转化的完整表现。
- 利用前提：
  需要后台权限。
- 现有防护：
  integration token 被拒绝。
- 绕过/失败原因分析：
  风险主要来自数据敏感度高、聚合维度全。

### 漏洞 2: 同时依赖数据库和 Tinybird，易被批量调用放大后端与外部分析成本
- 结论：可能存在
- 漏洞等级：中
- 漏洞原理：
  每次调用至少涉及数据库查询与可选 Tinybird fetch。对大量内容逐一轮询时，会同时消耗本地 DB 和外部 analytics 服务资源。
- 漏洞触发数据流：
  `id`
  -> `getPostStats(postId)`
  -> posts/emails query
  -> `_getMemberAttributionCounts([id])`
  -> `tinybirdClient.fetch('api_top_pages', ...)`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/stats/posts/64f0post0123456789abcde/stats HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=...
```
- 漏洞利用脚本或命令行：
```bash
for id in 64f0post1 64f0post2 64f0post3; do
  curl -s -H 'Cookie: ghost-admin-api-session=SESSION' \
    "https://target/ghost/api/admin/stats/posts/$id/stats" >/dev/null
done
```
- 影响：
  可形成后端与外部分析双重查询压力。
- 利用前提：
  需要后台权限；Tinybird 启用时影响更大。
- 现有防护：
  Tinybird 不可用时 visitors 降级为 0。
- 绕过/失败原因分析：
  降级逻辑不能缓解数据库侧成本。

## 5. 待验证点
- `tinybirdClient.fetch('api_top_pages')` 对单 UUID 查询的缓存和速率限制。

## 6. 结论
这是单篇内容最敏感的综合 analytics 接口之一，既有高价值数据暴露，也有被批量轮询放大的查询成本问题。
