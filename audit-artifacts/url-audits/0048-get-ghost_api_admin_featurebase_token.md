# 接口审计报告

## 1. 审计入口
- 审计函数：`api.featurebase.token`
- 路由/URL：`GET /ghost/api/admin/featurebase/token`
- 文件位置：[routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):265
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `Authorization` | 管理 API 鉴权链 | `Ghost <jwt>` | 是 | session 或 staff/admin token |
| Cookie | `ghost-admin-api-session` | session 鉴权 | Cookie | 是 | 支持后台会话 |
| 请求头 | `Origin` | CORS / 来源约束 | URL | 是 | 参与 CORS 控制 |
| 请求头 | `Host` | admin host redirect | host | 是 | 可触发 301 |
| 查询参数 | 任意 | `req.query` | query string | 是 | 本接口未直接消费 |

## 3. 数据流分析
1. 路由位于 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):265：
   `router.get('/featurebase/token', mw.authAdminApi, http(api.featurebase.token));`
2. 请求先进入 `mw.authAdminApi`，见 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js):95。
3. `tokenPermissionCheck` 会对 integration token 做实体 allowlist；`featurebase` 不在 allowlist 中，因此 integration token 默认不能访问该接口。
4. 控制器位于 [featurebase.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/featurebase.js):28。
5. `query(frame)` 检查：
   - `config.get('featurebase:enabled')`
   - `config.get('featurebase:jwtSecret')`
   若未配置则抛 `ValidationError('Featurebase is not configured')`。
6. 之后调用 `generateJWTToken(frame)`。
7. `generateJWTToken(frame)` 从 `frame.user` 取出：
   - `name`
   - `email`
   - `profile_image`
   再拼入公司信息：
   - `site_uuid`
   - `title`
   - `website`
8. 最后使用 `jsonwebtoken.sign(..., jwtSecret, {algorithm:'HS256', expiresIn:'7d'})` 生成 token 并返回 `{token}`。
9. 该接口本身没有外部 URL 拼接、没有网络请求、没有文件系统写入；敏感点在于它向调用方下发一个有效期 7 天的外部系统 bearer token。

## 4. 漏洞列表

### 漏洞 1: Featurebase SSO token 生命周期较长，泄露后可被重放
- 结论：可能存在
- 漏洞等级：中
- 漏洞原理：
  接口直接签发 `HS256` token，包含用户姓名、邮箱、头像和站点公司信息，有效期为 `7d`。如果该 token 被日志、前端调试、浏览器插件或代理链路获取，在 7 天内可被重复使用登录或冒充用户访问 Featurebase 集成环境。
- 漏洞触发数据流：
  `GET /ghost/api/admin/featurebase/token` -> `mw.authAdminApi` -> `api.featurebase.token.query(frame)` -> `generateJWTToken(frame)` -> `jwt.sign(... expiresIn:'7d')` -> 返回 bearer token
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/featurebase/token HTTP/1.1
Host: example.com
Cookie: ghost-admin-api-session=<valid-session>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost <valid-admin-token>' \
  https://example.com/ghost/api/admin/featurebase/token
```
如需验证 token 内容：
```bash
node -e "const t=process.argv[1].split('.')[1]; console.log(JSON.parse(Buffer.from(t,'base64url').toString()))" '<jwt>'
```
- 影响：
  一旦 token 泄露，可在有效期内重复使用，造成外部反馈系统身份冒用。
- 利用前提：
  需要先拥有有效后台身份，或窃取后台已签发 token。
- 现有防护：
  integration token 默认被 `tokenPermissionCheck` 拦截；接口要求后台用户或 staff token。
- 绕过/失败原因分析：
  该问题不是未授权签发，而是已签发 token 的泄露后可利用窗口偏长。

### 漏洞 2: 下发的外部系统 token 未见 audience / nonce / 单次绑定
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  当前 token 只设置了 `HS256` 和 `expiresIn`，未在本文件中看到 `audience`、`issuer`、`nonce`、`jti` 或一次性约束。若 Featurebase 侧仅校验签名和过期时间，则 token 被窃取后可跨场景复用，缺乏更细粒度绑定。
- 漏洞触发数据流：
  `frame.user` -> `generateJWTToken(frame)` -> `jwt.sign(userData, jwtSecret, {algorithm:'HS256', expiresIn:'7d'})`
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/featurebase/token HTTP/1.1
Host: example.com
Authorization: Ghost <valid-staff-token>
```
- 漏洞利用脚本或命令行：
```bash
curl -s \
  -H 'Authorization: Ghost <valid-staff-token>' \
  https://example.com/ghost/api/admin/featurebase/token
```
- 影响：
  增加 token 被转移、重放或在超出原始预期上下文中复用的概率。
- 利用前提：
  需要 Featurebase 侧未额外做绑定校验；这一点需联动验证。
- 现有防护：
  Ghost 侧要求后台认证，并且 Featurebase 必须已配置。
- 绕过/失败原因分析：
  如果 Featurebase 服务端有额外校验，这个问题影响会下降，因此当前定为待验证。

## 5. 待验证点
- 需要确认 Featurebase 对该 JWT 的校验策略，特别是是否要求 issuer、audience、nonce 或单次交换。
- 需要确认该 token 是否仅由前端即时使用，还是可能进入日志、浏览器存储或第三方代理。
- 若 staff token 可以访问该接口，需要确认是否符合最小权限原则。

## 6. 结论
该接口没有直接的 SSRF、开放重定向或注入问题，核心风险在于它签发一个有效期较长的外部系统 bearer token。当前静态代码显示其主要安全性取决于后台身份保护和下游 Featurebase 的 token 消费策略，建议重点验证重放与上下文绑定能力。
