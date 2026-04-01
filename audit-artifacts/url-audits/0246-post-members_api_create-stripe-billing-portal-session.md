# 接口审计报告

## 1. 审计入口
- 审计函数：`membersService.api.middleware.createBillingPortalSession`
- 路由/URL：`POST /members/api/create-stripe-billing-portal-session`
- 文件位置：`ghost/core/core/server/web/members/app.js:110`
- 认证要求：无显式成员 session 中间件；通过请求体中的 `identity` token 进行成员身份识别

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| JSON Body | `identity` | `req.body.identity` | 成员 identity token | 是 | 用于解析成员邮箱 |
| JSON Body | `subscription_id` | `req.body.subscription_id` | Stripe subscription id | 是 | 可选，选择特定订阅 |
| JSON Body | `returnUrl` | `req.body.returnUrl` | URL 字符串 | 是 | Stripe Billing Portal 退出后的跳转地址 |
| Header | `Origin` | Header | URL | 是 | members app 全局 CORS 允许跨源请求 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/members/app.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/members/app.js):110 注册为 `POST /members/api/create-stripe-billing-portal-session`。
2. members app 全局启用了 [ghost/core/core/server/web/members/app.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/members/app.js):27 的 `cors()`，未见路由级来源收束。
3. 实际中间件在 [ghost/core/core/server/services/members/members-api/members-api.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/members-api/members-api.js):371：
   - `body.json()`
   - `routerController.createBillingPortalSession(req, res)`
4. controller 位于 [ghost/core/core/server/services/members/members-api/controllers/router-controller.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/members-api/controllers/router-controller.js):210：
   - 读取 `req.body.identity`
   - 调用 `_tokenService.decodeToken(identity)`，从 claims 里取 `sub` 作为邮箱
   - `memberRepository.get({email})` 取成员
   - 读取该成员的 `stripeSubscriptions`
   - 根据 `subscription_id` 选择订阅或默认 customer
   - 调用 `_stripeAPIService.createBillingPortalSession(customer, {returnUrl: req.body.returnUrl, configurationId})`
5. Stripe 调用位于 [ghost/core/core/server/services/stripe/stripe-api.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/stripe/stripe-api.js):713：
   - 直接把 `options.returnUrl` 赋给 `return_url`
   - 若未提供则回退到系统配置 `billingPortalReturnUrl`
6. 当前路径未看到对 `returnUrl` 做同站校验、协议校验或 allowlist 校验。

## 4. 漏洞列表

### 漏洞 1: `returnUrl` 可由调用方直接控制，形成支付后开放重定向
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  接口允许请求方直接提供 `returnUrl`，并原样传给 Stripe Billing Portal 的 `return_url`。用户完成账单管理后，Stripe 会把浏览器重定向到该地址。由于服务端未限制为本站 URL，攻击者可构造指向钓鱼域名或恶意下载页的支付后跳转。
- 漏洞触发数据流：
  `POST /members/api/create-stripe-billing-portal-session`
  -> `routerController.createBillingPortalSession`
  -> `_stripeAPIService.createBillingPortalSession(customer, {returnUrl})`
  -> `stripe.billingPortal.sessions.create({return_url: attacker_url})`
  -> 用户完成账单操作后跳转到攻击者站点
- 漏洞触发 URL 参数构造：
```http
POST /members/api/create-stripe-billing-portal-session HTTP/1.1
Host: target
Content-Type: application/json

{
  "identity": "MEMBER_IDENTITY_TOKEN",
  "returnUrl": "https://evil.example/after-billing"
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/members/api/create-stripe-billing-portal-session' \
  -X POST \
  -H 'Content-Type: application/json' \
  --data '{"identity":"MEMBER_IDENTITY_TOKEN","returnUrl":"https://evil.example/after-billing"}'
```
- 影响：
  可把高信任的 Stripe 账单管理流程串联到攻击者站点，便于钓鱼、恶意扩展诱导或账户接管后续攻击。
- 利用前提：
  需要有效成员 `identity` token。
- 现有防护：
  需要 `identity`，且 token 解码失败会返回 `401`。
- 修复建议：
  将 `returnUrl` 限制为站点同源或预定义 allowlist；否则统一回退到配置默认值。

### 漏洞 2: 接口不依赖同源成员 session，而是接受 body 中 bearer token，跨源滥用面较宽
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  members app 全局开启 CORS，而该接口身份凭证来自请求体 `identity`，不是受 `HttpOnly` 保护的 cookie。若前端某处泄露了 identity token，第三方站点即可直接跨源调用此接口生成可用的 Billing Portal URL。
- 漏洞触发数据流：
  跨源 JS 获取泄露的 `identity`
  -> `POST /members/api/create-stripe-billing-portal-session`
  -> `_tokenService.decodeToken(identity)`
  -> 生成 portal session URL
- 漏洞触发 URL 参数构造：
```http
POST /members/api/create-stripe-billing-portal-session HTTP/1.1
Origin: https://evil.example
Content-Type: application/json

{
  "identity": "LEAKED_IDENTITY_TOKEN"
}
```
- 漏洞利用脚本或命令行：
```javascript
fetch('https://target/members/api/create-stripe-billing-portal-session', {
  method: 'POST',
  headers: {'Content-Type': 'application/json'},
  body: JSON.stringify({identity: 'LEAKED_IDENTITY_TOKEN'})
});
```
- 影响：
  放大 identity token 泄露后的利用价值，使攻击者可直接访问成员账单管理入口。
- 利用前提：
  需要泄露的 identity token。
- 现有防护：
  token 解码与成员查找。
- 绕过/失败原因分析：
  单靠该接口本身不会泄露 identity，风险更多取决于其他前端 XSS、日志或本地存储泄露点。

## 5. 待验证点
- `identity` token 的有效期、撤销机制和存储位置。
- Stripe 对 `return_url` 是否还有平台侧限制，例如仅允许特定域名。
- 当 `subscription_id` 指向他人订阅时，当前代码会按成员订阅列表过滤，但需要运行态确认不存在类型混淆或大小写绕过。

## 6. 结论
该接口最明确的问题是 `returnUrl` 未做同站约束，能把 Stripe Billing Portal 流程转成开放重定向。其次，它使用请求体 bearer token 作为身份来源，在 members app 的跨源环境下会放大 token 泄露后的攻击面。
