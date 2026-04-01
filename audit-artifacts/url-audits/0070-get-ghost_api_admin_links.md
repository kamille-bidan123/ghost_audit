# 接口审计报告

## 1. 审计入口
- 审计函数：`api.links.browse`
- 路由/URL：`GET /ghost/api/admin/links`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):382
  - [links.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/links.js):5
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 查询参数 | `filter` | Query string | NQL string | 是 | 影响 link 查询范围 |
| 请求头 | `Authorization` | Header | `Ghost <jwt>` | 是 | integration token 不在 allowlist |
| Cookie | `ghost-admin-api-session` | Header | session cookie | 是 | 后台会话模式 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):382 注册：`router.get('/links', mw.authAdminApi, http(api.links.browse));`
2. `tokenPermissionCheck` 在 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js):41 只 allowlist 固定资源。`links` 不在列表中，因此 integration token 会在路由层被拒绝。
3. endpoint 在 [links.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/links.js):5：
   - 允许 `filter`
   - 调用 `linkTrackingService.service.getLinks(frame.options)`
4. `getLinks()` 在 [link-click-tracking-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/link-tracking/link-click-tracking-service.js):94：
   - 将 `filter` 传给 `postLinkRepository.getAll({filter})`
5. repository 在 [post-link-repository.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/link-tracking/post-link-repository.js):22：
   - 基于 `LinkRedirect` collection 应用 filter
   - 取回 `withRelated: ['count.clicks']`
   - 返回 `post_id`、跳转 link 和点击量

## 4. 漏洞列表

### 漏洞 1: 链接统计接口暴露内容投放和点击链路情报
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  虽然 integration token 默认无法访问，但该接口会返回 post 关联的重定向链接与点击计数，属于内容投放与邮件链路的高价值运营数据。后台会话或 staff token 一旦泄露，攻击者可用它快速还原站点的链接追踪资产。
- 漏洞触发数据流：
  `GET /ghost/api/admin/links`
  -> `mw.authAdminApi`
  -> `api.links.browse`
  -> `getLinks({filter})`
  -> `postLinkRepository.getAll(...)`
  -> 返回 `post_id/link/count.clicks`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/links?filter=post_id:'64f0post0123456789abcde' HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=...
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Cookie: ghost-admin-api-session=SESSION' \
  "https://target/ghost/api/admin/links?filter=post_id:'64f0post0123456789abcde'"
```
- 影响：
  可暴露内容导流目标、跳转资产和点击热度，辅助后续钓鱼或内容链路篡改攻击。
- 利用前提：
  需要后台会话或 staff token。
- 现有防护：
  integration token 被 `tokenPermissionCheck` 拦截。
- 绕过/失败原因分析：
  风险主要来自后台数据价值，而不是匿名暴露。

### 漏洞 2: `filter` 可作为定向内容侦察入口
- 结论：存在
- 漏洞等级：低到中
- 漏洞原理：
  攻击者可通过特定 `post_id` 或跳转目标筛选 links，低噪声地分析某篇内容的外链投放与点击行为。
- 漏洞触发数据流：
  `filter`
  -> `getLinks({filter})`
  -> `LinkRedirect.forge().applyDefaultAndCustomFilters`
  -> response
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/links?filter=to:'https://example.com/' HTTP/1.1
Host: target
Cookie: ghost-admin-api-session=...
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Cookie: ghost-admin-api-session=SESSION' \
  "https://target/ghost/api/admin/links?filter=to:'https://example.com/'"
```
- 影响：
  降低内容投放侦察成本。
- 利用前提：
  需要后台访问权限。
- 现有防护：
  无额外细粒度返回收缩。
- 绕过/失败原因分析：
  属于典型后台情报面。

## 5. 待验证点
- `filter` 的可表达范围与服务端最大返回规模。

## 6. 结论
该接口的主要风险是后台情报暴露，不在 integration token 面上，但对被窃取的后台会话仍有较高价值。
