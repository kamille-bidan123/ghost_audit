# 接口审计报告

## 1. 审计入口
- 审计函数：`api.mentions.browse`
- 路由/URL：`GET /ghost/api/admin/mentions`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):43
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | 后台 token |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |
| 查询参数 | `filter` | `frame.options.filter` | NQL 字符串 | 是 | 用于 mentions 查询 |
| 查询参数 | `fields` | `frame.options.fields` | 字符串 | 是 | endpoint 声明可接收 |
| 查询参数 | `limit` | `frame.options.limit` | 整数或 `all` | 是 | 影响分页 |
| 查询参数 | `order` | `frame.options.order` | 字符串 | 是 | 仅接受 `created_at desc`，否则回退 |
| 查询参数 | `page` | `frame.options.page` | 整数 | 是 | 影响分页 |
| 查询参数 | `debug` | `frame.options.debug` | 字符串/布尔 | 是 | endpoint 声明可接收 |
| 查询参数 | `unique` | `frame.options.unique` | 布尔/字符串 | 是 | 开启去重 |

## 3. 数据流分析
1. 路由定义见 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):43：
   `router.get('/mentions', mw.authAdminApi, http(api.mentions.browse));`
2. 鉴权链同样走 `mw.authAdminApi`，见 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js):95。
3. endpoint 控制器位于 [mentions.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/mentions.js):16：
   - 允许 options：`filter`、`fields`、`limit`、`order`、`page`、`debug`、`unique`
   - 直接调用 `mentions.controller.browse(frame)`
4. `MentionController.browse` 位于 [mention-controller.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/mentions/mention-controller.js):54。
5. 其中参数处理方式如下：
   - `limit`: 若为空或 `all`，则为 `all`；否则 `parseInt(frame.options.limit)`
   - `page`: `parseInt(frame.options.page)`，默认 `1`
   - `order`: 仅接受精确值 `created_at desc`，其他均回退为 `created_at asc`
   - `unique`: 若为 `'true'` 或 `true` 则置真
   - `filter`: 不做本地修改，原样传给 `this.#api.listMentions`
6. `MentionsAPI.listMentions` 位于 [mentions-api.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/mentions/mentions-api.js):127，只把 `filter/order/limit/page/unique` 传给 repository 的 `getPage`。
7. 在该浏览接口的请求路径上，没有即时调用 `externalRequest`、`oembedService.fetch...` 或其他外部 HTTP 请求。外部抓取发生在 webmention 处理与 refresh 流程，而不是本接口的 browse 流程。
8. 之后 controller 会对每条 mention 调用 `mentionResourceService.getByID(mention.resourceId)` 补充 resource 信息，并返回 JSON。

## 4. 漏洞列表

### 漏洞 1: `filter` 可控，存在查询复杂度放大与潜在 NQL 注入面
- 结论：待验证
- 漏洞等级：中
- 漏洞原理：
  `filter` 参数从请求进入后，被原样传给 mentions repository 的查询层。当前控制器未对 `filter` 做 allowlist、字段约束或复杂度限制。如果底层 NQL/查询翻译层处理不严，可能引发：
  - 超复杂过滤表达式导致高开销查询
  - 未预期字段访问
  - 底层查询构造异常
  目前静态证据不足以确认可达 SQL 注入，但足以确认这里是查询语义注入面。
- 漏洞触发数据流：
  `GET /ghost/api/admin/mentions?filter=...` -> `api.mentions.browse` -> `MentionController.browse(frame)` -> `MentionsAPI.listMentions({filter})` -> repository `getPage`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/mentions?filter=created_at:>%272024-01-01%27%2Bsource:~%27example.com%27&limit=100 HTTP/1.1
Host: example.com
Authorization: Ghost <valid-admin-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -G \
  -H 'Authorization: Ghost <valid-admin-token>' \
  --data-urlencode "filter=created_at:>'2024-01-01'+source:~'example.com'" \
  --data-urlencode "limit=100" \
  https://example.com/ghost/api/admin/mentions
```
压力测试型 PoC：
```bash
curl -G \
  -H 'Authorization: Ghost <valid-admin-token>' \
  --data-urlencode "filter=source:~'.'+source:~'.'+source:~'.'+source:~'.'" \
  --data-urlencode "limit=all" \
  https://example.com/ghost/api/admin/mentions
```
- 影响：
  可能造成高消耗查询、异常行为或数据面扩张；若底层 NQL 存在缺陷，风险会上升。
- 利用前提：
  需要后台身份。
- 现有防护：
  `order` 被严格收敛，`unique` 也有明确布尔判断。
- 绕过/失败原因分析：
  如果 repository/NQL 层本身做了严格字段白名单和参数化，风险会主要表现为复杂度问题，而非注入。

### 漏洞 2: `limit=all` 可能导致大结果集读取
- 结论：可能存在
- 漏洞等级：低
- 漏洞原理：
  控制器显式允许 `limit=all`，并原样传入 `MentionsAPI.listMentions()`。若全局上限未在更高层统一生效，后台用户可请求全量 mentions，导致响应变大、内存占用上升或接口变慢。
- 漏洞触发数据流：
  `limit=all` -> `MentionController.browse()` -> `MentionsAPI.listMentions({limit:'all'})` -> repository `getPage`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/mentions?limit=all HTTP/1.1
Host: example.com
Authorization: Ghost <valid-admin-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -G \
  -H 'Authorization: Ghost <valid-admin-token>' \
  --data-urlencode "limit=all" \
  https://example.com/ghost/api/admin/mentions
```
- 影响：
  更偏向资源消耗和后台稳定性问题。
- 利用前提：
  需要后台身份，且系统 mentions 数据量较大。
- 现有防护：
  可能存在全局 `maxLimitCap` 或 repository 层限制，但当前调用链中未直接看到针对该接口的本地上限。
- 绕过/失败原因分析：
  若上游已有统一 limit cap，则该问题影响有限。

## 5. 待验证点
- 需要继续检查 mentions repository 的 `getPage` 与底层 NQL 实现，确认 `filter` 是否有字段白名单和复杂度控制。
- 需要运行态验证 `limit=all` 是否真的返回全量数据，还是被全局限制拦截。
- 需要检查管理前端是否会把 mention 的 `sourceTitle`、`sourceExcerpt` 等字段直接注入 DOM。

## 6. 结论
该接口不是即时外联接口，主要风险落在查询参数 `filter` 和 `limit` 上。当前最值得继续验证的是 NQL 过滤语义的安全边界，以及大结果集读取带来的资源消耗问题。
