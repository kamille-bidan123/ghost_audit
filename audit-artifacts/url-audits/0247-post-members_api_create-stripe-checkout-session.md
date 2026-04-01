# 接口审计报告

## 1. 审计入口
- 审计函数：`membersService.api.middleware.createCheckoutSession`
- 路由/URL：`POST /members/api/create-stripe-checkout-session`
- 文件位置：`ghost/core/core/server/web/members/app.js:104`
- 认证要求：匿名可访问；可选通过 `identity` token 绑定到已有成员

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| JSON Body | `type` | `req.body.type` | `subscription` / `donation` | 是 | 结账类型 |
| JSON Body | `tierId` / `offerId` / `cadence` | `req.body` | string | 是 | 订阅选择 |
| JSON Body | `identity` | `req.body.identity` | 成员 identity token | 是 | 可选成员身份 |
| JSON Body | `customerEmail` | `req.body.customerEmail` | email | 是 | 匿名结账邮箱 |
| JSON Body | `successUrl` | `req.body.successUrl` | URL 字符串 | 是 | Stripe 成功回跳地址 |
| JSON Body | `cancelUrl` | `req.body.cancelUrl` | URL 字符串 | 是 | Stripe 取消回跳地址 |
| JSON Body | `metadata` | `req.body.metadata` | object | 是 | 传入 Stripe metadata |
| JSON Body | `personalNote` | `req.body.personalNote` | string | 是 | donation 模式使用 |

## 3. 数据流分析

1. 路由在 [ghost/core/core/server/web/members/app.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/members/app.js):104 注册为 `POST /members/api/create-stripe-checkout-session`。
2. members app 全局启用 CORS，见 [ghost/core/core/server/web/members/app.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/members/app.js):27。
3. 中间件实际装配在 [ghost/core/core/server/services/members/members-api/members-api.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/members-api/members-api.js):363：
   - `body.json()`
   - `routerController.createCheckoutSession(req, res)`
4. controller 位于 [ghost/core/core/server/services/members/members-api/controllers/router-controller.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/members-api/controllers/router-controller.js):600：
   - 校验 `type`
   - 可选解析 `identity` token，若成功则按 `claims.sub` 读取 member
   - 若无 `identity` 但有 `customerEmail`，按邮箱查已有 member
   - `_setAttributionMetadata(metadata)` 处理归因字段
   - 组装 `options = {successUrl, cancelUrl, email, member, metadata, isAuthenticated}`
5. 订阅模式继续进入 `_getSubscriptionCheckoutData()` 和 `_createSubscriptionCheckoutSession()`，见 [ghost/core/core/server/services/members/members-api/controllers/router-controller.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/members-api/controllers/router-controller.js):452：
   - 若是新邮箱且不存在 member，会调用 `_magicLinkService.getMagicLink({tokenData, type: 'signup', referrer: options.successUrl})`
   - 这个 magic link 的 referrer 会被编码进成员登录链接
   - 最终调用 `_paymentsService.getPaymentLink(options)`
6. 支付链接创建位于 [ghost/core/core/server/services/members/members-api/services/payments-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/members-api/services/payments-service.js):116：
   - `stripeAPIService.createCheckoutSession(price.id, customer, data)`
7. Stripe Checkout 实现在 [ghost/core/core/server/services/stripe/stripe-api.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/stripe/stripe-api.js):515：
   - 直接把 `options.successUrl` 赋给 `success_url`
   - 直接把 `options.cancelUrl` 赋给 `cancel_url`
   - 未见服务端同源校验或 allowlist 校验
8. 成员 magic link 中的 `r` 参数由 [ghost/core/core/server/services/members/members-config-provider.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/members-config-provider.js):72 写入；最终登录完成后的跳转由 [ghost/core/core/server/services/members/middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/middleware.js):394 限制为 `referrer.startsWith(siteUrl)` 才会执行。

## 4. 漏洞列表

### 漏洞 1: `successUrl` / `cancelUrl` 可由调用方直接控制，形成支付前后开放重定向
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  接口把 `req.body.successUrl` 和 `req.body.cancelUrl` 原样传给 Stripe Checkout Session。用户支付成功或取消后，Stripe 会把浏览器带到这些地址。由于 Ghost 服务端未验证它们是否属于本站或可信域，攻击者可以生成指向恶意域名的 checkout link，把受害者从可信 Stripe 页面引流到钓鱼站。
- 漏洞触发数据流：
  `POST /members/api/create-stripe-checkout-session`
  -> `routerController.createCheckoutSession`
  -> `_paymentsService.getPaymentLink`
  -> `stripeAPIService.createCheckoutSession(..., {successUrl, cancelUrl})`
  -> Stripe 使用攻击者提供的跳转地址
- 漏洞触发 URL 参数构造：
```http
POST /members/api/create-stripe-checkout-session HTTP/1.1
Host: target
Content-Type: application/json

{
  "type": "subscription",
  "tierId": "TIER_ID",
  "cadence": "month",
  "customerEmail": "victim@example.com",
  "successUrl": "https://evil.example/payment-success",
  "cancelUrl": "https://evil.example/payment-cancel"
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/members/api/create-stripe-checkout-session' \
  -X POST \
  -H 'Content-Type: application/json' \
  --data '{"type":"subscription","tierId":"TIER_ID","cadence":"month","customerEmail":"victim@example.com","successUrl":"https://evil.example/payment-success","cancelUrl":"https://evil.example/payment-cancel"}'
```
- 影响：
  可把支付流程与钓鱼站、恶意下载站或仿冒“支付完成页”串联起来，具有现实社工价值。
- 利用前提：
  不需要已登录成员；匿名即可发起。
- 现有防护：
  对 `type`、`tier/offer/cadence` 有基本业务校验。
- 修复建议：
  将 `successUrl` 与 `cancelUrl` 限制为本站或显式 allowlist；不可信输入应回退到默认配置地址。

### 漏洞 2: 匿名结账路径会把调用方提供的 `successUrl` 注入成员 magic-link referrer，存在待验证的后续跳转链路耦合
- 结论：待验证
- 漏洞等级：低
- 漏洞原理：
  对不存在的 `customerEmail`，代码会生成 signup magic link，并把 `options.successUrl` 作为 `referrer` 传入 `_magicLinkService.getMagicLink()`。虽然登录完成时 `members/middleware.js` 会检查 `referrer.startsWith(siteUrl)`，但这条链路仍意味着“支付回跳地址”和“成员登录完成后跳转地址”共用同一外部输入，安全边界耦合较强。
- 漏洞触发数据流：
  匿名新邮箱结账
  -> `_createSubscriptionCheckoutSession`
  -> `_magicLinkService.getMagicLink({referrer: options.successUrl})`
  -> `getSigninURL(..., r=successUrl)`
  -> 后续 magic-link 登录逻辑消费 `r`
- 漏洞触发 URL 参数构造：
```http
POST /members/api/create-stripe-checkout-session HTTP/1.1
Host: target
Content-Type: application/json

{
  "type": "subscription",
  "tierId": "TIER_ID",
  "cadence": "year",
  "customerEmail": "new-user@example.com",
  "successUrl": "https://evil.example/post-signup"
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i 'https://target/members/api/create-stripe-checkout-session' \
  -X POST \
  -H 'Content-Type: application/json' \
  --data '{"type":"subscription","tierId":"TIER_ID","cadence":"year","customerEmail":"new-user@example.com","successUrl":"https://evil.example/post-signup"}'
```
- 影响：
  当前静态分析看，最终 redirect 仍有限制，但该路径把不可信 URL 注入到了成员登录恢复链路，后续若 `siteUrl` 校验存在绕过或前端再处理该参数，风险会放大。
- 利用前提：
  匿名创建新邮箱 checkout。
- 现有防护：
  magic-link 完成登录时只接受 `referrer.startsWith(siteUrl)`。
- 绕过/失败原因分析：
  现有同站前缀判断会阻断明显的外域跳转，因此该点暂列待验证。

## 5. 待验证点
- `successUrl` / `cancelUrl` 是否还会被 Stripe 平台侧限制到已配置域名。
- `customerEmail` 命中已有付费成员时，错误路径是否会造成成员存在性枚举，需要结合响应差异运行态确认。
- identity token 的有效期与泄露面，决定了已登录成员路径的实际攻击成本。

## 6. 结论
该接口最明确的安全问题是 Stripe Checkout 回跳地址完全由调用方控制，能形成现实可利用的开放重定向与钓鱼链路。相较之下，magic-link referrer 注入目前更像防御纵深不足，但也值得保留为后续验证点。
