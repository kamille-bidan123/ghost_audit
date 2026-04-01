# 接口审计报告

## 1. 审计入口
- 审计函数：`api.membersStripeConnect.auth`
- 路由/URL：`GET /ghost/api/admin/members/stripe_connect`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):144
  - [members-stripe-connect.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/members-stripe-connect.js):5
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 查询参数 | `mode` | Query string | `live`/`test` | 是 | 控制 OAuth client ID |
| 请求头 | `Authorization` | Header | `Ghost <jwt>` | 是 | integration token 可用 |
| 会话对象 | `req.session` | 服务器端 session | mixed | 间接受控 | 用于写入 Stripe state |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):144 注册：`router.get('/members/stripe_connect', mw.authAdminApi, http(api.membersStripeConnect.auth));`
2. `tokenPermissionCheck` 对 `members GET` 放行 integration token，因此该接口在路由层面可达。
3. endpoint 在 [members-stripe-connect.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/members-stripe-connect.js):5：
   - 允许 `mode=live|test`
   - 自定义 `frame.response`
   - 调用 `membersService.stripeConnect.getStripeConnectOAuthUrl(setSessionProp, mode)`
   - 最终 `302` 重定向到 Stripe Connect 授权 URL
4. `getStripeConnectOAuthUrl()` 在 [stripe-connect.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/stripe-connect.js):29：
   - 调用 `checkCanConnect()`，生产环境下要求站点是 HTTPS
   - 生成随机 state 并写入 session 的 `stripe-connect-state`
   - 根据 `mode` 选择 live/test client ID
   - 构造 `https://connect.stripe.com/oauth/authorize?...&state=...`

## 4. 漏洞列表

### 漏洞 1: integration token 可触发 Stripe Connect OAuth 初始化流程
- 结论：存在
- 漏洞等级：中高
- 漏洞原理：
  Stripe Connect 绑定流程属于支付配置面，但该接口仍被 `members GET` 的 integration token allowlist 覆盖。攻击者持有集成 token 后可发起 OAuth 初始化，向受害管理员或运维团队投递带 state 的 Stripe 授权 URL，扩大社工和配置劫持面。
- 漏洞触发数据流：
  `GET /ghost/api/admin/members/stripe_connect?mode=live`
  -> `tokenPermissionCheck` 放行 `members GET`
  -> `api.membersStripeConnect.auth`
  -> `getStripeConnectOAuthUrl(setSessionProp, mode)`
  -> 写入 `req.session['stripe-connect-state']`
  -> `302` 跳转到 Stripe OAuth
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/members/stripe_connect?mode=live HTTP/1.1
Host: target
Authorization: Ghost INTEGRATION_TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -i \
  -H 'Authorization: Ghost INTEGRATION_TOKEN' \
  'https://target/ghost/api/admin/members/stripe_connect?mode=live'
```
- 影响：
  可被用于初始化支付配置流程、生成可信来源的 Stripe OAuth 跳转，辅助社工或误配置攻击。
- 利用前提：
  需要有效 integration token，且目标环境满足 HTTPS 要求。
- 现有防护：
  生产环境需 HTTPS；state 会写入 session 并在回调阶段校验。
- 绕过/失败原因分析：
  state 保护的是回调完整性，不是发起权限边界。

### 漏洞 2: `mode=test/live` 可被外部探测，帮助识别支付配置策略
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  调用者可通过 `mode` 参数控制授权 URL 使用的 client ID，并据此推测目标站点的 Stripe 集成流程、环境用途和配置状态。这虽然不是直接入侵点，但能作为支付面侦察入口。
- 漏洞触发数据流：
  `mode`
  -> `getStripeConnectOAuthUrl(mode)`
  -> 选择 live/test client ID
  -> 返回不同 OAuth URL
- 漏洞触发 URL 参数构造：
```http
GET /ghost/api/admin/members/stripe_connect?mode=test HTTP/1.1
Host: target
Authorization: Ghost TOKEN
```
- 漏洞利用脚本或命令行：
```bash
curl -I \
  -H 'Authorization: Ghost TOKEN' \
  'https://target/ghost/api/admin/members/stripe_connect?mode=test'
```
- 影响：
  帮助攻击者绘制支付接入面，辅助后续钓鱼或配置投毒。
- 利用前提：
  需要 token。
- 现有防护：
  `mode` 仅限 `live/test`。
- 绕过/失败原因分析：
  参数范围受限，但信息暴露和流程触发能力仍然存在。

## 5. 待验证点
- integration token 调用该接口后，后续 Stripe 回调链能否被完整推进，还是仍需要后台浏览器 session。

## 6. 结论
该接口不是直接修改支付配置，但它暴露了 Stripe Connect OAuth 发起能力。主要风险是 integration token 被允许触达支付配置初始化流程。
