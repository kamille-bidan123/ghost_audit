# 接口审计报告

## 1. 审计入口
- 审计函数：`api.tinybird.token`
- 路由/URL：`GET /ghost/api/admin/tinybird/token`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):262
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | 后台 token |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 后台会话 |
| 站点配置 | `tinybird.workspaceId` | `config.get('tinybird')` | 字符串 | 间接可控 | 进入 JWT payload |
| 站点配置 | `tinybird.adminToken` | `config.get('tinybird')` | 密钥字符串 | 间接可控 | JWT 签名密钥 |
| 站点设置 | `site_uuid` | `settingsCache.get('site_uuid')` | UUID | 间接可控 | 进入 JWT `fixed_params.site_uuid` |

## 3. 数据流分析
1. 路由位于 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):262：
   `router.get('/tinybird/token', mw.authAdminApi, http(api.tinybird.token));`
2. 请求先经过 `mw.authAdminApi` 进行后台鉴权。
3. endpoint 位于 [tinybird.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/tinybird.js)：
   - 声明 `permissions: {docName: 'members', method: 'browse'}`
   - 在 `query()` 中执行 `TinybirdServiceWrapper.init()`
   - 再调用 `TinybirdServiceWrapper.instance?.getToken()`
4. `TinybirdServiceWrapper.init()` 位于 [tinybird-service-wrapper.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/tinybird/tinybird-service-wrapper.js)：
   - 从 `config.get('tinybird')` 读取 Tinybird 配置
   - 从 `settingsCache.get('site_uuid')` 读取站点 UUID
   - 创建 `TinybirdService`
5. `TinybirdService.getToken()` 位于 [tinybird-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/tinybird/tinybird-service.js)：
   - 若配置了 `workspaceId + adminToken`，则生成带 `PIPES:READ` scope 的 JWT
   - scope 固定附带 `fixed_params.site_uuid`
   - 默认有效期 180 分钟
   - 若未启用 JWT，则退回旧版 `stats.token` 或本地 token
6. 最终接口直接把 `{token, exp}` 返回给调用方，不在服务端代请求 Tinybird。
7. 因此该接口不属于“直接 SSRF 入口”，而是“向后台调用方签发第三方分析令牌”的敏感凭证接口。

## 4. 漏洞列表

### 漏洞 1: 接口直接向后台调用方返回可用于访问 Tinybird 的 bearer token
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  该接口会直接返回可用于读取 Tinybird 分析管道的 token。虽然路由前有 `mw.authAdminApi`，但只要后台 token、session 或后台页面发生 XSS 泄露，攻击者即可调用此接口获得一个可脱离 Ghost 使用的第三方访问令牌。因为返回的是 bearer token，后续访问 Tinybird 时不再依赖 Ghost 会话。
- 漏洞触发数据流：
  `GET /ghost/api/admin/tinybird/token` -> `api.tinybird.token` -> `TinybirdServiceWrapper.init()` -> `TinybirdService.getToken()` -> `_generateToken()` -> 返回 `{token, exp}`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/tinybird/token HTTP/1.1
Host: example.com
Authorization: Ghost <valid-admin-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost <valid-admin-token>' \
  https://example.com/ghost/api/admin/tinybird/token
```
拿到 token 后可直接带到 Tinybird API：
```bash
curl -s \
  -H 'Authorization: Bearer <tinybird-token>' \
  'https://api.tinybird.co/v0/pipes/api_kpis.json?site_uuid=<site-uuid>'
```
- 影响：
  允许攻击者离线读取该站点统计数据，不再受 Ghost 后台会话控制。
- 利用前提：
  需要可调用后台 API 的身份，或后台浏览器被 XSS 控制。
- 现有防护：
  路由需要后台鉴权；JWT scope 固定为 `PIPES:READ`，并绑定 `site_uuid`。
- 绕过/失败原因分析：
  这不是鉴权绕过，而是高价值凭证暴露面。核心风险在“任何后台会话泄露都会升级为第三方数据访问”。

### 漏洞 2: 令牌缓存与较长有效期会扩大泄露后的可利用窗口
- 结论：存在
- 漏洞等级：低
- 漏洞原理：
  `TinybirdService.getToken()` 默认签发 180 分钟有效的 token，并把生成结果缓存在服务实例中，在接近过期前重复返回同一 token。这意味着一旦 token 被截获，在较长时间内都可持续读取站点统计数据。
- 漏洞触发数据流：
  `GET /ghost/api/admin/tinybird/token` -> `getToken({expiresInMinutes=180})` -> `_generateToken()` -> `_serverToken` 缓存复用
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/tinybird/token HTTP/1.1
Host: example.com
Authorization: Ghost <valid-admin-token>
```
- 漏洞利用脚本或命令行：
```bash
TOKEN=$(curl -s \
  -H 'Authorization: Ghost <valid-admin-token>' \
  https://example.com/ghost/api/admin/tinybird/token | jq -r '.token')

curl -s \
  -H "Authorization: Bearer $TOKEN" \
  'https://api.tinybird.co/v0/pipes/api_top_pages.json?site_uuid=<site-uuid>'
```
- 影响：
  扩大凭证泄露后的时效性与横向分析价值。
- 利用前提：
  攻击者已拿到该接口返回值。
- 现有防护：
  JWT 会过期，且 scope 只读。
- 绕过/失败原因分析：
  不是逻辑漏洞，而是凭证生命周期偏长带来的现实风险。

## 5. 待验证点
- 需要确认后台中哪些角色具备 `members:browse` 权限，从而判断该接口是否对非管理员 staff 开放。
- 需要确认前端是否把该 token 写入浏览器可读存储或暴露给第三方脚本。
- 需要验证 Tinybird 下游是否还配置了额外的 IP、域名或组织级访问控制。

## 6. 结论
该接口不是直接外联入口，但它是一个高价值第三方令牌发放口。最现实的风险是后台会话或 XSS 泄露后，攻击者可拿到独立于 Ghost 会话存在的 Tinybird 读令牌，并在一段时间内离线读取分析数据。
