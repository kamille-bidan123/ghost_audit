# 接口审计报告

## 1. 审计入口
- 审计函数：`api.incomingRecommendations.browse`
- 路由/URL：`GET /ghost/api/admin/incoming_recommendations`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):394
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | 支持后台 token |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 支持后台会话 |
| 查询参数 | `page` | `frame.options.page` | 整数 | 是 | 由 `UnsafeData` 解析 |
| 查询参数 | `limit` | `frame.options.limit` | 整数 | 是 | 默认 `5` |
| 请求头 | `Origin` | CORS / 来源约束 | URL | 是 | 参与 CORS 控制 |
| 请求头 | `Host` | host redirect | host | 是 | 可触发后台域名重定向 |

## 3. 数据流分析
1. 路由定义位于 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):394：
   `router.get('/incoming_recommendations', mw.authAdminApi, http(api.incomingRecommendations.browse));`
2. 首先经过 `mw.authAdminApi`，定义见 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js):95：
   - `authenticateAdminApi`
   - `authorizeAdminApi`
   - `updateUserLastSeen`
   - `apiMw.cors`
   - `adminSSLAndHostRedirect`
   - `prettyUrls`
   - `tokenPermissionCheck`
3. `tokenPermissionCheck` 中 `incoming_recommendations` 不在 integration token allowlist 中，因此该接口不能由 integration token 访问，只能由后台用户会话或 staff/admin token 访问，见 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js):48-70。
4. endpoint 控制器位于 [incoming-recommendations.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/incoming-recommendations.js):16，调用 `recommendations.incomingRecommendationController.browse(frame)`。
5. `IncomingRecommendationController.browse` 位于 [incoming-recommendation-controller.ts](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/recommendations/service/incoming-recommendation-controller.ts):18：
   - 使用 `UnsafeData(frame.options)` 读取 `page` 与 `limit`
   - `page` 默认 `1`
   - `limit` 默认 `5`
6. 然后调用 `IncomingRecommendationService.listIncomingRecommendations({page, limit})`，实现位于 [incoming-recommendation-service.ts](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/recommendations/service/incoming-recommendation-service.ts):138。
7. 该 service 内部使用固定过滤器 `source:~$'/.well-known/recommendations.json'`，并调用 `mentionsApi.listMentions({filter, page, limit})`。
8. `mentionsApi.listMentions` 位于 [mentions-api.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/mentions/mentions-api.js):127，只执行仓库存储层分页读取，并未在该请求链路中发起新的外部请求。
9. `#mentionToIncomingRecommendation` 会把存储中的 `mention.source` 去掉 `/.well-known/recommendations.json` 后构造成 `URL`，同时调用 `recommendationService.readRecommendationByUrl(url)` 检查是否互推。
10. 最终返回字段为：
   - `id`
   - `title`
   - `excerpt`
   - `featured_image`
   - `favicon`
   - `url`
   - `recommending_back`
11. 结论上，这个接口本身是“读取已经采集并存储好的外部推荐元数据”，不是“按请求参数即时抓取外部资源”。

## 4. 漏洞列表

### 漏洞 1: 已存储的外部 URL 元数据可被后台接口原样回显，存在二次信任风险
- 结论：可能存在
- 漏洞等级：低
- 漏洞原理：
  接口将数据库中来自外部站点的 `sourceExcerpt`、`sourceFavicon`、`sourceFeaturedImage`、`sourceTitle` 等元数据重新序列化输出。若下游后台前端在展示这些字段时没有做严格的 HTML/URL 安全处理，可能形成后台 UI 层面的二次 XSS、恶意资源加载或钓鱼式链接呈现。
- 漏洞触发数据流：
  外部推荐站点元数据 -> `mentions` 存储层 -> `listIncomingRecommendations()` -> `#mentionToIncomingRecommendation()` -> controller 序列化 -> `/ghost/api/admin/incoming_recommendations` 响应
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/incoming_recommendations?page=1&limit=5 HTTP/1.1
Host: example.com
Authorization: Ghost <valid-admin-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost <valid-admin-token>' \
  'https://example.com/ghost/api/admin/incoming_recommendations?page=1&limit=5'
```
- 影响：
  主要影响后台消费该接口的前端。如果前端对返回值处理不安全，攻击者可借外部推荐内容影响后台视图。
- 利用前提：
  攻击者需要先控制一个能被系统收录为 incoming recommendation 的外部站点内容。
- 现有防护：
  当前接口本身仅输出 JSON；未见直接 HTML 拼接。
- 绕过/失败原因分析：
  若后台前端严格按纯文本渲染标题/摘要，并校验图像/图标 URL，则该风险不会落地。

## 5. 待验证点
- 需要继续检查管理后台消费 `incoming_recommendations` 接口的 React/Ember 组件，确认是否存在将 `title` / `excerpt` 注入 DOM 的危险渲染。
- 需要验证 `limit` 是否存在上限控制，当前 controller 只做整数解析，没有本地显式 cap，可能依赖更上层通用 limit 限制。
- 需要确认 `recommendationService.readRecommendationByUrl` 的 URL 比较逻辑是否存在规范化差异引发的逻辑绕过。

## 6. 结论
该接口在当前请求路径中没有明显的 SSRF、开放重定向或请求拼接问题。主要风险来自“对外部站点元数据的二次消费”，属于后台展示安全与数据净化边界问题，而不是接口即时执行外联请求的问题。
