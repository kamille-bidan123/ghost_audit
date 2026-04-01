# 接口审计报告

## 1. 审计入口
- 审计函数：`api.explore.read`
- 路由/URL：`GET /ghost/api/admin/explore`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):28
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | 支持 admin/staff/integration token |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 支持后台会话 |
| 请求头 | `Origin` | CORS / 来源约束 | URL | 是 | 参与 CORS 控制 |
| 请求头 | `Host` | admin host redirect | host | 是 | 可能触发 301 |
| 查询参数 | 任意 | `req.query` | query string | 是 | 本接口未直接消费 |

## 3. 数据流分析
1. 路由定义位于 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):28：
   `router.get('/explore', mw.authAdminApi, http(api.explore.read));`
2. 认证中间件 `mw.authAdminApi` 位于 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js):95：
   - `authenticateAdminApi`
   - `authorizeAdminApi`
   - `updateUserLastSeen`
   - `apiMw.cors`
   - `adminSSLAndHostRedirect`
   - `prettyUrls`
   - `tokenPermissionCheck`
3. `tokenPermissionCheck` 对 integration token 做 allowlist，`explore` 实体允许 `GET`，见 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js):48-70。
4. endpoint 控制器位于 [explore.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/explore.js):11，直接调用 `exploreService.fetchData()`。
5. service 实现在 [explore-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/explore/explore-service.js):20。
6. `fetchData()` 无用户输入参与查询构造，依次拉取并拼装：
   - `MembersService.stats.getTotalMembers()`
   - `StatsService.api.getMRRHistory()`
   - `PublicConfigService.site` 中的站点公开信息
   - `PostsService.stats.getMostRecentlyPublishedPostDate()`
   - `PostsService.stats.getTotalPostsPublished()`
   - `UserModel.findOne({role: 'Owner', status: 'all'})`
7. 最终返回的 `explore` 对象包含：
   - `total_members`
   - `mrr_stats`
   - 站点标题、描述、icon、url、语言
   - Stripe 配置状态与 live mode 标志
   - 最近发布文章时间
   - 已发布文章总数
   - `owner_email`
8. 输出序列化位于 [explore.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/utils/serializers/output/explore.js):4，直接包装为 `frame.response = {explore: data}`。

## 4. 漏洞列表

### 漏洞 1: integration token 可读取运营与所有者敏感信息
- 结论：可能存在
- 漏洞等级：中
- 漏洞原理：
  该接口不仅返回站点展示信息，还返回 `owner_email`、`mrr_stats`、`total_members` 等运营与身份敏感数据。与此同时，`tokenPermissionCheck` 明确允许 integration token 调用 `GET /explore`。这意味着第三方集成或外泄的 integration token 可用于读取高价值运营信息，不仅限于公开配置。
- 漏洞触发数据流：
  `GET /ghost/api/admin/explore` -> `mw.authAdminApi` -> `tokenPermissionCheck(allow explore GET)` -> `api.explore.read` -> `exploreService.fetchData()` -> `UserModel.findOne({role:'Owner'})` + stats services -> 响应返回 `owner_email` / `mrr_stats` / `total_members`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/explore HTTP/1.1
Host: example.com
Authorization: Ghost <valid-integration-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost <valid-integration-token>' \
  https://example.com/ghost/api/admin/explore
```
- 影响：
  可泄露站点所有者邮箱、营收趋势、会员规模、Stripe live 状态等敏感信息，增加钓鱼、商业情报收集与定向攻击风险。
- 利用前提：
  需要有效 integration token，或第三方集成平台被攻破后滥用其 token。
- 现有防护：
  需要通过 `mw.authAdminApi`；匿名用户无法访问。
- 绕过/失败原因分析：
  如果业务上本就认为 integration token 等价于后台只读身份，则这可能是设计接受范围，但从最小权限角度仍然过宽。

### 漏洞 2: 所有者邮箱通过非必要接口外露
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  `exploreService.fetchData()` 直接通过 `UserModel.findOne({role: 'Owner', status: 'all'})` 取出站点 owner，并将 `owner_email` 放入响应。该字段与 “Explore” 功能并非强耦合，暴露后可被用于钓鱼、密码重置诱导和定向社工。
- 漏洞触发数据流：
  `GET /ghost/api/admin/explore` -> `api.explore.read` -> `exploreService.fetchData()` -> `owner?.get('email')` -> `frame.response.explore.owner_email`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/explore HTTP/1.1
Host: example.com
Cookie: ghost-admin-api-session=<valid-session>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost <valid-token>' \
  https://example.com/ghost/api/admin/explore | jq '.explore.owner_email'
```
- 影响：
  泄露最高权限账户邮箱，降低对抗钓鱼和定向攻击的成本。
- 利用前提：
  需要后台会话或允许该接口的 token。
- 现有防护：
  后台鉴权。
- 绕过/失败原因分析：
  若接口后续移除 `owner_email`，该风险即可消失，不依赖复杂利用。

## 5. 待验证点
- 需要验证 integration token 在默认部署中是否广泛发放给第三方服务；若是，则该接口的数据暴露风险会显著升高。
- 需要验证 `mrr_stats` 返回粒度是否足以泄露营收走势明细。
- 需要确认前端是否实际需要 `owner_email`，若无必要建议删除。

## 6. 结论
该接口没有明显的注入、SSRF 或开放重定向问题，但存在值得关注的数据最小化与权限边界问题。核心风险不是输入污染，而是把过于敏感的运营和身份信息暴露给了可能范围过宽的后台 token 使用者。
