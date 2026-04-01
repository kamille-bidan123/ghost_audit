# 接口审计报告

## 1. 审计入口
- 审计函数：`api.stats.postsMemberCounts`
- 路由/URL：`POST /ghost/api/admin/stats/posts-member-counts`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):177
  - [stats.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/stats.js):454
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求体 | `postIds` | JSON body | array<string> | 是 | 必填，目标 post/page ID 集合 |
| 请求头 | `Authorization` | Header | `Ghost <jwt>` | 是 | `stats` 不在 integration allowlist |
| Cookie | `ghost-admin-api-session` | Header | session cookie | 是 | 后台会话模式 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):177 注册：`router.post('/stats/posts-member-counts', mw.authAdminApi, http(api.stats.postsMemberCounts));`
2. `tokenPermissionCheck` 只 allowlist 固定资源名；`stats` 不在 allowlist 中，因此 integration token 在路由层会被拒绝。
3. endpoint 在 [stats.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/stats.js):454：
   - 校验 `postIds` 为必填数组
   - 使用 `permissions: {docName:'posts', method:'browse'}`
   - 调用 `statsService.api.getPostsMemberCounts(frame.data.postIds)`
4. `StatsService.getPostsMemberCounts()` 代理到 [posts-stats-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/stats/posts-stats-service.js):1474 的 `getPostsMemberCounts(postIds)`。
5. `getPostsMemberCounts()`：
   - 调用 `_getMemberAttributionCounts(postIds, options)`
   - 将结果转换成 `{post_id: {free_members, paid_members}}` map
6. 这意味着一次请求可批量读取多篇文章/页面的转化成员计数。

## 4. 漏洞列表

### 漏洞 1: 批量 member attribution 接口暴露多篇内容的转化数据
- 结论：存在
- 漏洞等级：中高
- 漏洞原理：
  虽然 integration token 默认不可达，但该接口允许后台会话或 staff token 一次性读取多篇内容的 `free_members/paid_members` 归因计数，属于明显的经营分析数据。
- 漏洞触发数据流：
  `POST /ghost/api/admin/stats/posts-member-counts`
  -> `api.stats.postsMemberCounts`
  -> `statsService.getPostsMemberCounts(postIds)`
  -> `PostsStatsService._getMemberAttributionCounts(postIds)`
  -> 返回批量成员归因 map
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/stats/posts-member-counts HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=...
Content-Type: application/json

{
  "postIds": ["64f0post1", "64f0post2", "64f0page3"]
}
```
- 漏洞利用脚本或命令行：
```bash
curl -s -X POST \
  -H 'Cookie: ghost-admin-api-session=SESSION' \
  -H 'Content-Type: application/json' \
  'https://target/ghost/api/admin/stats/posts-member-counts' \
  --data '{"postIds":["64f0post1","64f0post2","64f0page3"]}'
```
- 影响：
  可批量暴露内容转化表现，帮助攻击者识别高价值落地页与增长内容。
- 利用前提：
  需要后台会话或 staff token。
- 现有防护：
  integration token 被路由层拦截。
- 绕过/失败原因分析：
  风险主要来自后台最小权限不足和经营数据价值。

### 漏洞 2: `postIds` 数组缺少显式大小上限，存在查询成本放大面
- 结论：可能存在
- 漏洞等级：中
- 漏洞原理：
  endpoint 只校验 `postIds` 为数组，未见显式长度上限。大数组会放大 `_getMemberAttributionCounts(postIds)` 的 SQL 范围和应用层组装成本，可形成查询型 DoS 面。
- 漏洞触发数据流：
  large `postIds[]`
  -> `api.stats.postsMemberCounts`
  -> `getPostsMemberCounts(postIds)`
  -> `_getMemberAttributionCounts(postIds)`
  -> response map
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/stats/posts-member-counts HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=...
Content-Type: application/json

{
  "postIds": ["id1","id2","id3","...many ids..."]
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X POST \
  -H 'Cookie: ghost-admin-api-session=SESSION' \
  -H 'Content-Type: application/json' \
  'https://target/ghost/api/admin/stats/posts-member-counts' \
  --data '{"postIds":["id1","id2","id3"]}'
```
- 影响：
  可放大统计查询资源消耗。
- 利用前提：
  需要后台权限，且 postIds 足够多。
- 现有防护：
  仅有数组类型校验。
- 绕过/失败原因分析：
  类型校验不等于规模约束。

## 5. 待验证点
- `_getMemberAttributionCounts()` 对超大 `postIds` 列表的实际查询形式和上限。

## 6. 结论
该接口的主要风险是批量归因数据暴露和缺少数组规模上限带来的查询成本放大。
