# 接口审计报告

## 1. 审计入口
- 审计函数：`api.members.createSubscription`
- 路由/URL：`POST /ghost/api/admin/members/:id/subscriptions`
- 文件位置：
  - [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):152
  - [members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/members.js):240
- 认证要求：`mw.authAdminApi`

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 路径参数 | `id` | URL Path | Member ID | 是 | 目标 member 主键 |
| 请求体 | `stripe_price_id` | JSON body | string | 是 | 必填，直接参与 Stripe 订阅创建 |
| 请求头 | `Authorization` | Header | `Ghost <jwt>` | 是 | integration token 可用 |
| Cookie | `ghost-admin-api-session` | Header | session cookie | 是 | 后台会话模式 |

## 3. 数据流分析
1. 路由在 [routes.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/routes.js):152 注册：`router.post('/members/:id/subscriptions/', mw.authAdminApi, http(api.members.createSubscription));`
2. `tokenPermissionCheck` 在 [middleware.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/api/endpoints/admin/middleware.js):59 对 `members POST` 放行 integration token，因此该接口在路由层面可被 integration token 命中。
3. endpoint `createSubscription` 在 [members.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/api/endpoints/members.js):240：
   - 只要求 `options.id` 和 `data.stripe_price_id`
   - 直接调用 `membersService.api.members.createSubscription({id, subscription:{stripe_price_id}})`
4. `memberRepository.createSubscription()` 在 [member-repository.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/members/members-api/repositories/member-repository.js):1850：
   - 检查 Stripe 是否已配置
   - 读取目标 member
   - 读取现有 `stripeCustomers`
   - 如果没有 customer，会先为该 member 自动创建 Stripe customer
   - 直接调用 `_stripeAPIService.createSubscription(stripeCustomer.id, data.subscription.stripe_price_id)`
   - 调用 `linkSubscription()` 将 Stripe 返回结果绑定回 Ghost member
5. 本接口的核心特点是：`stripe_price_id` 几乎未经本地业务层筛选，即进入 Stripe 创建订阅链路。

## 4. 漏洞列表

### 漏洞 1: integration token 可为任意 member 创建订阅并触发 Stripe 侧副作用
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  `members POST` 的 integration token allowlist 覆盖了该接口，而 handler 会直接为目标 member 创建或复用 Stripe customer，再发起 Stripe subscription 创建。这意味着被窃取的集成 token 具备直接操作计费关系的能力。
- 漏洞触发数据流：
  `POST /ghost/api/admin/members/:id/subscriptions`
  -> `tokenPermissionCheck` 放行 `members POST`
  -> `api.members.createSubscription`
  -> `membersService.api.members.createSubscription`
  -> `memberRepository.createSubscription`
  -> `createCustomer?`
  -> `_stripeAPIService.createSubscription(customerId, stripe_price_id)`
  -> `linkSubscription`
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/members/64f0123456789abcdef0123/subscriptions HTTP/1.1
Host: target
Authorization: Ghost INTEGRATION_TOKEN
Content-Type: application/json

{
  "stripe_price_id": "price_1234567890"
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X POST \
  -H 'Authorization: Ghost INTEGRATION_TOKEN' \
  -H 'Content-Type: application/json' \
  'https://target/ghost/api/admin/members/64f0123456789abcdef0123/subscriptions' \
  --data '{"stripe_price_id":"price_1234567890"}'
```
- 影响：
  可污染计费状态、错误授予或变更会员权益，严重时可能引发计费事故和财务纠纷。
- 利用前提：
  需要有效 integration token，并且目标站点已配置 Stripe。
- 现有防护：
  未配置 Stripe 时会直接拒绝。
- 绕过/失败原因分析：
  核心问题仍然是高敏感计费操作被纳入宽泛的 `members POST` 权限面。

### 漏洞 2: `stripe_price_id` 本地约束较弱，存在对任意价格 ID 发起订阅尝试的空间
- 结论：待验证
- 漏洞等级：中高
- 漏洞原理：
  endpoint 仅验证 `stripe_price_id` 必填，没有在本地代码里看到基于站内 tier/offer 可见性的强校验，然后就直接把该值传给 `_stripeAPIService.createSubscription()`。如果攻击者知道或能猜到有效 price ID，可能尝试为目标 member 绑定不符合预期的价格、试用或隐藏计划。
- 漏洞触发数据流：
  `stripe_price_id`
  -> `api.members.createSubscription`
  -> `memberRepository.createSubscription`
  -> `_stripeAPIService.createSubscription(customerId, stripe_price_id)`
- 漏洞触发 URL 参数构造：
```http
POST /ghost/api/admin/members/64f0123456789abcdef0123/subscriptions HTTP/1.1
Host: target
Authorization: Ghost TOKEN
Content-Type: application/json

{
  "stripe_price_id": "price_hidden_or_internal"
}
```
- 漏洞利用脚本或命令行：
```bash
curl -i -X POST \
  -H 'Authorization: Ghost TOKEN' \
  -H 'Content-Type: application/json' \
  'https://target/ghost/api/admin/members/64f0123456789abcdef0123/subscriptions' \
  --data '{"stripe_price_id":"price_hidden_or_internal"}'
```
- 影响：
  若验证成立，攻击者可绕过前台购买流程，直接把 member 关联到特定 Stripe 价格或内部计划。
- 利用前提：
  需要掌握有效 `stripe_price_id`，且 Stripe/customer 状态满足创建条件。
- 现有防护：
  最终成功仍受 Stripe API 与 customer 支付状态约束。
- 绕过/失败原因分析：
  即使部分 price 会因 Stripe 条件失败，本地缺少强约束本身仍然扩大了误用面。

## 5. 待验证点
- integration token 对该接口的最终权限是否会被 endpoint `permissions` 层进一步收紧。
- 非公开或历史 price ID 是否也可成功创建订阅。
- 目标 member 没有默认支付方式时，该接口会如何表现。

## 6. 结论
这是成员计费链里最敏感的写接口之一。已确认的问题是 integration token 可抵达订阅创建链路；同时 `stripe_price_id` 的本地约束较弱，值得做针对性运行时验证。
