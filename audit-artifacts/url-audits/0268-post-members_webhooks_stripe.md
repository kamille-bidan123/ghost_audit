# 接口审计报告

## 1. 审计入口
- 审计函数：`stripeService.webhookController.handle`
- 路由/URL：`POST /members/webhooks/stripe`
- 文件位置：[app.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/members/app.js):38
- 认证要求：无传统会话鉴权，依赖 `Stripe-Signature` 验签

## 2. 外部输入列表

| 输入点 | 参数名 | 来源位置 | 类型/格式 | 是否可控 | 备注 |
|---|---|---|---|---|---|
| 请求头 | `stripe-signature` | `req.headers['stripe-signature']` | Stripe 签名头 | 是 | 核心认证要素 |
| 请求体 | 原始 JSON body | `bodyParser.raw({type:'application/json'})` | 原始字节流 | 是 | 用于验签与事件解析 |
| 事件类型 | `event.type` | Stripe 事件对象 | 字符串 | 是 | 决定分发到哪个处理器 |
| 事件数据 | `event.data.object` | Stripe 事件对象 | 结构化对象 | 是 | 进入会员、账单、捐赠处理链 |
| 服务端秘密 | `webhookSecret` | `WebhookManager` | 密钥字符串 | 间接可控 | 来自本地配置或 Stripe 创建的 endpoint secret |

## 3. 数据流分析
1. 路由位于 [app.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/web/members/app.js):38：
   `membersApp.post('/webhooks/stripe', bodyParser.raw({type: 'application/json'}), stripeService.webhookController.handle.bind(stripeService.webhookController));`
2. 该路由不走成员 session，而是用 `bodyParser.raw` 保留原始 body，避免破坏 Stripe 验签。
3. `WebhookController.handle()` 位于 [webhook-controller.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/stripe/webhook-controller.js)：
   - 若缺少 `req.body` 或 `stripe-signature`，直接返回 `400`
   - 调用 `this.webhookManager.parseWebhook(req.body, req.headers['stripe-signature'])`
   - 验签失败时记录错误并返回 `401`
4. `WebhookManager.parseWebhook()` 位于 [webhook-manager.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/stripe/webhook-manager.js)：
   - 直接调用 `api.parseWebhook(body, signature, this.webhookSecret)`
5. `StripeAPI.parseWebhook()` 位于 [stripe-api.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/stripe/stripe-api.js)：
   - 使用 `this._stripe.webhooks.constructEvent(body, signature, secret)` 校验签名并解析事件
6. 验签通过后，`WebhookController.handleEvent(event)` 只处理这几类事件：
   - `customer.subscription.deleted`
   - `customer.subscription.updated`
   - `customer.subscription.created`
   - `invoice.payment_succeeded`
   - `checkout.session.completed`
7. 这些事件会进一步进入：
   - [subscription-event-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/stripe/services/webhook/subscription-event-service.js)
   - [invoice-event-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/stripe/services/webhook/invoice-event-service.js)
   - [checkout-session-event-service.js](/Users/lometsj/Documents/llm_tool/Ghost/ghost/core/core/server/services/stripe/services/webhook/checkout-session-event-service.js)
8. 后续逻辑会调用 Stripe API 拉取 customer/subscription/setup intent，并修改 Ghost 的 member、subscription、donation、payment event 状态。
9. 因此该接口的安全核心不在 URL 拼接，而在“第三方回调验签、事件去重、状态机完整性”。

## 4. 漏洞列表

### 漏洞 1: 一旦 webhook secret 泄露，可伪造高影响计费与会员状态事件
- 结论：存在
- 漏洞等级：高
- 漏洞原理：
  此接口把 `stripe-signature + raw body` 作为唯一认证边界。若 `webhookSecret` 泄露，攻击者就能构造任意合法签名的 Stripe 事件，请求 Ghost 更新会员订阅、插入付款事件、触发捐赠处理或发送注册邮件。由于这些处理链会进一步调用 member repository 和 Stripe API，同步影响真实业务状态。
- 漏洞触发数据流：
  `POST /members/webhooks/stripe` -> `WebhookController.handle()` -> `WebhookManager.parseWebhook()` -> `StripeAPI.parseWebhook()` -> `handleEvent(event)` -> `subscription/invoice/checkout session` 处理链
- 漏洞触发 URL 参数构造：
```http
POST /members/webhooks/stripe HTTP/1.1
Host: example.com
Content-Type: application/json
Stripe-Signature: t=<ts>,v1=<valid-hmac-with-webhook-secret>

{"id":"evt_fake","type":"checkout.session.completed","data":{"object":{...}}}
```
- 漏洞利用脚本或命令行：
```bash
payload='{"id":"evt_fake","type":"invoice.payment_succeeded","data":{"object":{"subscription":"sub_x","paid":true,"amount_paid":5000,"currency":"usd"}}}'
timestamp=$(date +%s)
sig=$(printf "%s.%s" "$timestamp" "$payload" | openssl dgst -sha256 -hmac "<stripe-webhook-secret>" | sed 's/^.* //')

curl -X POST \
  -H "Content-Type: application/json" \
  -H "Stripe-Signature: t=$timestamp,v1=$sig" \
  --data "$payload" \
  https://example.com/members/webhooks/stripe
```
- 影响：
  可伪造付费成功、订阅变化、捐赠等关键业务事件，直接影响会员权限和账单数据。
- 利用前提：
  攻击者已获取 `webhookSecret`。
- 现有防护：
  - 使用 Stripe 官方 `constructEvent()` 验签
  - 未签名或签名错误请求会被拒绝
- 绕过/失败原因分析：
  在 secret 未泄露前，普通伪造请求难以通过验签。

### 漏洞 2: 当前已审代码未看到基于 `event.id` 的显式幂等/重放去重，存在重复处理风险
- 结论：待验证
- 漏洞等级：中
- 漏洞原理：
  Stripe 会重试 webhook，攻击者若能在签名有效窗口内重放已签名事件，或 Stripe 自身多次投递同一事件，服务端通常需要基于 `event.id` 做显式去重。当前已审的 controller、manager 与三个事件服务中未看到保存 `event.id` 或统一幂等检查的实现。这可能导致重复插入 payment event、重复 donation 记录或重复触发邮件逻辑。
- 漏洞触发数据流：
  同一个 `Stripe.Event` 多次进入 -> `WebhookController.handleEvent(event)` -> 业务处理服务重复执行 -> repository 重复写入或更新
- 漏洞触发 URL 参数构造：
```http
POST /members/webhooks/stripe HTTP/1.1
Host: example.com
Content-Type: application/json
Stripe-Signature: <valid-signature>

{"id":"evt_replayed","type":"invoice.payment_succeeded","data":{"object":{...}}}
```
- 漏洞利用脚本或命令行：
```bash
for i in 1 2; do
  curl -X POST \
    -H "Content-Type: application/json" \
    -H "Stripe-Signature: <same-valid-signature>" \
    --data '<same-valid-payload>' \
    https://example.com/members/webhooks/stripe
done
```
- 影响：
  可能造成账单事件重复、捐赠重复记录、邮件重复发送或订阅状态抖动。
- 利用前提：
  需要已签名有效事件可被重复发送，或 Stripe 自身重试。
- 现有防护：
  个别下游操作对 `ER_DUP_ENTRY` / `SQLITE_CONSTRAINT` 做了冲突处理，但这不等于完整的事件级幂等。
- 绕过/失败原因分析：
  若更下层 repository 已以业务键自然去重，此风险会下降，但当前已审代码未足以确认。

### 漏洞 3: 事件处理会继续向 Stripe 拉取对象并更新本地状态，错误输入的影响面较大
- 结论：存在
- 漏洞等级：中
- 漏洞原理：
  验签通过后，Ghost 不只是“记一条日志”，而是会调用 Stripe API 获取 customer、subscription、setup intent，并更新 member/subscription/payment 记录。也就是说，这个 webhook 是高影响状态变更入口。一旦 secret 泄露、测试环境误配或本地 CLI secret 被滥用，单个伪造事件的业务影响面会很大。
- 漏洞触发数据流：
  有效 Stripe 事件 -> `checkoutSessionEventService.handleEvent()` / `subscriptionEventService.handleSubscriptionEvent()` / `invoiceEventService.handleInvoiceEvent()` -> 调用 Stripe API 与 member repository -> 本地会员状态变更
- 漏洞触发 URL 参数构造：
```http
POST /members/webhooks/stripe HTTP/1.1
Host: example.com
Content-Type: application/json
Stripe-Signature: <valid-signature>

{"id":"evt_fake_sub","type":"customer.subscription.updated","data":{"object":{"customer":"cus_x","items":{"data":[...]}}}}
```
- 漏洞利用脚本或命令行：
```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -H "Stripe-Signature: <valid-signature>" \
  --data '<crafted-customer.subscription.updated-payload>' \
  https://example.com/members/webhooks/stripe
```
- 影响：
  影响会员付费状态、订阅信息、支付事件与通知邮件。
- 利用前提：
  需要事件能够通过验签。
- 现有防护：
  事件类型白名单较窄，仅处理少数必要事件。
- 绕过/失败原因分析：
  类型白名单限制了攻击面，但通过白名单的事件仍具备高业务影响。

## 5. 待验证点
- 需要继续全局搜索是否有 webhook 事件级去重表或 event id 存档逻辑。
- 需要验证 `constructEvent()` 是否使用默认时间窗口，以及部署是否同步系统时间。
- 需要确认本地开发模式 `webhookSecret` 的来源与保护方式，避免测试 secret 被误带到共享环境。

## 6. 结论
这是一个高敏感第三方回调入口。它的基础签名校验做得正确，但一旦 secret 泄露，攻击面会直接落到会员付费与账单状态。此外，当前静态代码没有明显展示事件级幂等/重放去重逻辑，这一点值得重点复核。
