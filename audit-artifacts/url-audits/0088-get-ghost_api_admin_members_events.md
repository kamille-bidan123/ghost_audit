# 接口审计报告

## 1. 审计入口
- 审计函数：`api.members.activityFeed`
- 路由/URL：`GET /ghost/api/admin/members/events`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):134
  - [members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/members.js):499
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 查询参数 | `limit` | Query string | integer | 是 | 返回事件数量 |
| 查询参数 | `filter` | Query string | NQL string | 是 | 过滤 member/post/newsletter 等事件 |
| 请求头 | `Authorization` | Header | `Ghost <jwt>` | 是 | integration token 可用 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):134 注册：`router.get('/members/events', mw.authAdminApi, http(api.members.activityFeed));`
2. `tokenPermissionCheck` 对 `members GET` 放行 integration token。
3. endpoint 在 [members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/members.js):499：
   - 读取 `limit` 和 `filter`
   - 调用 `membersService.api.events.getEventTimeline(frame.options)`
4. `EventRepository.getEventTimeline()` 在 [event-repository.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/members-api/repositories/event-repository.js):54：
   - 默认 `limit=10`
   - 将过滤条件拆分为 `typeFilter` 和 `otherFilter`
   - 并行查询多类事件：评论、点击、注册、订阅、捐赠、newsletter、登录、支付、邮件发送/送达/打开/失败、投诉、反馈等
   - 汇总后按 `created_at` 排序返回
5. 输出 serializer 在 [output/members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/output/members.js):129，会把事件流直接暴露为 `events + meta.pagination`。

## 4. 漏洞列表

### 漏洞 1: integration token 可读取跨类型的 member 行为时间线
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  该接口返回的不只是统计，而是按时间线聚合的 member 行为流，包括注册、登录、支付、邮件打开/失败、投诉、点击和评论事件。对于第三方集成 token 来说，这属于明显超出“基础同步”范围的高敏感运营数据。
- 漏洞触发数据流：
  `GET /ghost/api/admin/members/events`
  -> `tokenPermissionCheck` 放行 `members GET`
  -> `api.members.activityFeed`
  -> `events.getEventTimeline()`
  -> 并行查询多类事件仓库
  -> 统一排序后返回
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/members/events?limit=50 HTTP/1.1
Host: target
Authorization: Ghost INTEGRATION_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost INTEGRATION_TOKEN' \
  'https://target/ghost/api/admin/members/events?limit=50'
```
- 影响：
  可暴露用户登录、支付、营销互动和投诉等行为情报，带来隐私与运营敏感数据泄露风险。
- 利用前提：
  需要有效 integration token。
- 现有防护：
  需要通过 Admin API 鉴权。
- 绕过/失败原因分析：
  风险不在事件查询实现，而在谁被允许读取这些事件。

### 漏洞 2: `limit` 与宽过滤结合，存在高成本聚合查询面
- 结论：可能存在
- 漏洞等级：中
- 漏洞原理：
  `getEventTimeline()` 会并行拉取多类事件页，再做聚合和排序。宽 `filter` 与较大 `limit` 组合可能触发昂贵查询，尤其在存在邮件事件、点击事件和评论事件的大站点上。
- 漏洞触发数据流：
  `limit/filter`
  -> `getEventTimeline(options)`
  -> 多路 `get*Events()` 并行查询
  -> `allEventPages.flatMap + sort + slice`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/members/events?limit=500&filter=data.post_id:null HTTP/1.1
Host: target
Authorization: Ghost TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -i \
  -H 'Authorization: Ghost TOKEN' \
  'https://target/ghost/api/admin/members/events?limit=500'
```
- 影响：
  可增加数据库与应用层排序开销，形成查询型 DoS 面。
- 利用前提：
  目标站点事件量较大，且上层未做更强分页/限流。
- 现有防护：
  默认 `limit=10`。
- 绕过/失败原因分析：
  默认值较小，但代码片段中未看到明确上限。

## 5. 待验证点
- `limit` 实际可接受的最大值。
- 返回事件中是否含 member email、post 标题等更敏感字段。

## 6. 结论
这是一个高敏感行为数据接口。核心问题是 integration token 可以读取完整 member 事件流，此外还存在宽查询带来的性能压力面。
