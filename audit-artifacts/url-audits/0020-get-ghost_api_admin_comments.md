# 接口审计报告

## 1. 审计入口
- 审计函数：`api.comments.browseAll`
- 路由/URL：`GET /ghost/api/admin/comments`
- 文件位置：
  - `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js`
  - `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/comments.js`
  - `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-controller.js`
  - `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-service.js`
- 认证要求：`mw.authAdminApi` + API 权限检查（`permissions: {method: 'browse'}`）

## 2. 外部输入列表
| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| Query | `page` | `frame.options.page` | 数字 | 是 | 分页 |
| Query | `limit` | `frame.options.limit` | 数字 | 是 | 分页大小 |
| Query | `filter` | `frame.options.filter` | NQL 字符串 | 是 | 可含 `count.reports` |
| Query | `order` | `frame.options.order` | 排序字符串 | 是 | 默认 `created_at desc` |
| Query | `include_nested` | `frame.options.include_nested` | 布尔/字符串 | 是 | 决定是否扁平包含回复 |
| Header | `Authorization` / Cookie | `mw.authAdminApi` | 字符串 | 是 | 后台认证 |
| Header | `Origin` / `Referrer` | session 认证链 | URL | 是 | session 场景校验来源 |

## 3. 数据流分析
1. 路由在 `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js` 定义：`router.get('/comments', mw.authAdminApi, http(api.comments.browseAll));`
2. `mw.authAdminApi` 先完成后台 token/session 认证、授权、CORS、URL 归一化与 `tokenPermissionCheck`。session 路径下会在 `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/auth/session/session-service.js` 中执行 `cookieCsrfProtection`。
3. `api.comments.browseAll` 定义于 `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/comments.js`：
   - 允许 `page`、`limit`、`filter`、`order`、`include_nested`
   - `permissions: {method: 'browse'}`
4. endpoint 的 `query(frame)` 调用 `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-controller.js` 中的 `adminBrowseAll(frame)`。
5. `adminBrowseAll(frame)` 解析 `include_nested`，并调用私有方法 `#extractReportCountFilter(filterString)`。
6. `#extractReportCountFilter()` 使用 `@tryghost/nql` 解析过滤条件，并借助 `splitFilter(parsed, ['count.reports'])` 把 `count.reports` 从普通 NQL 过滤中分离出来。`count.reports` 最终被转换成一个受限操作符对象 `{op, value}`，其中 `op` 只可能为 `=, >, >=, <, <=, !=`。
7. controller 随后调用 `commentsService.getAdminAllComments({includeNested, filter, mongoTransformer, reportCount, order, page, limit})`。
8. `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/comments/comments-service.js` 中，`getAdminAllComments()` 固定传入 `withRelated: ['member', 'post', 'count.replies', 'count.direct_replies', 'count.likes', 'count.reports', 'in_reply_to', 'parent']`，并把 `browseAll: true`、`isAdmin: true` 一并下传给 `models.Comment.findPage(...)`。
9. `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/models/comment.js` 中：
   - `applyCustomQuery(options)` 会排除 `deleted` 状态评论；在 `browseAll` 场景下不保留线程结构。
   - 若 `reportCount` 存在，使用 `qb.whereRaw(`${subquery} ${options.reportCount.op} ?`, [options.reportCount.value]);` 追加计数过滤，但 `op` 来自前面白名单转换，`value` 走参数绑定。
   - `defaultRelations/findPage/countRelations` 会继续装载 member/post/reply/like/report 计数等关系。
10. 最终响应通过默认输出序列化器 `/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/output/default.js` 输出评论列表。

## 4. 漏洞列表

### 漏洞 1: 基于复杂 NQL 过滤的查询放大/性能消耗
- 结论：可能存在
- 漏洞等级：中
- 漏洞原理：该接口允许管理员提交自定义 `filter` 和 `order`，并在后台评论总览场景中联动多个关联与计数字段。即使不存在 SQL 注入，复杂 NQL 组合、较大 `limit`、`include_nested=true` 和 `count.reports` 过滤仍可能导致高成本查询。
- 漏洞触发数据流：`query.filter/order/limit/include_nested -> commentsController.adminBrowseAll -> #extractReportCountFilter -> commentsService.getAdminAllComments -> Comment.findPage -> applyCustomQuery + countRelations + fetchPage`。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/comments?limit=100&include_nested=true&filter=(status:published,count.reports:>0)&order=created_at%20desc HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl 'https://target/ghost/api/admin/comments?limit=100&include_nested=true&filter=(status:published,count.reports:%3E0)&order=created_at%20desc' \
  -H 'Cookie: ghost-admin-api-session=REDACTED'
```
- 影响：在管理员或被授权 token 场景下可能造成后台页面慢查询、数据库压力升高。
- 利用前提：需要后台权限。
- 现有防护：需要后台认证；`count.reports` 操作符白名单化；未见该 endpoint 特有的额外复杂度限制。
- 绕过/失败原因分析：这不是注入，而是资源消耗型风险；是否严重依赖数据量与索引情况。

### 漏洞 2: `count.reports` 使用 `whereRaw` 的注入担忧
- 结论：不存在
- 漏洞等级：低
- 漏洞原理：表面上模型层对 `reportCount` 使用了 `whereRaw`，但操作符 `op` 并非直接来自原始字符串，而是由 `#extractReportCountFilter()` 从 NQL AST 映射得到的受限枚举；数值 `value` 通过参数绑定传入。
- 漏洞触发数据流：`filterString -> nql.parse -> reportCount {op,value} -> qb.whereRaw(..., [value])`。
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/comments?filter=count.reports:>0 HTTP/1.1
Host: target
```
- 漏洞利用脚本或命令行：
```bash
curl 'https://target/ghost/api/admin/comments?filter=count.reports:%3E0' \
  -H 'Cookie: ghost-admin-api-session=REDACTED'
```
- 影响：当前代码路径未显示出可行 SQL 注入。
- 利用前提：需要 `op` 可注入，但代码未给出此能力。
- 现有防护：NQL 解析、`op` 白名单映射、value 参数化绑定。
- 绕过/失败原因分析：攻击者无法直接控制 `whereRaw` 中的 SQL 片段。

## 5. 待验证点
- `limit` 上限最终是否只由全局 `maxLimitCap` 控制，是否足以覆盖管理员评论总览场景。
- 数据量较大时，`include_nested=true` 与多种 count relation 的实际查询成本。

## 6. 结论
该接口是后台评论总览接口，未发现直接注入或认证绕过问题。主要风险在于管理员可触发较重的聚合/关联查询，属于资源消耗与后台可用性风险，而非典型高危输入漏洞。
