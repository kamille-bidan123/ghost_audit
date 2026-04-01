# 接口审计报告

## 1. 审计入口
- 审计函数：`api.stats.postsVisitorCounts`
- 路由/URL：`POST /ghost/api/admin/stats/posts-visitor-counts`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):176
  - [stats.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/stats.js):422
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求体 | `postUuids` | JSON body | array<string> | 是 | 必填，目标 post UUID 集合 |
| 请求头 | `Authorization` | Header | `Ghost <jwt>` | 是 | `stats` 不在 integration allowlist |
| Tinybird 请求参数 | `post_uuids` | 外部分析服务 | array | 间接受控 | 透传到 Tinybird |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):176 注册：`router.post('/stats/posts-visitor-counts', mw.authAdminApi, http(api.stats.postsVisitorCounts));`
2. integration token 因 `stats` 不在 allowlist 中而被拒绝。
3. endpoint 在 [stats.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/stats.js):422：
   - 校验 `postUuids` 为必填数组
   - 调用 `statsService.api.getPostsVisitorCounts(frame.data.postUuids)`
4. `StatsService.getPostsVisitorCounts()` 代理到 [posts-stats-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/stats/posts-stats-service.js):1499 的 `getPostsVisitorCounts(postUuids)`。
5. `getPostsVisitorCounts()`：
   - 空数组直接返回 `{}``
   - 若未配置 Tinybird 返回空对象
   - 否则调用 `tinybirdClient.fetch('api_post_visitor_counts', {post_uuids: postUuids})`
   - 将外部返回转换成 `uuid -> visits` map

## 4. 漏洞列表

### 漏洞 1: 批量 visitor analytics 接口暴露内容热度数据
- 结论：存在
- 漏洞等级：中高
- 漏洞原理：
  该接口允许后台调用方批量获取多篇内容的访问量，属于站点流量热度数据。虽然 integration token 默认不可达，但被窃取的后台会话可借此快速绘制热门内容图谱。
- 漏洞触发数据流：
  `POST /ghost/api/admin/stats/posts-visitor-counts`
  -> `api.stats.postsVisitorCounts`
  -> `statsService.getPostsVisitorCounts(postUuids)`
  -> `tinybirdClient.fetch('api_post_visitor_counts', {post_uuids})`
  -> 返回 `uuid -> visits`
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/stats/posts-visitor-counts HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=...
Content-Type: application/json

{
  "postUuids": ["uuid-1", "uuid-2", "uuid-3"]
}
```
- 漏洞利用脚本或命令行：
```bash
curl -s -X POST \
  -H 'Cookie: ghost-admin-api-session=SESSION' \
  -H 'Content-Type: application/json' \
  'https://target/ghost/api/admin/stats/posts-visitor-counts' \
  --data '{"postUuids":["uuid-1","uuid-2","uuid-3"]}'
```
- 影响：
  可批量暴露内容热度与受欢迎程度，辅助后续内容定向攻击。
- 利用前提：
  需要后台权限，且 Tinybird 已配置。
- 现有防护：
  未配置 Tinybird 时返回空对象。
- 绕过/失败原因分析：
  外部分析服务缺失会降级为空，但不改变接口授权面的风险。

### 漏洞 2: `postUuids` 透传外部分析服务，缺少大小上限会放大外部查询成本
- 结论：可能存在
- 漏洞等级：中
- 漏洞原理：
  endpoint 只做数组类型校验，随后把 `postUuids` 整体传给 Tinybird。超大数组会增加外部分析服务查询负载，也会放大 API 响应体和缓存键体积。
- 漏洞触发数据流：
  large `postUuids[]`
  -> `api.stats.postsVisitorCounts`
  -> `tinybirdClient.fetch('api_post_visitor_counts', {post_uuids: postUuids})`
  -> large mapping response
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/stats/posts-visitor-counts HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=...
Content-Type: application/json

{
  "postUuids": ["uuid-1", "uuid-2", "uuid-3", "...many uuids..."]
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X POST \
  -H 'Cookie: ghost-admin-api-session=SESSION' \
  -H 'Content-Type: application/json' \
  'https://target/ghost/api/admin/stats/posts-visitor-counts' \
  --data '{"postUuids":["uuid-1","uuid-2","uuid-3"]}'
```
- 影响：
  可增加外部分析查询成本，形成分析链路的 DoS 面。
- 利用前提：
  需要后台权限且 Tinybird 可用。
- 现有防护：
  仅做数组类型校验。
- 绕过/失败原因分析：
  类型校验不足以控制规模和外部依赖成本。

## 5. 待验证点
- `postUuids` 的最大接受长度和 Tinybird 侧实际限制。

## 6. 结论
该接口的主要风险是批量流量热度暴露，以及对外部分析服务的查询成本放大。
